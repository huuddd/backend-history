# 04 — I/O và System Calls

## 1. Bối cảnh lịch sử: hai mươi năm đánh nhau với syscall overhead

Năm 1999, một kỹ sư tại Cisco tên Dan Kegel viết một bài essay nổi tiếng — "The C10K problem". Câu hỏi đơn giản: **làm sao để một server xử lý mười nghìn client đồng thời?** Ở thời điểm đó, đáp án mặc định là "one thread per connection" — mỗi client một thread OS, mỗi thread block trên `read()` chờ data. Với 10,000 client, cần 10,000 thread × 8MB stack = 80GB virtual memory, cộng context switch overhead gần như giết hết CPU. Không khả thi.

C10K ép ngành công nghiệp tìm đường khác. Các hệ thống Unix truyền thống có `select()` — kiểm tra nhiều fd một lúc — nhưng giới hạn 1024 fd và O(N) mỗi lần gọi. Linux 2.6 (2003) đẻ ra **epoll**, FreeBSD có **kqueue**; cả hai cho phép check sẵn sàng của hàng nghìn fd trong O(1) per event. Nginx (2004), Node.js (2009), Netty (2004) đều được build quanh epoll/kqueue. Từ đó, "một thread phục vụ 10,000 connection" trở thành hiện thực phổ biến.

Nhưng epoll vẫn có overhead: mỗi I/O operation là một syscall. Khi bạn phục vụ 1 triệu request/giây, bạn đang làm hàng triệu syscall/giây, mỗi syscall ~100ns — tổng 100ms/giây CPU chỉ để crossing giữa userspace và kernelspace. Với workload rất I/O-heavy (database, message queue), syscall overhead thành bottleneck thực.

Năm 2019, Jens Axboe tại Facebook release **io_uring** trong Linux 5.1. Ý tưởng: thay vì syscall mỗi operation, application và kernel share hai ring buffer trong memory — submission queue và completion queue. Application ghi submission vào ring, kernel đọc và xử lý, ghi kết quả vào completion ring. Không syscall per I/O. Batch hàng trăm operation trong một syscall duy nhất (hoặc zero syscall với polling mode).

Ba mươi năm lịch sử I/O Linux tóm tắt lại là: **giảm cost mỗi I/O operation** — từ blocking read, sang select, sang epoll, sang io_uring. Mỗi bước đều được driven bởi một ứng dụng không thể chạy với công nghệ cũ. C10K ép ra epoll; database IO-intensive và 100Gbps network card ép ra io_uring. Công nghệ không tự tiến hóa; **workload tiến hóa**, và công nghệ phản ứng.

## 2. Vấn đề cốt lõi: tại sao I/O khó

I/O chạm ba thực tế không thể thay đổi:

**Tốc độ ánh sáng và physics của disk**. CPU chạy ở vài GHz — một cycle ~0.3 nanosecond. RAM access ~80ns. SSD NVMe read ~100μs (100,000 ns). HDD seek ~10ms (10 triệu ns). Network round-trip trong data center ~500μs, cross-region ~100ms. Tỷ lệ: nếu CPU cycle là 1 giây, thì RAM access là 4 phút, SSD read là 4 ngày, HDD là 1 năm, cross-region là 30 năm. **Mọi design quyết định cho I/O đều là nỗ lực tránh lãng phí 4 phút đến 30 năm.**

**Asynchronous by nature**. Khi code của bạn gửi request đến disk hoặc network, nó không thể cứ đứng chờ — lãng phí CPU khủng khiếp. Hoặc bạn block thread và để OS scheduler cho thread khác chạy (thread-per-connection), hoặc bạn không block và xử lý event khi I/O hoàn tất (event loop). Hai con đường này là hai nguyên mẫu của mọi server hiện đại.

**Syscall boundary**. Userspace không truy cập phần cứng trực tiếp. Mọi I/O phải qua kernel. Mỗi syscall là một context switch — save register, switch page table (trong một số trường hợp), kernel validation, xử lý, trả về. Post-Meltdown/Spectre (2018), syscall đắt hơn đáng kể vì kernel phải flush branch predictor và isolate page table. Một syscall có thể tốn 500ns thay vì 100ns trước đây. Khi workload làm triệu syscall/giây, đây là CPU cost lớn.

## 3. Cơ chế hoạt động

### 3.1. Syscall: lối đi từ userspace đến kernel

Trên x86-64, syscall dùng instruction `SYSCALL`. Nó không phải function call thông thường:
1. CPU save `RIP` (instruction pointer) vào `RCX`, save `RFLAGS` vào `R11`.
2. Load `RIP` từ `MSR_LSTAR` register (địa chỉ kernel syscall entry point, `entry_SYSCALL_64`).
3. Switch từ ring 3 (user) sang ring 0 (kernel), cho phép privileged instruction.
4. Kernel đọc syscall number từ `RAX`, argument từ `RDI`, `RSI`, `RDX`, `R10`, `R8`, `R9`.
5. Kernel gọi handler tương ứng trong bảng `sys_call_table` (ví dụ `sys_read` cho `read()`).
6. Handler thực hiện, kết quả trong `RAX`.
7. `SYSRET` instruction trả về userspace, restore `RIP` từ `RCX`.

Tại sao syscall đắt hơn function call: (1) privilege transition cần hardware check; (2) kernel stack khác user stack, phải switch; (3) post-2018, kernel phải clear CPU cache/predictor để chống side-channel (KPTI — Kernel Page Table Isolation). Cost: 100-500ns per syscall trên phần cứng hiện đại.

Vì thế giảm số syscall là optimization đáng giá. `sendfile()` syscall send file ra socket mà không copy data qua userspace — thay vì `read()` + `write()`, chỉ một syscall và zero-copy. Nginx, Kafka đều dùng `sendfile` để đạt throughput cao.

### 3.2. Blocking I/O: simple và đắt

```c
char buf[4096];
ssize_t n = read(fd, buf, sizeof(buf));
```

Đơn giản. Nhưng bên dưới: kernel gọi vào driver (hoặc network stack), nếu data chưa có, kernel đánh dấu task `TASK_INTERRUPTIBLE` và schedule task khác chạy. Task của bạn ngủ. Khi data đến (interrupt từ NIC, IRQ từ disk controller), kernel wake task, copy data vào `buf`, return số byte đọc.

Đơn giản về model, nhưng: (1) thread block — không làm việc khác được; (2) mỗi connection cần thread riêng nếu muốn concurrent; (3) context switch giữa thread đắt ở quy mô lớn.

Mô hình này vẫn còn giá trị. Servlet Java cổ điển, PostgreSQL backend process, PHP-FPM — tất cả thread-per-request. Với vài trăm connection, đơn giản và hiệu quả. Với 10K+, cần mô hình khác.

### 3.3. Non-blocking I/O và busy wait

```c
fcntl(fd, F_SETFL, O_NONBLOCK);
ssize_t n = read(fd, buf, 4096);
if (n < 0 && errno == EAGAIN) {
    // chưa có data — không block, trả về ngay
}
```

Non-blocking giải quyết "không block thread" nhưng tạo vấn đề mới: làm sao biết khi nào data ready? Polling (gọi read() trong vòng lặp chờ `EAGAIN` biến mất) đốt CPU 100%. Rõ ràng là không đường.

### 3.4. I/O Multiplexing: select, poll, epoll

**select** (1983, BSD): cho kernel một bitmap của fd muốn watch; kernel block đến khi ít nhất một ready, trả về bitmap ready. O(N) scan tại kernel và userspace. Giới hạn FD_SETSIZE = 1024 fd (hardcode trong header). Không scale.

**poll** (1986, System V): tương tự select nhưng truyền array thay vì bitmap — không giới hạn fd count. Vẫn O(N).

**epoll** (2002, Linux 2.6): khác biệt chất:
- `epoll_create()` tạo một "epoll instance" — struct trong kernel maintain ready list.
- `epoll_ctl(epfd, EPOLL_CTL_ADD, fd, event)` đăng ký fd cần watch, một lần duy nhất.
- `epoll_wait(epfd, events, max, timeout)` block đến khi có event, trả về array chỉ những fd ready.

O(1) per event. Không scan. Kernel maintain ready list qua callback — khi data đến socket, network stack callback vào epoll để thêm fd vào ready list. Scale đến hàng triệu fd.

Edge-triggered vs level-triggered: level-triggered (mặc định) báo event liên tục cho đến khi bạn drain hết data. Edge-triggered báo đúng một lần khi state chuyển (ví dụ từ not-ready sang ready). Edge-triggered performance cao hơn chút (ít syscall) nhưng dễ bug — nếu bạn không drain hết data trong một lần, bạn mất dấu và hang mãi. Nginx dùng edge-triggered; Netty mặc định level-triggered.

### 3.5. io_uring: ring buffer và zero syscall

io_uring có hai ring trong shared memory:
- **Submission Queue (SQ)**: userspace ghi "Submission Queue Entry" (SQE) mô tả operation (loại op, fd, buffer, size).
- **Completion Queue (CQ)**: kernel ghi "Completion Queue Entry" (CQE) với kết quả.

Flow:
1. Userspace ghi SQE vào SQ (atomic increment tail pointer).
2. Gọi `io_uring_enter()` syscall — hoặc không gọi nếu dùng polling mode (kernel thread poll SQ).
3. Kernel đọc SQE, thực hiện, ghi CQE vào CQ.
4. Userspace đọc CQE (atomic increment head pointer).

Lợi ích:
- Batch: một `io_uring_enter()` có thể submit 256 ops.
- Polling mode: kernel thread (`io_uring_sqpoll`) watch SQ, không cần syscall — zero syscall cho application.
- Unified: `io_uring` xử lý file read/write, socket send/recv, accept, connect, poll, open, close — tất cả qua cùng interface. Trước đây mỗi loại có API khác (epoll cho socket, AIO cho disk — và Linux AIO thì nổi tiếng broken).

Adoption: PostgreSQL 16 (2023) thêm hỗ trợ async I/O qua io_uring (experimental). Rust async runtime tokio-uring build trên nó. ScyllaDB (high-perf Cassandra clone) toàn bộ I/O là io_uring.

Đánh đổi: complexity. Ring buffer có ordering subtle, memory barrier cần đúng, programming model khác hẳn epoll. Đa số app không cần — epoll đủ. io_uring dành cho khi bạn đang đo từng microsecond.

### 3.6. Java NIO và Netty

Java 1.4 (2002) thêm NIO — Non-blocking I/O. `Selector` wrap epoll/kqueue/IOCP. `Channel` wrap fd. Lập trình NIO trực tiếp phức tạp — ByteBuffer flip/rewind, partial read handling, state machine cho mỗi connection.

**Netty** (2004, Trustin Lee) abstract lên trên NIO. Event loop thread xử lý N connection. Mỗi event đi qua pipeline của `ChannelHandler`: decode bytes → decode frame → decode message → business logic. Cùng event loop thread, không chuyển thread giữa các handler (trừ khi explicit offload). Kết quả: một Netty thread có thể phục vụ 10K+ connection với CPU thấp.

Netty là nền tảng của: Spring WebFlux, gRPC Java, Cassandra native protocol, Elasticsearch HTTP layer. Khi bạn dùng "reactive" trong Java, rất có thể bạn đang dùng Netty bên dưới.

### 3.7. Go net package: blocking style với non-blocking dưới hood

Trong Go, bạn viết:
```go
n, err := conn.Read(buf)
```

Code trông blocking. Goroutine "block" trên Read. Nhưng Go runtime không thực sự block OS thread. Runtime:
1. Setup conn với `O_NONBLOCK` ở kernel level.
2. Khi bạn gọi `Read`, nó thử `read()` ngay.
3. Nếu `EAGAIN`, runtime park goroutine (cất state), register fd với epoll, và return control cho scheduler.
4. Scheduler chạy goroutine khác trên cùng OS thread (M).
5. Runtime có "netpoller" thread chạy `epoll_wait`. Khi fd ready, netpoller unpark goroutine tương ứng, đưa vào run queue.
6. Scheduler tiếp tục goroutine, `read()` trả data, function trả về.

Kết quả: programmer viết code blocking style — đơn giản, không callback hell — nhưng chỉ dùng vài OS thread (GOMAXPROCS, thường = số CPU core) cho hàng triệu goroutine. Đây là trick Go — hide async complexity trong runtime.

Java Virtual Thread (Loom, Java 21) làm **gần như y hệt**. JVM wrap blocking call, detect khi block, park virtual thread (lưu stack frame vào heap), dùng carrier OS thread cho virtual thread khác. Hai mô hình hội tụ — 15 năm sau khi Go ra đời.

## 4. Các quyết định thiết kế và trade-off

### 4.1. Thread-per-connection vs Event loop: không có người thắng tuyệt đối

Thread-per-connection:
- Đơn giản: viết code tuần tự, stack trace bình thường, debug dễ.
- OK cho workload CPU-bound hoặc concurrency trung bình (vài trăm).
- Scale tệ khi số connection lớn (10K+).
- Ví dụ: PostgreSQL, PHP-FPM, Spring MVC (traditional).

Event loop:
- Scale tốt với C10K-C1M.
- Code phức tạp hơn — callback, promise, hoặc async/await để hide complexity.
- CPU-bound work trong event loop = chết (block loop).
- Ví dụ: Nginx, Node.js, Netty, Go (ẩn), Tokio.

Mô hình lai (Go goroutine, Java virtual thread): **tốt nhất của cả hai** — code blocking style, runtime handle async. Cost: runtime complexity. Hiện đang là default cho server mới — khó còn lý do viết callback-based code trong Java/Go hiện đại.

### 4.2. Zero-copy: không copy là nhanh nhất

`read()` + `write()` để gửi file ra socket: kernel copy disk → kernel buffer → user buffer → kernel buffer → NIC. Bốn copy.

`sendfile(out_fd, in_fd, offset, count)`: kernel copy disk → kernel buffer → NIC. Hai copy (và hai lần DMA).

`splice()`: dùng pipe làm buffer trong kernel, zero copy user-space.

`io_uring` với registered buffers: còn ít copy hơn.

Kafka dùng `sendfile` để serve message từ log file → socket; đây là một phần tại sao Kafka throughput cao — không bỏ CPU cycle cho bytes travel qua userspace. Đánh đổi: lose khả năng modify data trong transit (mã hóa, v.v.), nên TLS-enabled Kafka (SASL_SSL) không dùng sendfile được.

### 4.3. Direct I/O vs Buffered I/O

Mặc định, file I/O đi qua **page cache** của kernel — cache các page của file trong RAM. `read()` lần hai trên cùng data có thể không chạm disk. Tốt cho hầu hết workload.

**O_DIRECT** bypass page cache: mỗi `read()` xuống disk thực sự. Dành cho database (Oracle, MySQL InnoDB) — chúng tự cache (buffer pool) và không muốn double cache. Postgres KHÔNG dùng O_DIRECT — dùng page cache là một design choice đánh đổi (ít control hơn, nhưng code đơn giản, recovery tốt hơn).

Trade-off: O_DIRECT nhanh hơn cho app tự cache, nhưng alignment strict (buffer phải align 512B), và không share cache giữa process.

## 5. Entry point: một HTTP GET qua Netty server

Theo một request đi qua Netty server để thấy toàn bộ stack chạm vào nhau:

1. Client gửi TCP SYN. NIC của server nhận packet qua DMA → kernel network stack.
2. Kernel hoàn thành 3-way handshake, tạo socket trong `ESTABLISHED` state.
3. Kernel add socket fd vào epoll instance mà Netty boss thread đã register.
4. Boss thread đang `epoll_wait` nhận event `EPOLLIN` cho listen fd → gọi `accept()` → nhận conn fd mới.
5. Boss thread register conn fd với epoll của một worker event loop (round-robin).
6. Client gửi HTTP request bytes. NIC interrupt → kernel TCP stack → data vào socket receive buffer.
7. Worker event loop `epoll_wait` nhận `EPOLLIN` cho conn fd → đọc bytes bằng `read()`.
8. Bytes đi qua Netty pipeline: `HttpRequestDecoder` parse bytes thành `HttpRequest` object.
9. `HttpObjectAggregator` gom chunk thành full request.
10. Business handler process request, tạo response.
11. Response ngược qua pipeline: `HttpResponseEncoder` → bytes.
12. `write()` syscall — bytes vào send buffer của socket. Kernel TCP stack chia thành segment, add TCP header, IP header, Ethernet header, đẩy xuống NIC qua DMA.
13. NIC gửi packet ra dây. Client nhận.

Toàn bộ: vài syscall (`accept`, `read`, `write`, `epoll_wait`), vài copy (receive buffer → user buffer cho parsing, user buffer → send buffer cho response), một event loop thread — tất cả làm được trong vài chục microsecond nếu handler nhanh.

## 6. Kết nối với các phần khác

Khi đọc **Java Concurrency** (chương 9) và **Go Runtime** (chương 15), bạn sẽ thấy virtual thread và goroutine scheduling đều dựa trên chính xác cơ chế mô tả ở đây — runtime intercept I/O, convert sang non-blocking, park/unpark thread ngôn ngữ.

Khi đọc **Kafka Internals** (chương 22), sendfile và zero-copy là một trong các trụ của throughput. Kafka broker không serialize/deserialize message khi forward; nó `sendfile` trực tiếp từ log file sang consumer socket.

Khi đọc **Redis** (chương 29), Redis là single-threaded event loop dùng epoll (hoặc kqueue trên Mac). Mọi command — GET, SET, HSET — đều hoàn thành trong event loop thread. Đây là lý do `KEYS *` nguy hiểm: O(N) trên tất cả key trong một event loop tick → block mọi client khác.

Khi đọc **Nginx** (chương 34), Nginx là mô hình event loop thuần — mỗi worker process một event loop, phục vụ hàng nghìn connection đồng thời. Không có thread pool. Đây là lý do Nginx memory usage thấp và throughput cao ở connection count lớn.

Khi đọc **PostgreSQL** (chương 26), bạn sẽ thấy Postgres là counter-example: thread-per-connection (thực ra process-per-connection). Đơn giản, isolation mạnh, nhưng scale connection count kém — do đó cần PgBouncer. Quyết định thiết kế cũ nhưng vẫn phù hợp cho workload mà connection count không phải vấn đề chính.

---

I/O là layer mà ngôn ngữ và framework thường cố giấu khỏi bạn. Nhưng khi bạn debug "tại sao server của tôi chỉ handle được 2K RPS trong khi Nginx đồng server handle được 100K", câu trả lời gần như chắc chắn nằm ở đây: bạn đang block thread, bạn đang copy dữ liệu nhiều hơn cần, bạn đang syscall quá nhiều. Hiểu I/O không phải để tự viết event loop — gần như không bao giờ nên — mà để hiểu framework bạn đang dùng đang làm gì đúng và đang ăn ở đâu sai.

Cuộc chiến với syscall overhead chưa kết thúc. io_uring là chapter hiện tại. Chapter tiếp theo có thể là **user-space network stack** (DPDK, Snabb) bypass kernel hoàn toàn. Hoặc **eBPF** inject code vào kernel để xử lý packet trước khi chạm application. Mỗi thế hệ giải quyết bottleneck của thế hệ trước, và tạo bottleneck mới.
