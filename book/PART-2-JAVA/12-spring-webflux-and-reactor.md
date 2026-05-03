# 12 — Spring WebFlux và Reactor

## 1. Bối cảnh lịch sử: reactive là đáp án cho câu hỏi nào

Năm 2013, một nhóm engineer từ Netflix, Pivotal, Lightbend, Typesafe công bố **Reactive Manifesto** — tuyên ngôn về kiến trúc phần mềm responsive, resilient, elastic, message-driven. Phía sau tuyên ngôn là một vấn đề cụ thể: **thread-per-request không scale đến mức Netflix cần** (streaming video cho hàng triệu client đồng thời).

Cùng thời gian, Microsoft release **Rx.NET** (Reactive Extensions) năm 2009, port sang Java thành **RxJava** bởi Netflix (2013). Khái niệm: data không phải "pull khi cần", mà là **stream push qua các operator** — map, filter, merge, combine — giống LINQ cho async. Program bất đồng bộ viết như collection pipeline.

Năm 2015, **Reactive Streams** initiative định nghĩa 4 interface chuẩn (`Publisher`, `Subscriber`, `Subscription`, `Processor`) với specification backpressure. Java 9 adopt vào `java.util.concurrent.Flow`. RxJava 2, Reactor (Pivotal), Akka Streams — tất cả implement spec.

Năm 2017, Spring 5 release **WebFlux** — reactive alternative cho Spring MVC, dựa trên Reactor. Lần đầu Spring có hai web stack: blocking (MVC) và non-blocking (WebFlux).

Giờ 2024, reactive đã qua đỉnh hype. Loom (virtual thread) giải quyết scale problem bằng cách khác — không cần thay đổi programming model. Nhưng reactive vẫn có chỗ cho stream processing thật sự, backpressure-sensitive, composition complex. Biết khi nào dùng WebFlux là dấu hiệu của engineer trưởng thành.

## 2. Vấn đề cốt lõi: không phải "nhanh hơn", mà "ít tài nguyên hơn"

Common misconception: reactive **nhanh hơn**. Sai. Latency của một request trong WebFlux tương đương Spring MVC. Throughput per core cũng gần tương đương cho CPU-bound.

Reactive thắng ở: **concurrent connection với I/O wait**.

Thread-per-request: 10,000 concurrent request = 10,000 thread (nếu naive) hay đủ thread trong pool. Mỗi thread ~512KB stack, plus context switch overhead. RAM vài GB chỉ cho thread.

Event loop: vài thread (= CPU core) xử lý 10,000 connection. Mỗi thread chạy event loop: khi connection có data, callback. Khi callback gặp I/O (DB call), đăng ký callback khác khi I/O done, continue với connection khác. RAM: chỉ data của connection, không stack.

Vấn đề thứ hai: **backpressure**. Nếu producer nhanh hơn consumer, queue grow vô hạn → OOM. Reactive Streams spec đảm bảo consumer có thể báo producer "tao chỉ xử lý được N item/sec" qua `request(n)`. Producer tôn trọng. Throughput = min(producer rate, consumer rate), buffer bounded.

Blocking API không có backpressure built-in. Nếu bạn đọc từ Kafka và ghi Postgres, Kafka không biết Postgres chậm — buffer trong client grow, hoặc bạn tự implement. Với reactive stream, backpressure end-to-end.

## 3. Cơ chế: Reactor và event loop

### 3.1. Reactor's Mono và Flux

Hai primitive:
- **Mono<T>**: publisher emit 0 hoặc 1 item, then complete hoặc error.
- **Flux<T>**: publisher emit 0 đến N item, then complete hoặc error.

Ví dụ:
```java
Mono<User> userMono = userRepository.findById(id);       // async DB call
Flux<Order> orders = orderRepository.findAllByUser(id);   // stream of orders
```

Chain operator:
```java
Mono<Response> resp = userRepository.findById(id)
    .flatMap(user -> orderRepository.findAllByUser(user.getId())
        .collectList()
        .map(orders -> new Response(user, orders)))
    .timeout(Duration.ofSeconds(3))
    .onErrorResume(TimeoutException.class, e -> Mono.just(Response.empty()))
    .doOnSuccess(r -> log.info("Completed"));
```

Đọc chain này giống functional composition. Nothing chạy đến khi **subscribe**:
```java
resp.subscribe(r -> sendResponse(r));
```

Hoặc trong Spring WebFlux, controller return `Mono<Response>` — framework subscribe.

**Lazy evaluation**: nếu không subscribe, không thực hiện. Mới dùng Reactor dễ bẫy — "sao method không chạy", vì thiếu subscribe.

### 3.2. Operator categorization

**Create**: `Mono.just(value)`, `Mono.fromCallable(supplier)`, `Flux.fromIterable(list)`, `Flux.interval(duration)`.

**Transform**: `map(fn)` sync transform, `flatMap(fn)` async transform returning Mono/Flux, `filter(pred)`.

**Combine**: `Mono.zip(m1, m2)` parallel wait two, combine result. `Flux.merge(f1, f2)` interleave. `Flux.concat(f1, f2)` sequential.

**Error handling**: `onErrorReturn(fallback)`, `onErrorResume(ex -> Mono.just(fallback))`, `retry(3)`, `retryWhen(Retry.backoff(...))`.

**Control**: `timeout`, `delayElements`, `throttleFirst`, `sample`.

**Terminal**: `subscribe`, `block` (sync wait — antipattern in reactive code), `toFuture`.

### 3.3. Event loop — Netty bên dưới

Spring WebFlux mặc định dùng **Netty**. Netty có:
- **Boss group**: 1 thread accept incoming connection.
- **Worker group**: N thread (= CPU core hoặc 2×) xử lý connection events.

Mỗi worker = 1 Selector + event loop. Selector wrap epoll/kqueue.

Flow:
1. Connection arrive → boss accept → register with worker (round-robin).
2. Worker's event loop `epoll_wait` → nhận event (read ready, write ready, error).
3. Worker invoke Netty channel pipeline. Pipeline cho WebFlux: HTTP decode → reactive request handler.
4. Handler convert to Spring `ServerWebExchange`, invoke controller.
5. Controller return `Mono/Flux`, framework subscribe.
6. When Mono/Flux emit, data write back through pipeline → socket.

**Critical rule**: **never block inside event loop thread**. If bạn gọi JDBC (blocking) trong reactive handler, thread bị block → throughput collapse. Reactor detect (debug mode) và log warning `BlockHound`.

Fix for blocking work:
```java
Mono.fromCallable(() -> blockingCall())
    .subscribeOn(Schedulers.boundedElastic())   // chạy trên bounded elastic pool cho blocking
    .subscribe(...);
```

`Schedulers.boundedElastic()` là pool dành cho blocking work — grow đến max, thread daemon. Không giải quyết scale vấn đề nhưng tránh block event loop.

### 3.4. Backpressure

Publisher → Subscriber contract:
1. Subscriber call `subscription.request(n)`.
2. Publisher emit up to n item.
3. Subscriber call `request(n)` again cho more.

Nếu publisher faster hơn subscriber request, publisher buffer. Mặc định buffer unlimited (dangerous). Operator `onBackpressureBuffer(limit)`, `onBackpressureDrop()`, `onBackpressureLatest()` cho behavior.

Ví dụ Kafka → Processing → DB:
```java
kafkaFlux
    .flatMap(msg -> processAsync(msg), 10)          // max 10 concurrent process
    .onBackpressureBuffer(1000,
        dropped -> log.warn("Dropped"))             // buffer 1000, sau đó drop
    .flatMap(result -> saveDb(result), 5)           // max 5 concurrent save
    .subscribe();
```

Backpressure end-to-end: Kafka client request (poll) based on downstream rate. Processing rate limit by DB rate. Nothing piles up.

Trong blocking model, backpressure khó. Mỗi layer có buffer riêng; nếu layer downstream chậm, layer upstream tiếp tục push. Backpressure end-to-end cần explicit coordination (Semaphore, BlockingQueue size limit).

### 3.5. Scheduler

Reactor thread model explicit qua `Scheduler`:
- `Schedulers.parallel()`: fixed thread pool = CPU count. CPU-bound work.
- `Schedulers.boundedElastic()`: elastic up to ~10×cores, for blocking I/O.
- `Schedulers.single()`: single thread. Ordered work.
- `Schedulers.immediate()`: current thread. Synchronous.

Apply với:
- `subscribeOn(scheduler)`: upstream chạy on scheduler.
- `publishOn(scheduler)`: downstream from point chạy on scheduler.

```java
source
    .subscribeOn(Schedulers.boundedElastic())  // source blocking -> run on elastic
    .map(heavyCompute)
    .publishOn(Schedulers.parallel())          // CPU compute -> parallel pool
    .subscribe();
```

Rule: don't switch scheduler unnecessarily — context switch expensive. Default scheduler của operator thường là fine.

## 4. Trade-off và quyết định thiết kế

### 4.1. Debuggability

Blocking stack trace: linear, readable, shows method chain.

Reactive stack trace: đầy Reactor internal class (`FluxMap`, `MonoFlatMap`, `InnerSubscriber`). Difficult đọc. "Tại sao lỗi" có thể cần debug mode + `checkpoint()` operator strategically placed.

Reactor provide `Hooks.onOperatorDebug()` (expensive, dev only) để capture stack trace tại subscription time — show chain path đến lỗi. Helpful nhưng không miễn phí.

### 4.2. Learning curve

Team mới học reactive tốn vài tháng. Concept: cold vs hot publisher, subscribe vs block, scheduler, operator selection, backpressure. Mỗi concept là pitfall.

Blocking model quen thuộc — mọi developer biết `for`, `try/catch`, method call. Training cost gần 0.

ROI của reactive chỉ dương khi: (1) real concurrency problem, (2) team buy-in, (3) dependency ecosystem reactive (R2DBC database, reactive Kafka client, etc.).

### 4.3. Ecosystem integration

Blocking ecosystem mature: JDBC (~25 năm), JMS, JAX-RS, Servlet. Reactive ecosystem trẻ: R2DBC (reactive JDBC, ~6 năm), Reactor Kafka, WebClient.

Gaps:
- **Transaction across reactive DB**: tricky. Spring `@Transactional` với R2DBC works, nhưng distributed transaction (2PC) chưa support tốt.
- **Mature ORM**: JPA/Hibernate là blocking. Reactive alternative (Spring Data R2DBC) không có lazy loading, không có caching như Hibernate.
- **Tooling**: debugger support (IntelliJ async stack trace helps, nhưng not perfect).

### 4.4. Loom changes everything

Java 21 virtual thread: scale like reactive with blocking code. 1 virtual thread per request, hàng triệu OK.

Spring Boot 3.2+:
```properties
spring.threads.virtual.enabled=true
```
Servlet container dùng virtual thread cho request handling. JDBC blocking OK.

Kết quả: WebFlux mất phần lớn market share. Migrations "từ MVC sang WebFlux vì scale" — gần như không còn cần thiết.

WebFlux còn giá trị: streaming (SSE, WebSocket server push), composition pipeline phức tạp (real-time data flow với backpressure), tích hợp sâu với reactive infra (Kafka pipeline with transformations).

## 5. Entry point: reactive endpoint end-to-end

Endpoint:
```java
@RestController
class OrderController {
    @GetMapping("/users/{id}/orders")
    public Mono<UserOrdersResponse> get(@PathVariable String id) {
        return userRepository.findById(id)
            .switchIfEmpty(Mono.error(new NotFoundException()))
            .flatMap(user ->
                orderRepository.findAllByUserId(user.getId())
                    .collectList()
                    .map(orders -> new UserOrdersResponse(user, orders)));
    }
}
```

Request lifecycle:
1. Client GET `/users/42/orders`. TCP connect to Netty port.
2. Netty worker event loop receive request. Parse HTTP in channel pipeline.
3. WebFlux `DispatcherHandler` (reactive version of DispatcherServlet) route → OrderController.get.
4. Controller return `Mono<UserOrdersResponse>` — **không chạy gì**. Just the recipe.
5. Framework `subscribe()` on Mono.
6. Subscription propagate upstream. `userRepository.findById("42")` request data.
7. R2DBC issue async query to Postgres. Subscribe pending.
8. Postgres respond async. R2DBC receive data, emit to subscriber (framework internal).
9. `flatMap` trigger next: `orderRepository.findAllByUserId(...)` — another async query.
10. Results `collectList`, combine with user into `UserOrdersResponse`.
11. Response emit to framework subscriber.
12. Framework serialize response (Jackson via Reactive codec), write to Netty channel.
13. Netty flush to socket.

Mọi bước async — event loop không block. Nếu concurrent 10K request, single event loop thread handle all I/O events, không thread per request.

## 6. Kết nối với các phần khác

Khi đọc **I/O và syscalls** (chương 4), Netty event loop là thực hiện concrete của epoll pattern — đúng cái chương 4 mô tả, tại Java level.

Khi đọc **Java Concurrency** (chương 9), virtual thread là alternative: cùng scale nhưng blocking style. Chọn dựa trên team familiarity và composition complexity.

Khi đọc **Kafka Streams** (chương 24), stream processing là reactive philosophy ở scale cluster. Operator của Kafka Streams (map, filter, aggregate, join) giống Reactor operator — cùng ý tưởng, khác implementation.

Khi đọc **Postgres** (chương 26), R2DBC cung cấp async access. Nhưng Postgres wire protocol fundamentally request-response — no native async at protocol level (khác nên Kafka dùng async protocol). R2DBC emulate async bằng non-blocking I/O dưới.

Khi đọc **gRPC** (implied trong Kubernetes/microservice), reactive stub nhận Mono/Flux native — tích hợp tự nhiên với WebFlux.

---

Reactive programming đã từng là "tương lai của Java". Một thập kỷ sau, verdict: **tốt cho specific use case, không phải default**. Over-adopt reactive dẫn đến codebase khó maintain, bug subtle, team burn-out.

Rule hiện đại:
- **Default: Spring MVC + virtual thread**. Đơn giản, scalable, quen thuộc.
- **WebFlux khi**: streaming thực sự, backpressure critical, composition với nhiều source (reactive Kafka + WebSocket + HTTP calls orchestrated).
- **Không dùng WebFlux vì**: "reactive is cool", "tôi nghe nói nhanh hơn", "nhiều user dùng".

Reactive là tool, không phải paradigm để chọn cho mọi project. Chương này không dạy bạn viết reactive — dạy bạn **đánh giá khi nào cần**. Đó là skill quan trọng hơn.
