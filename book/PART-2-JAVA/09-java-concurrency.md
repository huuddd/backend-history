# 09 — Java Concurrency

## 1. Bối cảnh lịch sử: Doug Lea và java.util.concurrent

Năm 1998, Doug Lea — giáo sư đại học SUNY Oswego — release thư viện `util.concurrent`, tập hợp các data structure và primitive concurrent cho Java. Đây là reaction với thực tế: Java 1.0-1.4 có `Thread`, `synchronized`, `wait/notify` — primitive ở cấp độ OS. Viết code concurrent với chúng giống như viết hệ thống phân tán bằng raw socket: có thể làm được, nhưng 99% code là error-prone boilerplate.

Doug Lea's library cung cấp abstraction cao hơn: `Executor`, `BlockingQueue`, `Lock`, `Condition`, `Semaphore`, `CountDownLatch`, `ConcurrentHashMap`. Đến Java 5 (2004), Sun tích hợp toàn bộ vào JDK dưới package `java.util.concurrent` — JSR-166. Lea trở thành một trong những người quan trọng nhất của Java concurrent; đến nay (2024), ông vẫn là lead của concurrent library team.

Câu chuyện này minh họa pattern phổ biến trong lịch sử Java: **academia và open source dẫn đường, Sun/Oracle adopt sau**. Generics đến từ nghiên cứu (GJ — Generic Java), lambdas chậm hơn Scala vài năm, records sau Kotlin data class, virtual threads sau Go goroutine 15 năm. Java conservative về ngôn ngữ, progressive trong tích hợp battle-tested ideas.

## 2. Vấn đề cốt lõi: concurrent khó không phải vì thread khó

"Concurrency is hard" — câu được lặp đến nhàm. Nhưng chính xác là khó ở đâu?

**Race condition**: hai thread đọc-modify-ghi cùng state, kết quả phụ thuộc vào thứ tự interleave không kiểm soát được. Dễ gây bug intermittent — pass 1000 test chạy, fail lần 1001 khi CPU load cao.

**Deadlock**: thread A giữ lock 1, chờ lock 2. Thread B giữ lock 2, chờ lock 1. Đứng yên mãi. Detect được qua thread dump (`jstack`), nhưng ngăn chặn cần discipline — lock order convention.

**Livelock**: thread chạy liên tục nhưng không progress. Ví dụ: hai thread cùng retry trên CAS, mỗi lần một cái thành công vào đúng lúc cái kia thử, gây cả hai cùng fail → retry → lặp. Khó detect hơn deadlock.

**Starvation**: một thread không bao giờ được lock vì thread khác luôn cạnh tranh thắng. ReentrantLock "unfair" mode ưu tiên throughput, có thể starve; "fair" mode FIFO nhưng throughput thấp hơn.

**Memory visibility** (xem chương 8): thread A update, thread B không thấy — không synchronized đúng. Là bug không throw exception, chỉ returns giá trị cũ.

Concurrency khó vì **testing không đảm bảo đúng**. Single-thread code có bug → test reproducible → fix. Concurrent bug có thể không xuất hiện 1000 lần chạy nhưng xảy ra 1 lần production. Cơ chế để đạt confidence — formal verification, stress test, design review — đều tốn kém.

## 3. Cơ chế hoạt động

### 3.1. Thread lifecycle

```
NEW → RUNNABLE ⇄ (BLOCKED | WAITING | TIMED_WAITING) → TERMINATED
```

**NEW**: `new Thread()` đã tạo, chưa `start()`.

**RUNNABLE**: đã `start()`, eligible to run. Note: "runnable" nghĩa là "có thể chạy", không chắc đang chạy — OS scheduler quyết định.

**BLOCKED**: đang chờ monitor lock. Chỉ khi `synchronized` — thread khác đang giữ lock.

**WAITING**: chờ vô thời hạn. `Object.wait()`, `Thread.join()`, `LockSupport.park()`. Tỉnh dậy khi `notify()`, thread kia complete, hay `unpark()`.

**TIMED_WAITING**: giống WAITING nhưng có timeout. `Thread.sleep(ms)`, `wait(ms)`, `join(ms)`, `parkNanos()`.

**TERMINATED**: run method đã return hoặc throw. Thread chết, không restart được.

Khi debug hang, thread dump hiện state. Pattern thông thường:
- Nhiều thread BLOCKED trên cùng lock → contention hot spot.
- Thread WAITING trên `poll()` của queue → idle worker, bình thường.
- Thread RUNNABLE nhưng stuck trong native → JNI call, GC, hoặc CPU bound infinite loop.

### 3.2. ThreadPoolExecutor — không dùng `new Thread()` trong production

Tạo thread đắt (~0.5-1ms per thread) và lifecycle khó quản lý. Giải pháp: pool thread, submit task.

```java
ThreadPoolExecutor pool = new ThreadPoolExecutor(
    corePoolSize,         // thread duy trì luôn
    maximumPoolSize,      // tối đa khi queue đầy
    keepAliveTime, unit,  // idle timeout (chỉ cho thread > core)
    workQueue,            // queue chờ task
    threadFactory,        // custom thread name, daemon, priority
    rejectedExecutionHandler  // action khi cả pool và queue full
);
```

Execution policy:
1. Thread số < core → tạo thread mới chạy task.
2. Core đầy → add task vào queue.
3. Queue đầy, thread < max → tạo thread mới.
4. Queue đầy, thread = max → gọi rejected handler.

**Lỗi phổ biến**: `Executors.newFixedThreadPool()` dùng `LinkedBlockingQueue` unbounded. Task accumulate vô hạn → OOM. **Production pattern**: bounded queue + explicit `AbortPolicy` (throw) hoặc `CallerRunsPolicy` (backpressure tự nhiên — caller thread tự chạy task khi pool full).

### 3.3. ExecutorService vs ThreadPoolExecutor

`ExecutorService` là interface. `ThreadPoolExecutor` là implementation chính. Bạn nên reference qua interface, nhưng construct qua concrete class để config chi tiết.

`ScheduledThreadPoolExecutor`: schedule task theo thời gian hoặc delay. Lưu ý: một `scheduleAtFixedRate` task throw exception sẽ **ngừng schedule mãi mãi** — silent failure. Always wrap scheduled task trong try/catch.

`ForkJoinPool`: work-stealing. Mỗi thread có deque riêng; khi hết việc, steal từ thread khác. Tối ưu cho recursive divide-and-conquer. `CompletableFuture` default executor là `ForkJoinPool.commonPool()` — nên biết để tune.

### 3.4. CompletableFuture — async composition

Callback hell cổ điển:
```java
fetchUser(id, user -> {
    fetchOrders(user, orders -> {
        computeTotal(orders, total -> {
            respond(total);
        });
    });
});
```

Với CompletableFuture:
```java
fetchUser(id)
    .thenCompose(this::fetchOrders)
    .thenApply(this::computeTotal)
    .thenAccept(this::respond)
    .exceptionally(err -> { log(err); return null; });
```

Chain method:
- `thenApply(fn)`: transform result sync. Map.
- `thenCompose(fn)`: fn trả future, flatten. FlatMap.
- `thenCombine(other, fn)`: combine 2 future.
- `thenAccept(fn)`: consume kết quả, không return.
- `exceptionally(fn)`: catch exception, return alternative.
- `handle(fn)`: như exceptionally nhưng với cả success và failure.

`allOf(f1, f2, f3)`: wait cả ba complete. `anyOf`: first complete wins.

Pitfall: mỗi stage run trên ai? `thenApply` mặc định chạy trên **thread hoàn thành stage trước** — có thể là thread bạn không expect (ForkJoin common pool, hay caller thread). Để kiểm soát, dùng `thenApplyAsync(fn, executor)`.

### 3.5. Virtual Thread — cái thay đổi mọi thứ

Java 21 release virtual thread (Project Loom) sau 5+ năm incubation.

```java
// Old: platform thread, OS thread 1:1
Thread t = Thread.ofPlatform().start(runnable);

// New: virtual thread, M:N
Thread vt = Thread.ofVirtual().start(runnable);

// Or via executor:
try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 1_000_000; i++) {
        exec.submit(() -> { handleRequest(); });
    }
}
```

Cơ chế:
- **Continuation**: JVM concept — snapshot stack frame của execution. Loom thêm Continuation API (hidden, implementation detail).
- **Carrier thread**: OS thread (ForkJoinPool worker) trên đó virtual thread mount.
- **Mount**: virtual thread start chạy, stack frame load vào carrier thread's stack.
- **Unmount**: khi virtual thread block (park, sleep, I/O), JVM cất stack frame vào heap, unmount khỏi carrier. Carrier free để mount virtual thread khác.
- **Remount**: khi event làm virtual thread eligible (I/O ready, unparked), JVM mount lại vào available carrier, continue execution.

Cost per virtual thread: ~1KB ban đầu, grow theo stack depth. Một JVM có thể có hàng triệu virtual thread.

**Pinning** — điểm đau duy nhất còn lại: khi virtual thread vào `synchronized` block hoặc JNI call, nó **không thể unmount** — giữ carrier thread. Nhiều virtual thread pin → carrier count (mặc định = CPU count) hết → throughput sụp. Fix: thay `synchronized` bằng `ReentrantLock` (Loom-aware, có thể park). Java 23+ đang work to fix synchronized.

Implication thực tế:
- Spring MVC blocking style (Servlet, `@GetMapping`) với JDBC blocking — từng là antipattern, nay hiệu quả với virtual thread. Spring Boot 3.2+ có flag `spring.threads.virtual.enabled=true`.
- Reactive (WebFlux, R2DBC) ít lợi thế hơn. WebFlux vẫn tốt cho streaming, backpressure, nhưng không còn là lựa chọn duy nhất cho scalable server.
- JDBC driver cần check compatibility — hầu hết đã OK, nhưng pool như HikariCP cần tune (virtual thread không block pool).

### 3.6. Structured Concurrency (preview Java 21)

Thinking: callable cha nên "own" các task con. Nếu cha cancel, con cancel. Nếu con throw, anh em cancel. Không có "orphan task" chạy sau khi cha chết.

```java
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    Subtask<User> user = scope.fork(() -> fetchUser(id));
    Subtask<Order> order = scope.fork(() -> fetchOrder(id));
    scope.join();             // wait all
    scope.throwIfFailed();    // if any failed, throw

    return new Response(user.get(), order.get());
}
```

Nếu fetchUser throw, fetchOrder tự động interrupt. Resource cleanup chuẩn.

Đây là học từ Kotlin coroutine scope, Trio (Python async). Concurrent composition có cấu trúc giống structured programming có cấu trúc (no goto). Stable Java 25 dự kiến.

## 4. Trade-off và quyết định thiết kế

### 4.1. Thread pool size — công thức huyền thoại

Rule Brian Goetz (Java Concurrency in Practice):

**CPU-bound**: `poolSize = numCores + 1`. Extra một để cover occasional page fault/GC pause.

**I/O-bound**: `poolSize = numCores × (1 + wait_time / compute_time)`. Nếu mỗi task wait 90ms, compute 10ms, ratio 9 → pool = 10× cores.

Nhưng công thức này giả định workload đồng nhất. Thực tế mixed: một số request 1ms, một số 1s. Fix size mà không care distribution → hoặc thread quá ít (1s request block pool), hoặc quá nhiều (context switch overhead).

Virtual thread giải quyết bằng cách xóa câu hỏi — bạn không size pool, bạn tạo virtual thread per task. Carrier size = cores (default ForkJoinPool), virtual thread count = request count. Đây là lý do Loom là cách mạng.

### 4.2. Lock vs Atomic vs Lock-free structure

Lock (`synchronized`, `ReentrantLock`): dùng khi critical section nhiều, complex. Dễ viết đúng.

Atomic (`AtomicInteger`, `AtomicReference`): counter, flag, single-variable coordination. CAS. Fast khi contention thấp-medium.

Lock-free data structure (`ConcurrentHashMap`, `ConcurrentLinkedQueue`): đã battle-tested. Dùng thay vì tự viết.

Tự viết lock-free: **chỉ nếu bạn là Doug Lea**. Ngay cả expert cũng phải peer review kỹ. Bug lock-free thường không reproduce dưới 100K iteration — giả sử bạn đã đúng khi test pass là sai.

### 4.3. Immutability — concurrency đơn giản hóa

Object immutable thread-safe by definition. Không update, không race. Java `String`, `Integer`, `LocalDate`, record đều immutable.

Pattern: model domain với record, dùng `List.copyOf()`, `Map.copyOf()` cho collection. Update bằng tạo mới instead of mutate.

Cost: allocate mới thường xuyên → GC pressure. Nhưng young-gen GC rẻ, và escape analysis thường stack-allocate. Trade-off thường worth.

Clojure, Scala, Kotlin đều push immutability mặc định. Java catch-up chậm nhưng đang catch-up (record, sealed, pattern matching).

## 5. Entry point: một concurrent pipeline thực tế

Yêu cầu: đọc 1M ID từ file, mỗi ID fetch dữ liệu từ REST API (100ms/call), process, ghi kết quả vào database. Phải hoàn thành trong 10 phút.

Naive (sequential):
```java
for (Long id : ids) {
    var data = http.get(id);
    var result = process(data);
    db.save(result);
}
```
1M × 100ms = 100,000 giây = 27 giờ. Fail.

Thread pool 100 thread:
```java
var executor = Executors.newFixedThreadPool(100);
for (Long id : ids) {
    executor.submit(() -> {
        var data = http.get(id);
        var result = process(data);
        db.save(result);
    });
}
executor.shutdown();
executor.awaitTermination(1, TimeUnit.HOURS);
```
Throughput ≈ 100/0.1s = 1000 req/s → 1M/1000 = 1000s = 17 phút. Gần. Nhưng thread count 100 OS thread — tốn RAM ~800MB stack, context switch đáng kể.

Virtual thread:
```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (Long id : ids) {
        executor.submit(() -> {
            var data = http.get(id);       // virtual thread block, OS thread free
            var result = process(data);
            db.save(result);
        });
    }
}
```
Concurrent = 1M virtual thread. OS thread = CPU count (~8). Throughput giới hạn bởi HTTP server (rate limit, connection) và DB write. Trong 5-10 phút khả thi.

Thêm CompletableFuture cho composition với fallback:
```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    var futures = ids.stream()
        .map(id -> CompletableFuture.supplyAsync(
            () -> http.get(id), executor)
            .thenApplyAsync(this::process, executor)
            .thenAcceptAsync(db::save, executor)
            .exceptionally(err -> { log(err); return null; }))
        .toList();
    CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();
}
```

Rate limit ngoài (Semaphore):
```java
var limiter = new Semaphore(500);  // max 500 concurrent HTTP
executor.submit(() -> {
    limiter.acquire();
    try {
        var data = http.get(id);
        ...
    } finally {
        limiter.release();
    }
});
```

Đây là ví dụ concurrent pipeline modern Java: virtual thread cho scale, CompletableFuture cho composition, Semaphore cho rate limiting. Ba primitive, giải quyết vấn đề thực.

## 6. Kết nối với các phần khác

Khi đọc **Spring WebFlux** (chương 12), reactive stream là alternative tới virtual thread — còn giá trị cho streaming (backpressure, transformations), nhưng với CRUD request blocking, virtual thread thắng về simplicity.

Khi đọc **Go Concurrency** (chương 17), goroutine là inspiration trực tiếp của virtual thread. Channel của Go vs queue + lock của Java — hai philosophy: "share by communicating" vs "synchronize shared state". Modern Java dùng cả hai qua `BlockingQueue`.

Khi đọc **Kafka Consumer** (chương 23), bạn sẽ thấy consumer group rebalance là distributed concurrent — thread coordination tại cluster level. Primitive tương tự: lock (ZooKeeper), atomic (offset commit), CompletableFuture (async poll).

Khi đọc **Redis** (chương 29), single-threaded model tránh tất cả vấn đề concurrency — vì không có concurrency. Trade-off: một CPU core bottleneck (Redis cluster hoặc threaded I/O Redis 6+ mới scale).

---

Java concurrency tiến hóa từ "Thread + synchronized" thô của Java 1.0, qua `java.util.concurrent` elegant của Doug Lea, đến virtual thread của Loom. Mỗi bước là bài học từ thực tế. Mỗi bước đã làm code concurrent dễ viết đúng hơn — nhưng không dễ hoàn toàn.

Rule để sống sót: **dùng abstraction cao nhất có thể**. Thích `Executor` hơn `Thread`. Thích `ConcurrentHashMap` hơn `synchronized(map)`. Thích `CompletableFuture` hơn callback thủ công. Thích virtual thread hơn tự pool. Mỗi abstraction che giấu một loại bug. Chỉ xuống layer thấp khi abstraction không đủ — mà sự đủ của abstraction hiện đại là rất rộng.
