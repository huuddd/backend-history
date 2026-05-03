# 17 — Goroutines và Channels

## 1. Bối cảnh lịch sử: CSP từ 1978 đến cloud-native

Năm 1978, **Tony Hoare** (đã winner Turing Award cho invention của Quicksort) công bố paper "**Communicating Sequential Processes**" (CSP). Formal model: tính toán là tập hợp các process độc lập, giao tiếp qua **channel** synchronous. Không shared state. Communication là synchronization.

Paper trừu tượng và mathematical. Nhưng ý tưởng — process + channel — quá elegant để không influence. Occam language (1983) implement CSP cho Transputer. Erlang (1986) take alternative (actor model) nhưng share CSP mindset. Squeak, Limbo (Plan 9) — Rob Pike đã làm việc với CSP-flavored language nhiều năm.

Khi Pike, Thompson, Griesemer design Go 2007, CSP là natural choice cho concurrent model. Goroutine = process. Channel = channel. Select = CSP's `!` and `?` guarded commands. Go là **CSP cho production engineer** — không purest, nhưng practical.

Result: sau 40 năm paper của Hoare, CSP finally mainstream. Mọi infrastructure tool modern — Docker, Kubernetes, etcd, Prometheus — built on CSP primitives. Hoare's insight prove timeless.

## 2. Vấn đề cốt lõi: concurrency cho engineer không phải PhD

Java Thread + Lock + Condition: power, nhưng error-prone. Race, deadlock, livelock — engineer thường gặp.

Callback-based (Node.js): scale OK, nhưng callback hell. Promise/async-await cải thiện, nhưng vẫn "color function" problem (async infect entire call chain).

Goroutine + channel: đủ simple để engineer junior write correct concurrent code. Syntax minimal. Semantics formal (từ CSP). Implementation efficient (từ runtime).

Mục tiêu: **concurrent code dễ viết đúng bằng không concurrent code**. Go approach gần điều đó hơn bất kỳ mainstream language nào trước đây.

## 3. Cơ chế và pattern

### 3.1. Goroutine basics

```go
go f(x, y)   // spawn goroutine chạy f(x, y)
```

Caller không block. Goroutine chạy concurrent. No return value (must use channel or closure).

```go
var result int
done := make(chan bool)

go func() {
    result = compute()
    done <- true
}()

<-done
fmt.Println(result)
```

Nếu launch 1000 goroutine trong loop:
```go
for i := 0; i < 1000; i++ {
    go worker(i)
}
```
Scheduler handle. GMP distribute work. Mỗi goroutine start stack 2KB → 2MB total. Context switch goroutine ~100-300 nanoseconds vs OS thread ~1-10 microseconds.

### 3.2. Channel creation và ops

```go
// Unbuffered
ch := make(chan int)

// Buffered size 10
ch := make(chan int, 10)

// Send
ch <- 42

// Receive
x := <-ch

// Receive với ok flag (detect close)
x, ok := <-ch
if !ok {
    // channel closed và empty
}

// Close
close(ch)

// Iterate đến close
for v := range ch {
    process(v)
}
```

Unbuffered: send blocks until receiver ready. Synchronous rendezvous.
Buffered: send non-block until buffer full. Async up to buffer size.

**Directional type**:
```go
func producer(ch chan<- int) {  // chỉ send
    ch <- 1
}

func consumer(ch <-chan int) {  // chỉ receive
    x := <-ch
}
```

Giúp compiler enforce contract. Caller convert bidirectional → directional auto.

### 3.3. Select — đa-channel

```go
select {
case msg := <-ch1:
    handle(msg)
case ch2 <- value:
    sent()
case <-time.After(time.Second):
    timeout()
default:
    noReady()
}
```

Select wait on multiple channel op. Execute first ready (random if multiple ready). Default runs if none ready (non-blocking).

Pattern: timeout, fan-in, graceful shutdown.

```go
// Fan-in merge 2 channel
func merge(a, b <-chan int, out chan<- int) {
    for {
        select {
        case v := <-a: out <- v
        case v := <-b: out <- v
        case <-done: return
        }
    }
}
```

### 3.4. Common pattern

**Worker pool**:
```go
jobs := make(chan Job, 100)
results := make(chan Result, 100)

// N workers
for i := 0; i < 10; i++ {
    go func() {
        for job := range jobs {
            results <- process(job)
        }
    }()
}

// Feed jobs
for _, j := range allJobs {
    jobs <- j
}
close(jobs)  // signal workers no more jobs

// Collect results (need N)
for i := 0; i < N; i++ {
    r := <-results
    save(r)
}
```

Classic parallel processing. Channel as synchronized queue.

**Pipeline**:
```go
// Stage 1: gen → multiply → square → out
func gen(ctx context.Context, nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for _, n := range nums {
            select {
            case out <- n:
            case <-ctx.Done(): return
            }
        }
    }()
    return out
}

func multiply(ctx context.Context, in <-chan int, factor int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in {
            select {
            case out <- n * factor:
            case <-ctx.Done(): return
            }
        }
    }()
    return out
}

// Use
ctx, cancel := context.WithCancel(context.Background())
defer cancel()
pipe := multiply(ctx, gen(ctx, 1, 2, 3), 10)
for v := range pipe {
    fmt.Println(v)
}
```

Mỗi stage goroutine. Channel connect stage. Ctx propagate cancel.

**Fan-out/fan-in**:
```go
func fanOut(in <-chan Job, n int) []<-chan Result {
    outs := make([]<-chan Result, n)
    for i := 0; i < n; i++ {
        out := make(chan Result)
        outs[i] = out
        go func() {
            defer close(out)
            for job := range in {
                out <- process(job)
            }
        }()
    }
    return outs
}

func fanIn(channels ...<-chan Result) <-chan Result {
    out := make(chan Result)
    var wg sync.WaitGroup
    wg.Add(len(channels))
    for _, c := range channels {
        go func(c <-chan Result) {
            defer wg.Done()
            for v := range c {
                out <- v
            }
        }(c)
    }
    go func() {
        wg.Wait()
        close(out)
    }()
    return out
}
```

N workers run parallel, results merge to single channel.

### 3.5. Context — idiomatic cancel propagation

```go
func serveRequest(ctx context.Context, req Request) (Response, error) {
    ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
    defer cancel()

    db, err := fetchDB(ctx, req.ID)
    if err != nil {
        return Response{}, err
    }

    cache, err := fetchCache(ctx, req.ID)
    // ...
}
```

Convention: first arg `ctx context.Context`. Pass down. Inner function:
- Check `ctx.Err()` before expensive op.
- Pass ctx to downstream.
- Use `ctx.Done()` in select to abort.

Cancel tree: parent cancel → children cancel automatically.

Common pitfalls:
- Store ctx in struct: antipattern usually; ctx should flow, not sit.
- Nil ctx: `context.TODO()` or `context.Background()`, never nil.
- Forget defer cancel: leak timer, cost memory.

### 3.6. sync package alternative

`sync.WaitGroup` — wait for N goroutine done:
```go
var wg sync.WaitGroup
for _, url := range urls {
    wg.Add(1)
    go func(u string) {
        defer wg.Done()
        fetch(u)
    }(u)
}
wg.Wait()
```

`errgroup` (golang.org/x/sync/errgroup) — wait + collect first error:
```go
g, ctx := errgroup.WithContext(ctx)
for _, url := range urls {
    url := url
    g.Go(func() error {
        return fetch(ctx, url)
    })
}
if err := g.Wait(); err != nil {
    return err
}
```

`sync.Once` — run exactly once:
```go
var (
    once sync.Once
    inst *Singleton
)

func Get() *Singleton {
    once.Do(func() { inst = newSingleton() })
    return inst
}
```

`sync.Pool` — object reuse, reduce GC pressure:
```go
var bufPool = sync.Pool{
    New: func() any { return new(bytes.Buffer) },
}

buf := bufPool.Get().(*bytes.Buffer)
defer bufPool.Put(buf)
buf.Reset()
// use buf
```

## 4. Trade-off và quyết định thiết kế

### 4.1. Channel overhead

Channel cheaper than mutex... wait, no. Channel có mutex inside. `ch <- v` acquire lock, copy value, release lock. Throughput ~10M ops/sec for simple channel.

Mutex acquire/release: ~20-50M ops/sec.

Atomic: ~100M+ ops/sec.

Use channel for flow/coordination, not for everything. Hot counter → atomic, not channel.

### 4.2. Goroutine leak

Most common concurrent bug in Go code review:

```go
func get(ch <-chan int) int {
    return <-ch  // leak if ch never sends
}
```

If no one ever sends to ch, goroutine call `get` blocks forever. If spawned from request handler, leak per request.

Pattern: always pair receive with timeout/cancel:
```go
select {
case v := <-ch:
    return v
case <-ctx.Done():
    return 0
}
```

### 4.3. Fan-out without limit = resource exhaustion

```go
for _, item := range items {  // 1M items
    go process(item)
}
```

Spawn 1M goroutine. Each start 2KB stack. 2GB RAM. Plus load on downstream service — DB pool exhaust.

Fix: worker pool bounded size. Or use semaphore:
```go
sem := make(chan struct{}, 100)  // max 100 concurrent

for _, item := range items {
    item := item
    sem <- struct{}{}
    go func() {
        defer func() { <-sem }()
        process(item)
    }()
}
```

### 4.4. Channel vs callback

Some API design use channel for async result:
```go
resultCh := asyncDo()
result := <-resultCh
```

Alternative callback:
```go
asyncDo(func(result Result) { ... })
```

Go idiom: **return channel**. Caller choose sync (`<-ch`) or select (compose). Callback less flexible.

## 5. Entry point: real-world pipeline

Build a URL fetcher with 100 concurrent downloads, result stored in DB, with rate limit, timeout, and graceful shutdown:

```go
func main() {
    ctx, cancel := signal.NotifyContext(context.Background(),
        syscall.SIGINT, syscall.SIGTERM)
    defer cancel()

    urls := loadURLs()

    // Job channel
    jobs := make(chan string, 1000)
    results := make(chan Result, 1000)

    // Spawn fetcher workers
    var wg sync.WaitGroup
    for i := 0; i < 100; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            fetcher(ctx, id, jobs, results)
        }(i)
    }

    // Spawn saver goroutine
    saveDone := make(chan struct{})
    go func() {
        defer close(saveDone)
        saver(ctx, results)
    }()

    // Feed jobs
    go func() {
        defer close(jobs)
        for _, url := range urls {
            select {
            case jobs <- url:
            case <-ctx.Done():
                return
            }
        }
    }()

    wg.Wait()           // wait fetchers done
    close(results)      // signal saver no more
    <-saveDone          // wait saver flush
    log.Println("Graceful shutdown complete")
}

func fetcher(ctx context.Context, id int, jobs <-chan string, results chan<- Result) {
    client := &http.Client{Timeout: 10 * time.Second}
    limiter := time.NewTicker(100 * time.Millisecond)  // 10 req/sec
    defer limiter.Stop()

    for url := range jobs {
        select {
        case <-ctx.Done():
            return
        case <-limiter.C:
        }

        req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)
        resp, err := client.Do(req)
        if err != nil {
            results <- Result{URL: url, Err: err}
            continue
        }
        body, _ := io.ReadAll(resp.Body)
        resp.Body.Close()
        results <- Result{URL: url, Data: body}
    }
}

func saver(ctx context.Context, results <-chan Result) {
    batch := make([]Result, 0, 100)
    flush := func() {
        if len(batch) > 0 {
            db.SaveBatch(ctx, batch)
            batch = batch[:0]
        }
    }
    defer flush()

    ticker := time.NewTicker(time.Second)
    defer ticker.Stop()

    for {
        select {
        case r, ok := <-results:
            if !ok { return }
            batch = append(batch, r)
            if len(batch) >= 100 {
                flush()
            }
        case <-ticker.C:
            flush()
        }
    }
}
```

Bình luận:
- 100 worker concurrent, each rate-limited 10 req/s → 1000 req/s aggregate.
- Saver batches 100 or every second — amortize DB write cost.
- Context cancel propagates on SIGINT/SIGTERM — graceful shutdown.
- wg + close channel + saveDone — proper cleanup order.

Đây là idiomatic Go — 80 dòng code cho production-ready concurrent pipeline. Java equivalent với CompletableFuture + ExecutorService + ScheduledExecutor dễ 200+ dòng.

## 6. Kết nối với các phần khác

Khi đọc **Go runtime** (chương 15), mọi goroutine trong code trên được scheduled bởi GMP. 100 worker trên 8 CPU = 100 G cho ~8 M (OS thread). Efficient M:N.

Khi đọc **Java virtual thread** (chương 9), comparison direct: virtual thread version Java 21 đơn giản tương tự. Goroutine vs virtual thread là same concept — implementation khác.

Khi đọc **Kafka consumer Go** (chương 23), pattern worker pool + channel buffering là skeleton. Kafka client push message to channel, worker process parallel.

Khi đọc **Kubernetes controller** (chương 33), client-go informer uses channel for event delivery, shared workqueue for rate-limited deduplication. Production concurrent code.

Khi đọc **Nginx** (chương 34), Nginx có mô hình khác — single-threaded event loop per worker process. Go mô hình khác — M:N goroutine. Both scale well, khác ở complexity budget (Nginx C, Go higher level).

---

Goroutine + channel là phát minh kỹ thuật đẹp của thế kỷ 21. Không phải vì khái niệm mới — CSP từ 1978 — mà vì **finally practical at scale**. Go team implement runtime đủ sophisticated để primitive ngôn ngữ đơn giản cover production workload.

Rule để viết concurrent Go đúng:
1. **Keep goroutine short-lived** hoặc có clear exit (context.Done, closed channel, break condition).
2. **Bound concurrency** — worker pool, semaphore, rate limit. Unbounded fan-out exhaust resources.
3. **Propagate cancel via context** — functions accept ctx, respect Done.
4. **Close channel from sender** — receiver không close. Convention prevent "send on closed channel" panic.
5. **Test with `-race`** — always. Race detector catches bugs not reachable in test.

Khi bạn đọc Kubernetes code, Prometheus code, CockroachDB code — bạn sẽ thấy những pattern này everywhere. Chúng không arbitrary. Chúng là vocabulary của Go concurrent programming, refined qua 15 năm engineering production.
