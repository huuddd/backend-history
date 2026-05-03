# 16 — Go Memory Model

## 1. Bối cảnh lịch sử: ngắn hơn Java, nhưng không ít quan trọng

Năm 2009, khi Go mới release, memory model chỉ là vài đoạn văn trong spec. Ambiguity đủ. Năm 2014, Dmitri Vyukov (cùng người viết race detector) công bố Go memory model chính thức — dựa trên happens-before giống Java's JMM, nhưng ngắn hơn nhiều.

Năm 2022, Russ Cox (tech lead Go) viết lại memory model comprehensive — clarify một số edge case, align với modern hardware (ARM weakly ordered), và introduce official position về `sync/atomic`. Document này là nền tảng chính thức.

Ngắn hơn Java không nghĩa là đơn giản hơn physics. CPU cache, out-of-order execution, compiler reorder — cùng vấn đề, cùng nhu cầu formal model. Go chỉ expose ít primitive hơn: channel, mutex, atomic. Ít primitive → ít case để define → spec ngắn hơn.

## 2. Vấn đề cốt lõi: same physics, different primitives

Go, giống Java, chạy trên CPU hiện đại with:
- Out-of-order execution.
- Multi-level cache per core.
- Compiler reorder khi valid within single-thread.
- Weakly-ordered architecture (ARM) có ít guarantee về visibility order.

Và programmer Go cũng có thể có shared mutable state (slice, map, struct pointer). Nếu không synchronize, race condition tiềm ẩn.

Go differ Java ở philosophy: **khuyến khích không share state**. "Don't communicate by sharing memory; share memory by communicating." Channel là primary primitive. Mutex là secondary. Atomic là last resort.

Nhưng memory model vẫn cần — vì channel và mutex tự chúng là concurrent primitive, require formal semantics.

## 3. Cơ chế

### 3.1. Happens-before trong Go

Giống Java, Go định nghĩa happens-before là **partial order trên event**. Nếu A happens-before B, effect của A visible tại B.

Rules:
- **Program order** trong 1 goroutine: statement trước HB statement sau.
- **Goroutine creation**: `go f()` happens-before start của goroutine f.
- **Goroutine end không có rule đặc biệt**. Parent không HB end của child trừ khi sync explicit (channel, WaitGroup).
- **Channel send HB receive**: send của item X trên channel HB successful receive của X.
- **Channel close HB receive zero-value**: close chan HB receive returning zero.
- **Unbuffered channel receive HB send complete**: với unbuffered, receive sync với send.
- **Mutex**: Unlock trước call N HB Lock tại call N+1 (với same mutex).
- **sync.Once**: Do trả về HB mọi subsequent Do trả về — guarantee function chạy exactly once.
- **sync.WaitGroup**: last Done() HB any Wait() returning.

### 3.2. Channel semantics

Channel là concurrent primitive đặc trưng Go. Nhìn lại happens-before:

```go
ch := make(chan int, 1)  // buffered size 1
var data int

// goroutine A
data = 42           // write trước
ch <- 1             // send

// goroutine B
<-ch                // receive
fmt.Println(data)   // đọc data
```

Send HB receive. Program order: `data = 42` HB `ch <- 1`. Transitivity: `data = 42` HB `fmt.Println(data)`. An toàn read.

Unbuffered channel: send và receive là synchronization point. Both block until other ready. Effect: **rendezvous** — tại thời điểm exchange, cả hai goroutine "đồng bộ".

Buffered channel (size N): N send có thể complete không cần receive match. Semantics: receive item thứ K sync với send item thứ K. Nói cách khác, buffer cho phép N events "ahead" giữa send và receive.

### 3.3. Close semantics

```go
ch := make(chan int)
var data int

go func() {
    data = 42
    close(ch)
}()

<-ch            // channel closed, receive trả zero
fmt.Println(data)  // thấy 42
```

`close(ch)` HB receive returning zero. Pattern phổ biến: close channel như signal "work done", receiver wake up.

Range over channel:
```go
for v := range ch {  // iterate đến khi ch closed
    process(v)
}
```

### 3.4. sync.Mutex

```go
var mu sync.Mutex
var counter int

// goroutine A
mu.Lock()
counter++
mu.Unlock()

// goroutine B
mu.Lock()
x := counter
mu.Unlock()
```

Lock/Unlock của A HB Lock của B (next acquire). Mọi write trước Unlock của A visible sau Lock của B.

Implementation: `sync.Mutex` là semaphore + futex primitive. Fast path: CAS. Slow path (contention): park goroutine, park blocks runtime-level (không block OS thread).

`sync.RWMutex`: multiple reader OR single writer. Tốt khi read-heavy. Trade-off: overhead higher than Mutex for write-heavy; writer có thể starve nếu reader continuous.

### 3.5. sync/atomic

Lowest-level primitive. Atomic operation trên aligned integer/pointer.

```go
var counter int64

atomic.AddInt64(&counter, 1)       // atomic increment
current := atomic.LoadInt64(&counter)  // atomic read
```

Go 1.19 thêm `atomic.Int64` type — encapsulation better:
```go
var counter atomic.Int64
counter.Add(1)
current := counter.Load()
```

Atomic operation establish HB: Store HB subsequent Load của same variable. Light weight than mutex.

Use case: counter (metrics), flag (shutdown signal), lock-free queue build.

**Important**: atomic on non-aligned memory crash on some architecture (ARM 32-bit). Rule: use `atomic.Int64` type — runtime align đúng.

### 3.6. Race detector

Go có built-in race detector. Enable:
```bash
go run -race main.go
go test -race ./...
```

Detector instrument code: track memory access, record happens-before chain. Detect race: two access to same memory where at least one write, and no HB between them.

Cost: runtime ~10× slower, memory ~5-10× bigger. Enable trong CI và dev, không production.

Finding race là treasure — bug concurrent intermittent dễ "reproduce" với race detector.

### 3.7. Implementation chi tiết

Channel (`runtime/chan.go`):
```go
type hchan struct {
    qcount   uint      // total data in queue
    dataqsiz uint      // size of buffer
    buf      unsafe.Pointer  // circular buffer
    elemsize uint16
    closed   uint32
    sendx    uint      // send index
    recvx    uint      // receive index
    recvq    waitq     // list of waiting receivers
    sendq    waitq     // list of waiting senders
    lock     mutex     // protects all fields
}
```

Send operation:
1. Acquire lock.
2. Check if receiver waiting: direct copy value to receiver's memory, wake receiver. Unlock. Return.
3. Check if buffer has space: copy value to buffer, increment sendx. Unlock. Return.
4. Otherwise: add self to sendq, park goroutine. Lock released.
5. When receiver comes, it will take from sendq, copy value, wake sender.

Lock contention là tiềm ẩn khi channel có nhiều concurrent send/receive. Sharded channel (app-level) mitigate nếu cần.

## 4. Trade-off và quyết định thiết kế

### 4.1. Channel vs mutex — cuộc tranh cãi muôn thuở

"Use channel when communicating ownership of data or coordinating; use mutex when protecting shared state."

Channel ưu:
- Clear flow of data.
- Natural backpressure (buffered channel).
- Composable (select).
- Less bug-prone for ordering.

Channel nhược:
- Overhead higher than mutex (lock + copy).
- Blocking; risk of deadlock.
- Can't "read" state — must take.

Mutex ưu:
- Lightweight for simple guard.
- Read state without consuming.
- Familiar pattern.

Mutex nhược:
- Bug-prone (forgot to unlock, lock ordering deadlock).
- No composition (how to "wait on 2 mutex events" at once?).

Rule kỳ cựu:
- Workflow orchestration (fan-out, pipeline, pub-sub) → channel.
- In-memory cache/map guard → mutex.
- Counter, flag → atomic.

### 4.2. Context cancellation — propagation mẫu mực

```go
ctx, cancel := context.WithTimeout(parent, 5*time.Second)
defer cancel()

go func() {
    select {
    case <-ctx.Done():
        // cancelled or timeout
    case <-doWork():
        // normal complete
    }
}()
```

Context pattern: propagate cancellation down call tree. Cancel parent → all children cancel.

Implementation: context wrap "Done()" channel. Cancel close channel → receivers see closed. Clean propagation.

Every long-running Go function should accept `context.Context` as first arg. Convention universal.

### 4.3. Goroutine leak

Go không cung cấp "kill goroutine" từ bên ngoài. Goroutine chỉ exit khi function return.

Goroutine leak = goroutine stuck on blocking operation that never completes. Common cause:
- Receive on channel no one sends to (no close).
- Send on unbuffered channel no receiver.
- Waiting on mutex acquired and never released (bug).

Leaked goroutine + closure captures = memory leak. Over time, thousands of leaked goroutines → OOM.

Detection: `runtime.NumGoroutine()` log khi app idle. Pprof `/debug/pprof/goroutine?debug=1` dump all goroutine stacks.

Best practice: always pair send/receive with close signal. Use context for timeout. Don't fire-and-forget goroutine without completion path.

## 5. Entry point: race và fix

Code với race:
```go
var counter int

func increment() { counter++ }

func main() {
    for i := 0; i < 100; i++ {
        go increment()
    }
    time.Sleep(time.Second)
    fmt.Println(counter)  // <= 100, thường < 100
}
```

Run: `go run -race main.go`. Output:
```
==================
WARNING: DATA RACE
Read at 0x00c00001e0c0 by goroutine 8:
  main.increment()
      main.go:5

Previous write at 0x00c00001e0c0 by goroutine 7:
  main.increment()
      main.go:5
==================
```

Fix 1 — atomic:
```go
var counter atomic.Int64

func increment() { counter.Add(1) }
```

Fix 2 — mutex:
```go
var (
    mu      sync.Mutex
    counter int
)

func increment() {
    mu.Lock()
    counter++
    mu.Unlock()
}
```

Fix 3 — channel (aggregator pattern):
```go
incrementCh := make(chan struct{}, 100)

go func() {
    count := 0
    for range incrementCh {
        count++
    }
    fmt.Println("final:", count)
}()

for i := 0; i < 100; i++ {
    go func() { incrementCh <- struct{}{} }()
}
time.Sleep(time.Second)
close(incrementCh)
```

Channel idiomatic Go, nhưng overhead cao nhất. Atomic là preferred cho counter.

## 6. Kết nối với các phần khác

Khi đọc **Java Memory Model** (chương 8), Go spec rõ hơn và primitive fewer. Java có synchronized, volatile, Atomic*. Go có channel, Mutex, atomic. Cùng physics, khác ergonomics.

Khi đọc **Goroutines và Channels** (chương 17), bạn sẽ dùng HB everywhere — nhưng tacitly. Idiomatic code tuân HB bởi convention, không cần manual reasoning.

Khi đọc **Kafka consumer Go** (chương 23), concurrent pattern (worker pool, fan-out) dựa trên channel + select. HB implicit giữa send và receive.

Khi đọc **Kubernetes source** (implied), client-go có informer + shared indexer — concurrent data structure with RWMutex + channel. Production-grade concurrent code Go.

---

Go memory model đơn giản về spec, nhưng không thoát physics. Every language on modern hardware faces same reality: CPU lie, compiler lie, memory is not serial. Go chọn expose fewer primitive — và thường đủ.

"Share memory by communicating" là beautiful slogan, và trong practice rất effective. Khi bạn refactor shared-state code sang channel-based, bug race thường disappear — không phải vì channel magic, mà vì channel force bạn nghĩ về data flow explicit. **Structure of code becomes structure of concurrency.**

Với engineer đến từ Java concurrent heavy, Go feel restrictive. Với engineer đến từ Python/Node threading, Go feel powerful. Verdict thường phụ thuộc workload — và để biết, phải viết code Go concurrent đủ nhiều để memory model trở thành instinct, không phải reference lookup.
