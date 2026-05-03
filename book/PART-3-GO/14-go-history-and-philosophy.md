# 14 — Go: Lịch sử và Triết lý

## 1. Bối cảnh lịch sử: ba kỹ sư, một compile time, và một ngôn ngữ

Năm 2007, tại Google Mountain View, ba kỹ sư đang chờ một build C++ hoàn thành. Đây là pattern hàng ngày: Google codebase C++ khổng lồ, build cục bộ tốn phút đến giờ, distributed build Blaze tốn phút. Ba người — **Rob Pike** (người đồng sáng tạo Plan 9, UTF-8, Unix), **Robert Griesemer** (kỹ sư JavaScript V8, Java HotSpot), **Ken Thompson** (đồng sáng tạo Unix, C, UTF-8) — bắt đầu thảo luận.

Họ không hài lòng với C++ về:
- **Build time**: template metaprogramming khiến mỗi change rebuild cascading.
- **Header complexity**: `#include` cycle, forward declaration, ODR violations.
- **Concurrent programming primitive**: thread + mutex quá low-level cho code server.
- **Dependency management**: không có. Mỗi project reinvent wheel.

Họ cũng không muốn Java: JVM phức tạp, startup chậm, không produce binary tĩnh.

Họ muốn một ngôn ngữ:
- Compile nhanh (mục tiêu ban đầu: second-order speedup).
- Binary tĩnh, deploy đơn giản.
- Concurrency primitive high-level (học từ Hoare's CSP).
- Syntax tối giản — dễ đọc, ít surprise.
- Static typing nhưng không quá verbose.

Tháng 9/2007, họ bắt đầu design. Tháng 11/2009, Google open-source **Go 1.0** không chính thức. Năm 2012, Go 1.0 stable release — với cam kết **backward compatibility mạnh mẽ**: code Go 1.0 sẽ compile và chạy đúng trên mọi Go 1.x sau đó. Cam kết này được giữ 13 năm tính đến 2024.

Cloud computing bùng nổ 2013-2015 là happy accident cho Go. Docker (2013) viết bằng Go. Kubernetes (2014) — Google open-source — viết bằng Go. Prometheus, Terraform, Consul, etcd, CockroachDB, InfluxDB, TiDB — toàn stack cloud-native modern viết bằng Go. Năm 2024, Go là ngôn ngữ không thể thiếu nếu bạn làm infrastructure.

Bài học: ngôn ngữ không thắng vì "đẹp nhất". Thắng vì **đúng thời điểm, đúng use case, có backing của tổ chức lớn**. Go có cả ba. Và triết lý minimalism của nó — "less is exponentially more" như Pike nói — chứng tỏ đúng ở scale.

## 2. Vấn đề cốt lõi: C++ và Java đều không đúng cho cloud-native

Google năm 2007 có hai mainstream: C++ cho performance-critical (search, ads), Java cho enterprise (Gmail backend phần nào). Cả hai đều thiếu thứ Google cần cho thế hệ mới:

**Binary deploy đơn giản**. C++ binary thường dynamic-link — depend libstdc++, libc, versions. Docker chưa tồn tại. Deploy là replicate machine-level dependency. Java needs JVM installed. Go **static binary**: 20MB `scp` to server, chạy ngay. Cloud-native đòi exactly điều này.

**Fast iteration với static safety**. Python fast iterate nhưng runtime error mới thấy. C++ static check nhưng compile chậm. Go chọn middle: static type, nhưng compile speed gần Python (mục tiêu). Compiler đơn giản đủ để fast; type system đơn giản đủ để check nhanh.

**Concurrent servers**. Go's goroutine + channel là reaction với nỗi đau Google writing servers in C++. Thread pool, condition variable, lock — programmer làm sai thường xuyên. Goroutine cheap, channel type-safe — primitive đúng cho server logic.

**Operational simplicity**. Go compiler tạo binary single-file. Crash produce stack trace tốt (Panic message). Profiling built-in (pprof). Không cần agent, sidecar cho basic observability. Ops engineer cheerful.

## 3. Cơ chế: triết lý minimalism

### 3.1. Syntax tối giản

Java có 50+ keyword. C++ có 90+. Go có **25**. Không class, không inheritance (có embedding), không generic đến 1.18 (rồi có, simple), không exception (có panic/recover, rarely used), không attribute/annotation.

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello")
}
```

Không `public static void`. Không `System.out`. Không `class`. Không boilerplate.

Ngữ pháp Go viết được trên 2 trang A4. Ngữ pháp C++ hơn 1000 trang formal spec. Đây là trade-off tường minh: Go từ chối feature để giữ simplicity.

### 3.2. Interface implicit

Go không có `class implements interface`. Interface được implement **implicit** — nếu type có method matching, nó implement interface.

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type MyFile struct { ... }
func (f *MyFile) Read(p []byte) (int, error) { ... }

// MyFile implement Reader tự động. Không declare.
```

Ý nghĩa: library A define interface, library B define type. Nếu method match, work together — dù A và B không biết nhau. Composition không cần coordination.

Trade-off: bạn không explicit biết type implement interface nào. Tool (IDE) giúp. Nhưng có moment bạn đổi method signature và break implementation mà compiler không catch explicit — refactoring hơi risky.

### 3.3. No inheritance — embedding thay

Go **không có class inheritance**. Thay vào: composition qua **embedding**.

```go
type Animal struct {
    Name string
}
func (a *Animal) Greet() { fmt.Println("Hello, I'm", a.Name) }

type Dog struct {
    Animal         // embed
    Breed string
}

d := Dog{Animal: Animal{Name: "Rex"}, Breed: "Lab"}
d.Greet()          // Method của Animal available
d.Name             // Field của Animal accessible
```

Dog is-not-Animal (không subtype). Dog has-Animal (composition). Method promoted lên Dog.

Khác OOP: không virtual dispatch. Không override. Đơn giản hơn, nhưng lost một số pattern.

Bài học: **composition over inheritance** — principle OOP cổ. Go enforce by removing inheritance.

### 3.4. Error handling — explicit

Go không exception. Error là return value:

```go
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

result, err := divide(10, 0)
if err != nil {
    return err  // hoặc xử lý
}
```

Pattern `if err != nil { return err }` xuất hiện khắp codebase Go. Verbose. Lap tiện là: **bạn thấy mọi error handling explicit**. Không exception lurking.

Go 1.13 thêm error wrapping (`errors.As`, `errors.Is`, `fmt.Errorf("%w", err)`). Go 1.20 thêm multi-error. Error handling vẫn verbose, nhưng giờ composable.

Controversy: nhiều developer không thích pattern. Rust's `Result` + `?` operator elegant hơn. Go cộng đồng đã vote against `try` keyword năm 2019. Minimalism > ergonomics trong Go philosophy.

### 3.5. Goroutine và channel — CSP hiện đại

```go
ch := make(chan int)

go func() {
    ch <- 42      // send
}()

x := <-ch         // receive
```

`go f()` — spawn goroutine chạy f. Goroutine cheap (~2KB stack ban đầu, grow dynamic). Channel là typed, synchronized communication.

Idiom: "**Don't communicate by sharing memory; share memory by communicating.**" Thay vì mutex trên shared state, goroutine own state và communicate qua channel.

Concurrency pattern:
- Fan-out: nhiều goroutine đọc từ 1 channel.
- Fan-in: nhiều goroutine ghi vào 1 channel, một goroutine đọc.
- Pipeline: channel chain các stage.
- Select: `select { case <-ch1: ... case <-ch2: ... }` đa-channel wait.
- Cancellation: `context.Context` propagate cancel qua channel `Done()`.

Trade-off: channel không luôn đúng. Shared map với mutex đôi khi đơn giản hơn. Rule: dùng channel cho flow data, mutex cho shared state. Community đồng ý dần qua thời gian.

### 3.6. Static linking và fast compile

Go build mặc định tạo static binary. Dependency gom vào binary. Không `libgo.so` cần install.

Binary ~10-50MB cho app typical. Lớn hơn C (~1MB) nhưng nhỏ hơn Java (JVM + JAR = 300-500MB container).

Compile speed: Go claim "compile speed of scripting language". Reality: 2-10 seconds cho project medium, 20-60s cho project lớn. Nhanh hơn C++ (minute-hour), Java (seconds nhưng với cold Maven, minute).

Tại sao fast:
- No header file. Import declared, compiler parse định nghĩa một lần.
- Compiler đơn giản — không template, không macro, không optimizer heavy (C2/LLVM).
- Parallel compile package.

Trade-off: Go binary không tối ưu như GCC/LLVM cho CPU-bound. Benchmark Go vs C++ với heavy compute, C++ thắng 1.5-3×. Nhưng Go operational speed và developer speed compensate cho 90% use case.

## 4. Quyết định thiết kế gây tranh cãi

### 4.1. Không generics (cho đến 1.18)

Go 1.0-1.17 (2012-2022) **không có generics**. Bạn không thể viết `List<T>` — phải `[]interface{}` (any) và type assert. Không typed collection.

Community complain mãnh liệt. Go team cautious — "generics khó thiết kế đơn giản". Proposed drafts, rejected, iterated.

Go 1.18 (2022) release generics:
```go
func Min[T constraints.Ordered](a, b T) T {
    if a < b { return a }
    return b
}
```

Type parameter in bracket. Constraint via interface. Simpler than Java's wildcards, Scala's variance.

Adoption gradual. Standard library added generic slices/maps package (`slices`, `maps`). Stdlib map-heavy không rewrite for backward compat.

Bài học: **ngôn ngữ trưởng thành thừa nhận thiếu sót thiết kế**. Go team cẩn thận — tốt. Nhưng 10 năm không có generics là đắt. Balance between stability and evolution.

### 4.2. No exceptions, no try/catch

Java/C# developer mới dùng Go shock nhất với error handling verbose. Pattern:
```go
f, err := os.Open(name)
if err != nil {
    return err
}
defer f.Close()

data, err := io.ReadAll(f)
if err != nil {
    return err
}

err = process(data)
if err != nil {
    return err
}
```

Bốn if err != nil cho operation đơn giản.

Triết lý: **making control flow visible**. Exception giấu control flow — bạn không biết function có throw không trừ khi đọc code/doc. Go force error handle at call site.

Trade-off: verbose, boilerplate, sometimes developer `if err != nil { return err }` không add context — bad practice but common.

Solution: `errors.Join` (Go 1.20), `fmt.Errorf("context: %w", err)` wrap. Handle với context, not silent forward.

### 4.3. No package versioning originally

Go 1.0-1.10 không có dependency versioning. `go get` pull latest từ GitHub. Breakage khi library owner push breaking change.

Third-party tool: `dep`, `glide`, `godep` — fragment ecosystem.

Go 1.11 (2018) introduce **Go modules**. `go.mod` declare dependencies with version. `go.sum` lock hash cho integrity. Modules stable in Go 1.14.

Modules là major addition — took 10 years. Pattern: Go team ship stable, reactive additions.

## 5. Entry point: một Go server đơn giản

```go
package main

import (
    "log"
    "net/http"
)

func main() {
    http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
        w.Write([]byte("Hello"))
    })
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

Build + run:
```bash
go build -o server
./server
```

Thực hiện:
1. `go build` invoke Go compiler: parse, type check, generate native code, link runtime + stdlib + user code → binary tĩnh ~10MB.
2. `./server` — OS exec binary. Go runtime init trước main().
3. Runtime create initial OS thread (M). Allocate heap. Init goroutine scheduler.
4. Runtime call `main.main()`.
5. `http.HandleFunc` register handler với default ServeMux.
6. `http.ListenAndServe(":8080", nil)` create Server, bind TCP port 8080, enter accept loop.
7. Per incoming connection: spawn goroutine handle request. Goroutine read HTTP, match route, invoke handler, write response.

Cold start: từ `./server` đến server accept = **~10ms**. Java Spring Boot equivalent: 1-5 seconds.

Memory: idle server ~15MB RSS. Spring Boot: ~200-400MB.

Đây là lý do Go thắng cho microservice/serverless nơi start latency và memory footprint matter.

## 6. Kết nối với các phần khác

Khi đọc **Go Runtime** (chương 15), bạn sẽ thấy GMP scheduler là implementation của "goroutine cheap" — M:N mapping, work stealing, preemption, netpoller.

Khi đọc **Go Memory Model** (chương 16), simpler hơn Java — channel send/receive establish happens-before, tránh shared mutable state. Less footgun.

Khi đọc **Goroutine và Channel** (chương 17), pattern practical. Select, context, sync.WaitGroup, errgroup — build large concurrent system.

Khi đọc **Docker và Kubernetes** (chương 31, 33), bạn sẽ thấy Go là DNA của cloud-native. Kubernetes internal là tens of thousand goroutine coordinating qua informer pattern, work queue, client-go — tất cả idiomatic Go.

Khi đọc **Java History** (chương 6), so sánh đặc điểm. Java: verbose, powerful, mature ecosystem, heavy runtime. Go: concise, minimal, growing ecosystem, lightweight runtime. Chọn dựa use case — không winner universal.

---

Go là counter-example cho phức tạp. Trong ngành công nghiệp phần mềm nơi mỗi ngôn ngữ mới thêm feature, Go thắng bằng cách **không thêm**. Ba kỹ sư chờ build C++ đã tạo ra một ngôn ngữ mà — 17 năm sau — vẫn có syntax spec ngắn đáng ngạc nhiên.

Triết lý Pike: "**Simplicity is complicated.**" Không thêm feature là quyết định; quyết định đòi discipline. Ngôn ngữ với generics, pattern matching, macro là dễ thêm. Nói "không" đòi taste.

Nếu bạn làm infrastructure, Go là default. Nếu bạn làm microservice cloud-native, Go là choice lý tưởng. Nếu bạn làm enterprise business logic phức tạp, Java vẫn thắng. Go không thay thế Java; Go phục vụ một niche — và niche đó là nơi 80% infrastructure thế giới đang chạy.
