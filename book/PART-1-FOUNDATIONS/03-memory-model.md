# 03 — Memory Model

## 1. Bối cảnh lịch sử: từ mainframe đến virtual memory

Trước thập kỷ 1960, memory là một thứ đơn giản đến đáng sợ. Mỗi program nhìn thấy toàn bộ RAM vật lý. Địa chỉ bạn gõ trong code chính xác là địa chỉ trên physical RAM. Nếu program của bạn ghi vào địa chỉ 0x1000, CPU gửi tín hiệu đến chân bus với số 0x1000, và RAM chip trả về (hoặc ghi vào) cell tương ứng. Không có lớp trung gian nào.

Mô hình này sụp đổ khi hai điều xảy ra đồng thời: **multiprogramming** (nhiều program chạy cùng lúc) và **RAM trở nên đắt hơn tương đối so với yêu cầu của program**. Nếu program A dùng 64KB và program B dùng 64KB, mà máy chỉ có 128KB, thì tốt; nhưng A phải biết nó ở đoạn 0-64KB và B ở 64-128KB — tức là compiler phải biết trước layout. Nếu A crash và ghi đè lên memory của B, cả hệ thống sập.

Giải pháp — được nghiên cứu từ đầu thập kỷ 60, thương mại hóa trong Atlas computer (Manchester, 1962) và sau đó trong IBM System/360 — là **virtual memory**. Ý tưởng: mỗi program nhìn thấy một không gian địa chỉ ảo riêng, bắt đầu từ 0. Một lớp phần cứng — sau này gọi là **MMU** (Memory Management Unit) — dịch địa chỉ ảo sang địa chỉ vật lý thực theo một **page table** mà OS duy trì. Kết quả: program A và B đều "thấy" mình sở hữu toàn bộ address space, nhưng thực tế OS ánh xạ chúng vào các phần khác nhau của physical RAM. Nếu A cố truy cập vào page B sở hữu, MMU không tìm thấy mapping và raise **page fault** — kernel catch, detect đây là invalid access, và gửi SIGSEGV.

Thế giới lập trình hiện đại được xây trên nền virtual memory. Không có nó, không có process isolation; không có process isolation, không có multi-tenancy; không có multi-tenancy, không có cloud computing. Một phát minh 1960s vẫn là pillar của hạ tầng 2024.

## 2. Vấn đề cốt lõi: một giả tưởng cần thiết

Virtual memory giải quyết bốn vấn đề cùng lúc, và đó là lý do nó trở thành universal:

**Isolation**: mỗi process có address space riêng. Bug trong process A không corrupt memory của process B. Đây là nền tảng bảo mật của mọi OS hiện đại — bạn không thể đọc memory của browser từ một text editor, kể cả nếu cả hai cùng user.

**Lạm dụng RAM ảo > RAM vật lý**: tổng virtual memory của tất cả process có thể vượt RAM vật lý. OS swap page không dùng ra đĩa. Lần đầu process truy cập page, nó page fault, OS load từ đĩa. Đây là cách máy với 16GB RAM có thể chạy 50 process mỗi process "thấy" vài GB.

**Lazy allocation**: khi bạn `malloc(1GB)`, OS không cấp 1GB ngay. Nó chỉ đánh dấu 1GB trong virtual space. Page vật lý chỉ được cấp khi bạn thực sự ghi vào page đó (demand paging). Đây là lý do `top` của bạn có thể thấy "VIRT: 20GB" mà RAM chỉ 16GB — VIRT là reserved, không phải used.

**Shared memory và copy-on-write**: hai process có thể map cùng một physical page (shared library `libc.so` không phải load hai lần cho hai process). fork() dùng CoW — parent và child share mọi page đến khi một bên ghi. Đây là nền của Unix model.

Trade-off: mỗi lần truy cập memory cần dịch địa chỉ, nên có **TLB** (Translation Lookaside Buffer) — cache của page table — và TLB miss tốn vài chục nanosecond, TLB flush khi context switch tốn hơn. Virtual memory không miễn phí, nhưng đã rẻ đến mức không ai viết code cho máy không có nó nữa.

## 3. Cơ chế hoạt động bên trong

### 3.1. Địa chỉ ảo, page table, và MMU

Trên x86-64, virtual address dài 48 bit (= 256 TB không gian ảo). Thực tế phần cứng hiện tại thường chỉ dùng 48 bit; mở rộng 57-bit (5-level paging) tồn tại nhưng hiếm. Physical address thường ngắn hơn — máy laptop 64GB có physical address ~36 bit.

Page là đơn vị nhỏ nhất của mapping: **4 KB** mặc định trên x86. Cũng có **huge pages** — 2MB hoặc 1GB — dùng cho database và JVM heap lớn, vì fewer page table entries → ít TLB pressure. Postgres `huge_pages=on` là một knob quan trọng khi heap lớn.

Page table là cây 4 cấp (trên x86-64): PML4 → PDPT → PD → PT. Mỗi cấp index bởi 9 bit của virtual address. Đi từ top xuống, CPU dùng register `CR3` (chứa physical address của PML4) làm gốc, walk xuống qua từng cấp, cuối cùng lấy được physical frame number, cộng với offset 12 bit thấp của virtual address → physical address.

Đi cây này cho mỗi memory access sẽ khủng khiếp. Đây là lý do có TLB — cache hardware nhỏ (thường 64-1024 entry) lưu kết quả gần đây của page table walk. TLB hit: memory access ~1 cycle. TLB miss: page walk (có thể 100+ cycle). TLB flush (khi context switch process): mọi access sau đó là miss cho đến khi TLB warm lại — đây là một phần "hidden cost" của context switch mà không hiển thị trong profiler.

### 3.2. Memory layout của một process

Khi Linux exec một binary, nó setup virtual address space với layout tiêu chuẩn:

```
0xFFFFFFFFFFFFFFFF ┌───────────────────┐  Top of virtual space
                   │   Kernel space    │  ← process không truy cập được
0xFFFF800000000000 ├───────────────────┤
                   │       ...         │  canonical address gap
0x00007FFFFFFFFFFF ├───────────────────┤  Top of user space
                   │      Stack        │  ← grows down
                   │        ↓          │
                   ├───────────────────┤
                   │   (unmapped)      │
                   ├───────────────────┤
                   │   Memory-mapped   │  shared libraries, mmap()
                   │      region       │
                   ├───────────────────┤
                   │        ↑          │
                   │       Heap        │  ← grows up, malloc/mmap
                   ├───────────────────┤
                   │   BSS (zero)      │  uninitialized global vars
                   │   Data (initialized)│ initialized global vars
                   │   Text (code)     │  read-only executable
0x0000000000400000 ├───────────────────┤
                   │   (unmapped)      │  guard vs NULL deref
0x0000000000000000 └───────────────────┘
```

**Text segment** chứa code, map read-only và executable từ binary. Vì read-only, nó có thể shared giữa nhiều process chạy cùng binary — chạy 100 instance của `/bin/bash`, chỉ một copy text trong RAM.

**Data/BSS** chứa global và static variable. Data là initialized (có giá trị cụ thể trong binary); BSS là uninitialized (kernel zero-fill). BSS không chiếm chỗ trong binary — chỉ có header nói "dành N byte, zero", tiết kiệm disk.

**Heap** grows up, managed bởi allocator (glibc malloc, jemalloc, tcmalloc). Khi allocator cần thêm, nó gọi `brk()` để đẩy heap edge, hoặc `mmap()` để lấy một region mới.

**Stack** grows down. Mỗi thread có stack riêng. Default stack size trên Linux: 8MB cho main thread, thường 2MB cho thread phụ (pthread). Nếu đệ quy quá sâu, stack chạm **guard page** (unmapped page bên dưới stack) → page fault → SIGSEGV — đây là "stack overflow". Không phải thiết kế lỗi; là thiết kế: guard page tồn tại chính để detect overflow trước khi corrupt heap.

**Memory-mapped region** nằm giữa, chứa shared libraries (`libc.so`, `libssl.so`, v.v.) và các vùng mmap() tùy ý. Khi bạn `mmap()` một file, kernel tạo mapping ở đây; lần đầu bạn đọc một byte, page fault, kernel đọc page từ đĩa và map vào. Đây là cách `cat file | less` và nhiều tool đọc file lớn: không `read()` toàn bộ vào heap, mà `mmap()` và OS xử lý paging.

### 3.3. Stack vs Heap: cùng memory, rất khác cách dùng

Stack allocation là gần như miễn phí: một instruction `SUB RSP, N` để đẩy stack pointer xuống, và bạn có N byte. Deallocation khi function return: `ADD RSP, N`. Không cần tra free list, không cần lock. Fast, predictable.

Heap allocation đắt hơn nhiều. Allocator phải:
1. Tìm free block đủ lớn trong free list (tốn O(log N) với tree-based allocator, O(1) amortized với size-class allocator).
2. Split block nếu lớn hơn cần.
3. Update metadata.
4. Trong multithread context, lock hoặc CAS trên free list.

Allocation từ heap có thể 10-100ns; từ stack là 1ns. Đây là lý do performance-critical code thường preallocate buffer trên stack hoặc heap pool, tránh malloc trong hot path.

Nhưng stack có giới hạn quan trọng: **kích thước cố định ngay khi tạo thread**, và **object không sống qua khỏi function**. Nếu bạn allocate 1MB trên stack và function return, 1MB ấy biến mất; nếu bạn return pointer đến nó, bạn có dangling pointer và undefined behavior. Đây là lý do language runtime có escape analysis: compiler phân tích xem object có "thoát" khỏi function không (return, lưu vào biến bên ngoài, v.v.); nếu không, allocate trên stack — nhanh hơn nhiều, không cần GC.

Go và JVM đều làm escape analysis. Trong Go, nếu bạn `return &foo` với foo là local, compiler detect escape và allocate foo trên heap thay vì stack. JVM HotSpot C2 compiler làm tương tự — đây là lý do tạo nhiều object short-lived trong Java không đắt như sách giáo khoa dọa: một phần object được stack-allocated và không bao giờ chạm GC.

### 3.4. Copy-on-Write sau fork

fork() không copy page của parent. Mọi page được đánh dấu read-only và shared. Khi bên nào write, MMU page fault, kernel detect đây là CoW page, cấp page vật lý mới, copy nội dung, đánh dấu read-write, và writer tiếp tục. Từ góc nhìn cả parent và child, memory trông như đã được copy — nhưng thực tế chỉ các page bị modified mới thực sự được copy.

Tại sao quan trọng? Vì pattern Unix phổ biến nhất là `fork() + exec()`: shell spawn process. Sau fork, child gọi exec() ngay — thay toàn bộ memory space bằng binary mới. Nếu fork() copy thực sự, bạn vừa phí cả gigabyte data chỉ để vứt đi 1ms sau. CoW biến `fork()` từ O(heap size) thành O(page table size) — rẻ hơn hàng trăm lần.

Có một trap của CoW ít ai biết: **Redis BGSAVE**. Khi Redis dump RDB, nó fork child process; child iterate toàn bộ dataset và ghi xuống đĩa. Trong lúc ấy, parent tiếp tục phục vụ write — nhưng mỗi write vào một page mới trigger CoW copy. Nếu dataset 100GB và write rate cao, CoW copy có thể làm gấp đôi RAM usage trong snapshot. Đây là lý do Redis docs cảnh báo "reserve 2x memory" — không phải vì code tệ, mà vì CoW physics.

### 3.5. malloc() thực sự làm gì

`malloc(size)` trong glibc là implementation phức tạp (ptmalloc2). Mô hình đơn giản hóa:

- Có các "arena" — mỗi thread (hoặc nhóm thread) có arena riêng để tránh lock contention.
- Mỗi arena có các **free list** theo **size class**: 8 byte, 16, 32, 64, ..., 1024, rồi các "large bin" cho kích thước lớn hơn.
- Allocation: round size lên size class gần nhất, pop một free block từ list tương ứng. Nếu list rỗng, split một block lớn hơn. Nếu không có block nào đủ, gọi `sbrk()` hoặc `mmap()` xin thêm từ kernel.
- Deallocation: push block về free list phù hợp; coalesce với neighbor nếu có thể, giảm fragmentation.

Đây là lý do `malloc()` không trả memory về OS ngay sau `free()`: vẫn giữ trong free list để lần `malloc()` tiếp theo reuse. RSS (Resident Set Size — RAM thực dùng) thường cao hơn memory thực sự app đang cần. Đây là nguồn của những câu hỏi "tại sao JVM không release memory sau GC?" — không phải bug, là thiết kế: giữ memory là tiết kiệm syscall trong tương lai.

**Fragmentation** là vấn đề thực. Nếu bạn allocate 100 byte, free, allocate 200 byte — có thể block 100 byte kia không đủ cho 200 byte, nhưng nằm giữa hai block đang dùng → không merge được → "hole". Sau nhiều giờ chạy, heap có thể nhiều hole, tổng free space đủ nhưng không block nào đủ lớn cho request tiếp theo → phải xin thêm từ OS → RSS tiếp tục tăng dù logical usage không đổi. Đây là lý do restart định kỳ vẫn phổ biến trong production — không phải vì memory leak thực sự, mà vì fragmentation.

### 3.6. Garbage Collection: bản chất

Khi runtime quản lý memory (JVM, Go, Python, JavaScript, .NET), programmer không free. GC phải tìm object nào không còn dùng và thu hồi.

**Reference counting** (Python, Swift): mỗi object có counter. Tăng khi có reference mới, giảm khi reference đi. Đến 0 → free. Đơn giản nhưng hai vấn đề: (1) overhead mỗi assignment; (2) không handle cycle (A → B → A → GC miss cả hai).

**Mark and sweep** (JVM, Go): từ GC root (global, stack, register), traverse object graph, mark reachable. Sau đó sweep — free unmarked. Handle cycle tốt (không reachable thì cycle cũng không matter). Trade-off: phải pause world để traverse (hoặc implement concurrent).

**Generational GC** (JVM): quan sát rằng most object die young. Chia heap thành young gen và old gen. Minor GC chỉ collect young — nhanh, tần suất cao. Object sống sót vài minor GC → promote lên old gen. Major GC collect old — chậm, ít tần suất. Tối ưu cho allocation pattern thực tế.

**Concurrent GC** (Go GC, JVM ZGC/Shenandoah): collect song song với application thread. Dùng tri-color marking (white = unreached, grey = reached nhưng chưa scan children, black = done). Write barrier intercept mọi assignment trong lúc GC chạy để maintain invariant. Pause time rất thấp (< 1ms) nhưng throughput giảm (vì write barrier).

Trade-off fundamental: **pause time vs throughput vs memory overhead**. Không có GC nào tối ưu cả ba. Go GC tối ưu pause (< 1ms target) — đánh đổi throughput thấp hơn và CPU usage cao hơn khi GC chạy. JVM G1 cố cân bằng. JVM ZGC tối ưu pause ở heap rất lớn (TB scale) — đánh đổi memory overhead (colored pointer dùng 4 bit metadata trong pointer, đòi compressed class pointer trick).

## 4. Các quyết định thiết kế và trade-off

### 4.1. Manual vs Managed: hai triết lý

C và C++ chọn manual memory management. Lý do: control tuyệt đối, predictability, no pause. Đánh đổi: bug. Nghiên cứu của Microsoft (2019) cho thấy ~70% security vulnerability trong codebase C/C++ của họ là memory safety bug (use-after-free, buffer overflow, double-free). Ba thập kỷ kỹ thuật đã không loại bỏ được lớp bug này; không phải vì kỹ sư kém, mà vì C lang design không cho compiler đủ thông tin để verify.

Java, Go, Python chọn managed (GC). Memory safety by construction — bạn không thể dangling pointer, không thể use-after-free. Đánh đổi: pause, overhead, less control. Cho 95% application, đánh đổi này xứng đáng; cho 5% (database engine, game engine, HFT) không chấp nhận được.

Rust chọn **một con đường thứ ba**: ownership và borrow checker ở compile time. Không GC, không manual free — compiler chèn free ở điểm chính xác dựa trên ownership. Cost: learning curve cao hơn, compile time chậm hơn, một số pattern khó biểu diễn. Lợi ích: memory safety như managed language với performance như C. Đây là lý do Rust được adopt dần dần cho Linux kernel, Firefox, Chromium, và các hệ thống nơi cả safety lẫn performance đều quan trọng.

### 4.2. Page size: 4KB vs 2MB (Huge Pages)

Default page 4KB được chọn năm 1990s khi RAM vài MB. Giờ RAM TB, 4KB page nghĩa là page table khổng lồ: 1TB heap / 4KB = 256 triệu page entries. TLB chỉ cache ~1000 entries — tỷ lệ miss cực cao.

**Huge pages** (2MB trên x86) giải quyết: với 2MB page, 1TB heap = 500K entries — TLB coverage tốt hơn nhiều. JVM với `-XX:+UseLargePages` có thể tăng throughput 5-10% cho heap lớn. Postgres `huge_pages=on` giảm CPU overhead của shared_buffers mapping.

Đánh đổi: (1) fragmentation nặng hơn — cấp 2MB kể cả cần 100KB; (2) lazy allocation kém hiệu quả — demand paging một page 2MB có nghĩa là một disk read 2MB; (3) requires pre-allocation on some systems (`vm.nr_hugepages`). Nên dùng cho workload heap lớn, long-lived; không cho shell script linh tinh.

### 4.3. Stack size: trade-off của concurrency

Stack 8MB mặc định là di sản từ thời thread ít. Với 10,000 thread × 8MB = 80GB virtual — oh chưa phải thực, vì lazy allocation chỉ dùng RAM khi chạm. Nhưng mỗi thread có cost thực: kernel task_struct, TLB entry cho stack, syscall overhead để setup.

Goroutine Go chọn một đường khác: **stack nhỏ và growable**. Goroutine bắt đầu với 2KB stack. Khi cần thêm, runtime detect (mỗi function prologue có check), allocate stack lớn hơn, copy nội dung, update pointer. Một goroutine có thể ran 10,000 cùng lúc với total stack usage vài MB.

JVM Virtual Thread (Project Loom, Java 21) copy gần như y hệt mô hình này. Frame không lưu trên OS stack; lưu trong heap. Khi virtual thread block, frame được park; khi unblock, mount vào carrier thread. Về bản chất, đây là cách Java "copy" goroutine — và Oracle thừa nhận điều đó trong các presentation.

## 5. Entry point: memory layout của `/bin/ls`

Hãy theo một ví dụ cụ thể. Bạn gõ `ls` trong shell. Sau execve:

1. Kernel đọc ELF header của `/bin/ls` (binary ~140KB).
2. Map `.text` của ls (~80KB) read-only executable ở 0x400000.
3. Map `.data` và `.bss` (~5KB) read-write.
4. Setup stack 8MB ở vùng top user space, ghi argv và envp vào.
5. Load `ld-linux-x86-64.so.2` (dynamic linker, ~180KB). Jump vào nó.
6. Dynamic linker đọc `.dynamic` của ls để biết cần `libc.so.6` (~2MB), `libselinux.so.1` (~200KB), `libcap.so.2` (~50KB), ...
7. Mỗi library map vào memory-mapped region. Lưu ý: nếu process khác đã load cùng libc, page của text segment là shared — physical memory chỉ dùng một lần.
8. Resolve symbols (ví dụ `printf` trong ls reference đến libc).
9. Gọi `_init` của mỗi library (constructor global).
10. Jump vào `_start` → `__libc_start_main` → `main(argc, argv)` của ls.
11. ls gọi `getdents64()` syscall để đọc directory entries, format output, `write(1, ...)` ra stdout.
12. `exit(0)` → kernel cleanup → zombie → parent (shell) `wait()`, reap.

Tổng memory: virtual ~10MB (bao gồm libc, v.v.), physical khoảng 500KB-1MB (các page thực sự chạm). Tổng thời gian: ~5-20ms trên máy hiện đại, phần lớn dành cho dynamic linker resolve symbol.

Đây là khởi động **nhanh nhất** — một static binary Go có thể nhanh hơn (không dynamic link, `_start` gần như jump thẳng vào main). Java thì ngược lại — JVM phải init hàng trăm class trước khi main(), cold start thường 500ms-5s.

## 6. Kết nối với các phần khác

Chương này đặt nền cho rất nhiều thứ sau. Khi đọc **Java Memory Model** (chương 8), bạn sẽ thấy heap JVM ngồi trong memory-mapped region của process — chỉ là một block lớn JVM tự quản lý. GC chạy trên block này. Khi đọc **Go Runtime** (chương 15), bạn sẽ thấy Go heap tương tự nhưng quản lý khác — chia theo size class như tcmalloc.

Khi đọc **Postgres Internals** (chương 26), bạn sẽ gặp `shared_buffers` — vùng shared memory mà tất cả Postgres backend share để cache disk page. Đây là shared memory trực tiếp của OS, map qua `shmget()` hoặc `mmap(MAP_SHARED)`. Mỗi query nhìn vào shared_buffers trước khi chạm disk.

Khi đọc **Redis Internals** (chương 29), bạn sẽ thấy Redis single-process single-threaded chủ yếu ăn RAM — và mọi optimization (RDB snapshot fork, maxmemory policy, LRU eviction) đều là phản ứng với physics của memory model này.

Khi đọc **Docker và Namespace** (chương 31), bạn sẽ thấy container chỉ là process với memory cgroup limit. OOM killer trong cgroup hoạt động như OOM killer ở level máy — khi container vượt limit, kernel giết process trong container. Đây là lý do `OOMKilled` trong Kubernetes là lỗi memory của application, không phải "máy hết RAM".

---

Memory không phải là một khối RAM đơn thuần. Nó là **tầng abstraction sâu** — virtual address space do MMU dịch, page table do kernel quản lý, heap do allocator quản lý, object do runtime (GC) quản lý, struct do programmer quản lý. Mỗi tầng che giấu phức tạp và tạo phức tạp mới. Một kỹ sư giỏi biết mỗi tầng đang làm gì, và khi bug xuất hiện — high RSS, GC pause dài, fragmentation, OOM — có thể nhảy xuống đúng tầng để sửa.

Thế giới được xây trên một giả tưởng: mỗi process nghĩ mình sở hữu máy. Đó là giả tưởng hiệu quả nhất trong lịch sử computing — và nó hoạt động vì hàng ngàn kỹ sư trong sáu thập kỷ đã không ngừng nỗ lực để duy trì nó.
