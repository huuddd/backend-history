# 15 — Go Runtime và Scheduler

## 1. Bối cảnh lịch sử: runtime nhỏ nhưng tinh vi

Khi Go 1.0 release năm 2012, runtime của nó đã có điều mà không ngôn ngữ hệ thống nào có: **goroutine scheduler cooperative trong userspace**, tích hợp với **non-blocking I/O** qua netpoller, có **garbage collector** concurrent, và compile thành **binary tĩnh**. Không JVM khổng lồ. Không interpreter. Runtime gom trong binary, ~2-4MB.

Nhưng runtime ban đầu thô sơ. Scheduler chỉ GOMAXPROCS=1 (single-threaded) đến 2012. GC là stop-the-world naive. Goroutine stack là **segmented stack** — grow bằng cách cấp segment mới và link — có "hot split" problem (function gọi qua boundary segment chậm).

Từ 2013 đến 2024, runtime trải qua phẫu thuật lớn:
- **Go 1.1 (2013)**: GOMAXPROCS mặc định = số CPU. Contiguous stack thay segmented.
- **Go 1.5 (2015)**: runtime viết lại từ C sang Go (trừ phần nhỏ assembly). Concurrent GC với pause <10ms.
- **Go 1.8 (2017)**: GC pause <1ms trong typical workload.
- **Go 1.14 (2020)**: preemption asynchronous — goroutine có thể bị preempt giữa instruction, không chỉ tại safepoint.
- **Go 1.21 (2023)**: PGO (Profile-Guided Optimization), giúp compile chọn inline tốt hơn dựa trên runtime profile.

Mỗi cải tiến giải quyết một pain point cụ thể được đo từ production Google. Runtime Go là ví dụ về engineering iterative — không revolutionary leap, chỉ relentless refinement.

## 2. Vấn đề cốt lõi: làm cheap concurrency là gì

Goroutine phải:
1. **Rẻ về memory**: 10K goroutine không được chiếm gigabyte. → stack nhỏ, growable.
2. **Rẻ về CPU**: context switch giữa goroutine không phải syscall. → scheduler userspace.
3. **Tương tác với I/O mà không block OS thread**: 10K goroutine cùng `conn.Read()` không cần 10K thread. → netpoller integrate với scheduler.
4. **Preemptible**: goroutine infinite loop không block toàn bộ. → runtime inject preemption check.
5. **Không leak state**: khi goroutine panic, stack unwind, defer chạy. → runtime track goroutine lifecycle.

Mỗi yêu cầu là vấn đề kỹ thuật riêng. Runtime Go giải quyết từng cái, tích hợp thành một system coherent.

## 3. Cơ chế hoạt động

### 3.1. GMP model

Scheduler dùng ba abstraction:
- **G (Goroutine)**: function đang chạy hoặc có thể chạy. Có stack, program counter, state.
- **M (Machine)**: OS thread. Chạy được G.
- **P (Processor)**: logical processor. Giữ local run queue của G. Số P = GOMAXPROCS (= CPU count mặc định).

Để chạy G: M cần attach với P. M lấy G từ P's local queue và thực thi.

```
┌─────────────────────────────────────────────┐
│                 Go runtime                   │
├─────────┬─────────┬─────────┬─────────────────┤
│    P    │    P    │    P    │ (GOMAXPROCS=4)  │
│ [G G G] │ [G G]   │ [G]     │ (local run queue)│
├─────────┴─────────┴─────────┴─────────────────┤
│  Global run queue:  [G G G ...]                │
├───────────────────────────────────────────────┤
│    M    │    M    │    M    │    M    │    M   │
│  (attach to P)                │ (idle)  │ ...  │
└───────────────────────────────────────────────┘
```

- P có local queue (256 G max).
- Global queue cho overflow.
- M attach với P, chạy G. Khi G block, M có thể detach, P tìm M khác.

**Work stealing**: khi P hết G trong local queue, steal từ queue của P khác (ngẫu nhiên chọn). Giữ load balance.

### 3.2. Lịch sử scheduler

**Go 1.0-1.1**: scheduler đơn giản. GOMAXPROCS=1 mặc định. Không concurrent scheduling.

**Go 1.2 (2013)**: M:N scheduler với GM model (không có P). M đọc G từ global queue. Global lock bottleneck.

**Go 1.4 (2014)**: Dmitry Vyukov refactor thành GMP. Local queue giảm contention. Work stealing.

**Go 1.14 (2020)**: async preemption. Trước đây, goroutine chỉ bị preempt tại function prologue (check preempt flag). Infinite loop không có function call → không preempt → hang GOMAXPROCS. Fix: runtime gửi SIGURG signal cho M, signal handler inject preemption.

Asynchronous preemption giải quyết:
```go
// Infinite loop no function call
for { x++ }
```
Trước 1.14: nếu goroutine này chạy trên M, nó giữ M mãi — GC cần stop-the-world cũng không được. Sau 1.14: OK.

### 3.3. Stack management

Mỗi goroutine có stack, **start với 2KB**. Grow dynamic khi cần.

Growth mechanism:
1. Function prologue compile-time thêm check: `if SP < stack_guard { morestack() }`.
2. Khi morestack invoked: allocate stack mới lớn gấp đôi, copy content, update pointer references, free old stack.
3. Goroutine continue.

**Shrink**: GC có thể detect stack dùng ít, shrink half. Tránh perma-allocated large stack.

Trade-off cấu trúc này: **copy stack có nghĩa là pointer vào stack phải update**. Runtime track pointer qua type information (pointer map). Không C-style "take address of local and keep forever" — Go detect escape, allocate heap instead.

### 3.4. Blocking và netpoller

Khi goroutine gọi blocking operation, cái gì xảy ra?

**Syscall (e.g., file read)**:
1. Runtime detect impending syscall (via entersyscall).
2. M detach from P. P có thể attach M khác hoặc idle.
3. M gọi syscall, block.
4. Syscall return, M thử re-attach P. Nếu không P available, M park, G enqueue vào global queue.

**Non-syscall block (channel, mutex)**:
1. Goroutine state → waiting. Stack frame vẫn ở đó.
2. G dequeue khỏi run queue, enqueue vào waiter list của channel/mutex.
3. M continue chạy G khác trên cùng P.
4. Khi wake event (channel send, mutex unlock), G moved back to run queue.

**Network I/O** (special case qua netpoller):
1. Goroutine call `conn.Read()`.
2. Runtime setup fd với O_NONBLOCK (once per conn).
3. Attempt `read()` syscall. Nếu có data, return ngay.
4. Nếu `EAGAIN`, register fd với epoll (Linux) / kqueue (BSD) / IOCP (Windows). Goroutine park.
5. Dedicated OS thread (netpoller) call `epoll_wait` trong loop. Khi fd ready, unpark corresponding G.
6. G wake, continue `Read` (try syscall again, get data).

Kết quả: **goroutine viết blocking-style code, runtime convert thành non-blocking**. Programmer không care async. Netty-style callback hell avoid. Đây là lý do Go concurrent code clear hơn Java reactive.

### 3.5. Garbage Collector

Go GC là **concurrent, tri-color mark-sweep, non-moving, non-generational**.

Không generational? Correct. Go team argue: Go allocation pattern khác Java (nhiều on-stack allocation, ít heap), generational overhead không justify.

Non-moving? Yes. Java compact heap; Go không. Trade-off: fragmentation, nhưng avoid pointer update cost.

Tri-color:
- White: chưa visit (candidate GC).
- Grey: visited, chưa scan children.
- Black: visited, children scanned.

Process:
1. STW initial mark: root (globals, stack of each goroutine) marked grey. ~100μs.
2. Concurrent mark: worker goroutine walk từ grey, mark children. App tiếp tục chạy với **write barrier** — khi app assign pointer vào field, barrier mark target grey (hoặc source — tùy variant).
3. STW final mark: finish marking. ~100μs.
4. Concurrent sweep: free object white. Reuse memory.

GC target: pause <1ms total. Typical production: 100-500μs. Đạt được trade-off CPU overhead (write barrier, mark workers).

**GOGC** env var: trigger GC khi heap grow X% so với sau GC lần trước. Default 100 (GC khi heap gấp đôi). `GOGC=200` GC ít hơn, heap to hơn, throughput cao hơn. `GOGC=50` GC nhiều, memory ít, latency tốt hơn.

**Soft memory limit** (Go 1.19+): `GOMEMLIMIT=2GiB` — GC cố giữ heap dưới limit, trigger sớm hơn khi gần limit. Khắc phục thiếu vắng MaxHeap.

### 3.6. Runtime init và main

Khi binary Go start:

1. OS exec binary. Entry `_rt0_amd64_linux` (runtime assembly) invoked.
2. Runtime init:
   - Allocate initial stack for main goroutine.
   - Init memory allocator, GC.
   - Init scheduler: create P's (= GOMAXPROCS), create initial M (main thread).
   - Init network poller thread.
3. Run init functions của mọi package (`init()` function, constant initialization).
4. Start main goroutine executing `main.main()`.
5. When `main` return, runtime exit. Không wait for other goroutine — process die.

Cold start: ~1-10ms typical. So với Java 1-10s. Difference là ngôn ngữ, không phải hardware.

## 4. Trade-off và quyết định thiết kế

### 4.1. Concurrent GC — pause vs throughput

Go chọn aggressive concurrent, tối ưu pause. Cost:
- Write barrier trên mỗi pointer assignment (~5-10ns per write).
- Mark worker tiêu CPU concurrent với app.
- Overall throughput thấp hơn Java G1/Parallel 10-30% cho heavy-allocation workload.

Khi nào quan trọng: hệ thống low-latency (real-time), hoặc nhiều heap (>100GB). Java ZGC competitive với Go GC cho low-pause; Java Parallel GC thắng throughput.

Go không có "choose GC". One GC, tuned một cách. Simplicity philosophy.

### 4.2. Preemption cost

Async preemption không miễn phí. Runtime gửi SIGURG, signal handler check preempt flag, save state. Cost: vài microsecond per preemption.

Typical: preemption vài lần/sec per goroutine CPU-bound. Overhead negligible. Nhưng CPU-bound workload heavy (math, compression) có thể thấy 1-3% overhead.

Fix: `runtime.LockOSThread()` lock goroutine với OS thread — avoid preemption. Rare case.

### 4.3. GOMAXPROCS auto-detect (container)

Default GOMAXPROCS = số CPU OS thấy. Problem: trong container với CPU limit 2 nhưng host 16 core, Go thấy 16 → quá nhiều P → oversubscribe → context switch overhead.

Go 1.15+ (gần đầy đủ 1.16) respect cgroup CPU limit automatically. Nhưng trước đó, library `uber-go/automaxprocs` phổ biến — import đọc cgroup, set GOMAXPROCS đúng.

Production tip: always verify với `runtime.GOMAXPROCS(0)` log lúc start. Ngạc nhiên nhiều khi container cap không respect.

### 4.4. Static binary — simplicity tradeoff

Static binary nặng hơn (bao gồm runtime + stdlib). Không share libgo với process khác. 100 service Go trên 1 host ~5GB binary nếu cùng runtime version.

Docker mitigate — layer share. Container image ~20-50MB (scratch + Go binary).

Dynamic linking với libc có thể (CGO_ENABLED=1 default), nhưng introduce dependency glibc version. Pure-Go builds (CGO_ENABLED=0) 100% static — portable mọi Linux distro, thậm chí scratch container.

## 5. Entry point: goroutine panic và recovery

```go
func main() {
    defer func() {
        if r := recover(); r != nil {
            log.Println("Recovered:", r)
        }
    }()
    go worker()  // goroutine riêng
    time.Sleep(time.Second)
}

func worker() {
    panic("boom")  // CRASH PROCESS
}
```

Panic trong goroutine không được recover ở goroutine khác → crash cả process.

Mỗi goroutine phải tự recover nếu không want crash:
```go
go func() {
    defer func() {
        if r := recover(); r != nil {
            log.Println("worker recovered:", r)
        }
    }()
    worker()
}()
```

Runtime mechanism:
1. `panic` bắt đầu stack unwind. Execute defer function từ top.
2. Nếu defer call `recover()` trong defer context, panic stopped, function return normal.
3. Nếu unwind đến top of goroutine mà không recover, runtime print stack trace, call `runtime.exit(2)` — kill process.

Đây là điều developer Java chuyển sang Go dễ bỏ sót — unhandled exception trong thread không kill JVM; unhandled panic trong goroutine kill process.

## 6. Kết nối với các phần khác

Khi đọc **Go Memory Model** (chương 16), happens-before guarantees của channel và mutex được implement bằng memory barrier tại runtime. GC write barrier là different concept nhưng similar instruction-level.

Khi đọc **Goroutines và Channels** (chương 17), bạn sẽ apply GMP model: thấy cấu trúc mới tính được "bao nhiêu goroutine concurrent" và "khi nào bị block".

Khi đọc **Java Virtual Threads** (chương 9), so sánh: Loom mimics Go scheduler. Mount/unmount = M attach/detach P. Carrier thread = M. Virtual thread = G. 15 năm Java học từ Go — honest imitation.

Khi đọc **Kubernetes controller** (chương 33), mọi controller loop Kubernetes là goroutine. Informer, reflector, work queue — tất cả orchestrate bằng channel + goroutine. Hiểu GMP là hiểu Kubernetes code.

Khi đọc **Docker** (chương 31), daemon Docker viết Go, dùng goroutine cho mọi request, netpoller cho socket listen. Architecture idiomatic Go.

---

Go runtime là ít biết đến nhưng is where the magic lives. Programmer Go không cần biết GMP để viết goroutine đơn giản. Nhưng khi performance problem xuất hiện — goroutine leak, GC pause, scheduling anomaly — kiến thức runtime là khác biệt giữa debug 10 phút và 10 giờ.

Go runtime là ví dụ cho triết lý: **runtime đủ mạnh để feature ngôn ngữ đơn giản work tốt, nhưng đủ nhỏ để không thành JVM-size**. Không VM trung gian. Không JIT. Compile-time type checked, runtime lightweight. Đó là balance mà Rust đẩy xa hơn nữa (không runtime GC), và Java đang cố bắt kịp (AOT, Loom). Go ngồi ở sweet spot giữa hai cực.
