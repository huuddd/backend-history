# 19 — Go Standard Library

## 1. Bối cảnh lịch sử: batteries included, nhưng khác Python

Python có "batteries included" philosophy — stdlib rộng, mọi thứ từ XML parser đến SMTP client. Go đi theo triết lý tương tự nhưng **focused hơn**: stdlib target infrastructure và server primitive, không domain-specific.

Stdlib Go có:
- `net/http`: HTTP server/client production-grade.
- `encoding/json`: JSON (idiomatic).
- `database/sql`: driver-agnostic DB API.
- `crypto/*`: TLS, hash, cipher.
- `os`, `io`: file system, stream.
- `sync`, `context`: concurrent primitive.
- `testing`: test framework + benchmark.
- `text/template`, `html/template`: templating.

Thiếu (intentional):
- **No ORM**: `database/sql` là low-level; ORM third-party (GORM, sqlx).
- **No web framework**: `net/http` đủ. Framework (gin, echo) optional.
- **No DI container**: manual wire hoặc Wire (Google) codegen.
- **No logger opinionated**: Go 1.21+ thêm `slog` nhưng ecosystem dùng zap, zerolog.

Triết lý: stdlib provide **primitive đủ cho 80% case**. Third-party fills remaining 20% domain-specific.

Stable commitment: stdlib API không break. Code dùng `net/http` của Go 1.0 compile và run trên Go 1.22.

## 2. Vấn đề cốt lõi: productive mà không phụ thuộc

Python có 500K package trên PyPI; JavaScript có 3M trên npm. Ecosystem lớn nhưng dependency hell — project npm điển hình pull 1000+ transitive dep, supply chain attack risk, node_modules GB.

Go stdlib đủ mạnh để một app HTTP + JSON + DB có thể có **zero external dependency** (trừ DB driver). Binary 10MB, audit supply chain đơn giản.

Đây là reason cloud-native tool thích Go: infrastructure-critical code cần minimal dependency, maximum stability.

## 3. Cơ chế: các package key

### 3.1. net/http

HTTP server:
```go
http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, "Hello")
})
http.ListenAndServe(":8080", nil)
```

Behind scene: `ListenAndServe` create `http.Server`, call `Listen`, accept connection in loop. Per connection: spawn goroutine handle HTTP, parse request, match route (default ServeMux), invoke handler, write response.

Production configuration:
```go
srv := &http.Server{
    Addr:              ":8080",
    Handler:           router,
    ReadTimeout:       10 * time.Second,
    ReadHeaderTimeout: 5 * time.Second,
    WriteTimeout:      10 * time.Second,
    IdleTimeout:       60 * time.Second,
    MaxHeaderBytes:    1 << 20,
}
```

Timeout cực quan trọng — mặc định không có, connection có thể hang forever, tiêu fd. Always set trong production.

HTTP client:
```go
client := &http.Client{
    Timeout: 10 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns:        100,
        MaxIdleConnsPerHost: 10,
        IdleConnTimeout:     90 * time.Second,
    },
}
resp, err := client.Get("https://example.com")
```

Default `http.Client` có **no timeout** — infamous footgun. `http.Get` khi backend slow → goroutine hang, connection leak. Luôn custom client with timeout.

Middleware pattern:
```go
func logging(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r)
        log.Printf("%s %s %v", r.Method, r.URL.Path, time.Since(start))
    })
}

srv := &http.Server{Handler: logging(appHandler)}
```

Composable. No framework needed.

### 3.2. encoding/json

```go
type User struct {
    Name  string `json:"name"`
    Email string `json:"email,omitempty"`
    age   int    // unexported, không serialize
}

// Marshal
data, _ := json.Marshal(user)

// Unmarshal
var u User
json.Unmarshal(data, &u)

// Stream
enc := json.NewEncoder(w)
enc.Encode(user)

dec := json.NewDecoder(r.Body)
dec.Decode(&u)
```

Struct tag control serialization. `omitempty` skip zero value. `-` ignore field.

Performance: standard `encoding/json` sử dụng reflection — chậm hơn than optimized alternative (e.g., `json-iterator/go`, `sonic`). Cho high-throughput service, xem alternative.

Go 1.21 thêm `encoding/json/v2` (experimental) — performance cải thiện, API cleaner. Eventual replacement.

### 3.3. database/sql

```go
db, err := sql.Open("postgres", "postgres://user:pass@host/db")
if err != nil { return err }

// Configure pool
db.SetMaxOpenConns(25)
db.SetMaxIdleConns(5)
db.SetConnMaxLifetime(5 * time.Minute)

// Query
rows, err := db.QueryContext(ctx, "SELECT id, name FROM users WHERE age > $1", 18)
if err != nil { return err }
defer rows.Close()

for rows.Next() {
    var id int64
    var name string
    if err := rows.Scan(&id, &name); err != nil { return err }
    // use
}

// Exec (insert, update)
_, err = db.ExecContext(ctx, "INSERT INTO users(name) VALUES($1)", "Alice")

// Transaction
tx, err := db.BeginTx(ctx, nil)
if err != nil { return err }
defer tx.Rollback()  // no-op if Commit succeed

if _, err := tx.ExecContext(ctx, "UPDATE ..."); err != nil {
    return err  // Rollback runs via defer
}
return tx.Commit()
```

`database/sql` là interface. Driver implement (pq, pgx for Postgres; mysql, sqlite3, etc.).

pgx v5 recommend cho Postgres — native connection (bypass `database/sql` overhead) hoặc via `database/sql` adapter.

ORM: GORM phổ biến, nhưng **nhiều Go dev prefer raw SQL**. Reason: SQL explicit, no magic, performance predictable. Third-party sqlc generate type-safe Go from SQL — popular.

### 3.4. context

Already covered chương 17. Key point: **universal convention**. Every stdlib function doing I/O accept `ctx`.

```go
func (db *DB) QueryContext(ctx context.Context, query string, args ...any) (*Rows, error)
func (c *Client) Do(req *http.Request) (*Response, error)  // req has ctx
```

Propagate context = propagate cancellation = avoid leak.

### 3.5. io — stream abstraction

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

type Closer interface {
    Close() error
}
```

Everything stream-like implement these. File, network, zip, crypto, buffer — all Reader/Writer.

Compose với `io.Copy`:
```go
// Copy HTTP body to file
resp, _ := http.Get(url)
defer resp.Body.Close()

f, _ := os.Create("output.txt")
defer f.Close()

io.Copy(f, resp.Body)  // stream, no full load in memory
```

Middleware via wrap:
```go
gzipWriter := gzip.NewWriter(f)
defer gzipWriter.Close()
io.Copy(gzipWriter, resp.Body)  // write gzipped
```

Unix philosophy: small interface, compose. Go embrace.

### 3.6. testing — built-in

```go
func TestAdd(t *testing.T) {
    got := Add(2, 3)
    if got != 5 {
        t.Errorf("Add(2,3) = %d, want 5", got)
    }
}

func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(2, 3)
    }
}

func ExampleAdd() {
    fmt.Println(Add(2, 3))
    // Output: 5
}
```

Run: `go test`, `go test -bench=.`, `go test -cover`.

Table-driven test idiomatic:
```go
func TestAdd(t *testing.T) {
    cases := []struct {
        name string
        a, b int
        want int
    }{
        {"positive", 2, 3, 5},
        {"negative", -1, -1, -2},
        {"zero", 0, 0, 0},
    }
    for _, tc := range cases {
        t.Run(tc.name, func(t *testing.T) {
            got := Add(tc.a, tc.b)
            if got != tc.want {
                t.Errorf("got %d, want %d", got, tc.want)
            }
        })
    }
}
```

Subtest via `t.Run`. Parallel via `t.Parallel()`.

Coverage built-in. Benchmark built-in. Mock requires third-party (testify, gomock) or handcrafted.

### 3.7. os/signal

Graceful shutdown:
```go
ctx, cancel := signal.NotifyContext(context.Background(),
    syscall.SIGINT, syscall.SIGTERM)
defer cancel()

// Run until signal
<-ctx.Done()
```

Clean, idiomatic. Cancel propagate through context tree.

### 3.8. log/slog — structured logging (Go 1.21+)

Before 1.21, `log` package basic (Printf-style, no structure). Third-party zap, zerolog leading.

Go 1.21 introduce `slog`:
```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
logger.Info("user login",
    "user_id", 42,
    "ip", "10.0.0.1")
// {"time":"...","level":"INFO","msg":"user login","user_id":42,"ip":"10.0.0.1"}
```

Structured, leveled, context-aware. Over time, stdlib likely standard — but third-party still faster in benchmarks.

### 3.9. embed (Go 1.16+)

Embed static file vào binary:
```go
import _ "embed"

//go:embed static/index.html
var indexHTML string

//go:embed static/*
var staticFS embed.FS
```

Ship single binary with HTML, CSS, JS embedded. Simplify deploy — no separate file.

Large binary (+10-50MB), but operational simplicity huge win.

## 4. Trade-off và quyết định thiết kế

### 4.1. Framework vs stdlib

Python: Flask, Django. Java: Spring. Go: `net/http` + minimal.

Options for Go:
- **Stdlib only**: maximum simplicity, zero dep. Works for small-medium service.
- **Lightweight router**: `gorilla/mux`, `chi`. Add middleware, path variable. Still close stdlib.
- **Full framework**: `gin`, `echo`, `fiber`. Performance, convenience feature (binding, validation). Slight magic.

Recommendation: start với stdlib + chi. Upgrade khi cần. Gin nếu team comfortable — performance difference < handler logic overhead for most app.

### 4.2. ORM vs raw SQL

ORM (GORM):
- Pro: productivity for CRUD, associations, migrations.
- Con: generate inefficient SQL, hide query, hard debug, miss Postgres-specific feature.

Raw SQL + sqlc:
- Pro: explicit, optimal SQL, type-safe via code generation.
- Con: more verbose, migration manually.

Modern Go trend: **sqlc + pgx**. Write SQL, generate type-safe Go function. Pragmatic.

### 4.3. Code generation culture

Go embrace code generation — because reflection and generics have cost.

- **Protobuf**: `.proto` → Go struct + gRPC stub.
- **sqlc**: SQL → Go repository code.
- **stringer**: enum → String() method.
- **mockery / gomock**: interface → mock.
- **Wire (Google DI)**: dependency graph → wiring code.

Run via `go generate`. Checked-in. Review-able. Debug-able.

Opposite annotation processor (Java) — generate code visible in source tree.

### 4.4. Testing simplicity

No test framework dialect. `go test` + `*_test.go` files. Subtest. Benchmark.

Community add: `testify/assert`, `gomock`, `httptest`. But core stay minimal.

Run `go test ./... -race -cover` — full test with race detector và coverage. One command.

## 5. Entry point: production HTTP server

Full server in Go stdlib + small third-party:

```go
package main

import (
    "context"
    "database/sql"
    "errors"
    "log/slog"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"

    _ "github.com/lib/pq"
)

type Server struct {
    db     *sql.DB
    logger *slog.Logger
}

func main() {
    logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))

    db, err := sql.Open("postgres", os.Getenv("DB_URL"))
    if err != nil {
        logger.Error("db open", "err", err)
        os.Exit(1)
    }
    db.SetMaxOpenConns(25)
    db.SetMaxIdleConns(5)
    defer db.Close()

    srv := &Server{db: db, logger: logger}

    mux := http.NewServeMux()
    mux.HandleFunc("GET /users/{id}", srv.handleGetUser)
    mux.HandleFunc("POST /users", srv.handleCreateUser)
    mux.HandleFunc("GET /healthz", func(w http.ResponseWriter, r *http.Request) {
        if err := db.PingContext(r.Context()); err != nil {
            http.Error(w, "unhealthy", 503)
            return
        }
        w.WriteHeader(200)
    })

    httpSrv := &http.Server{
        Addr:              ":8080",
        Handler:           loggingMiddleware(logger, mux),
        ReadTimeout:       10 * time.Second,
        ReadHeaderTimeout: 5 * time.Second,
        WriteTimeout:      10 * time.Second,
        IdleTimeout:       60 * time.Second,
    }

    ctx, cancel := signal.NotifyContext(context.Background(),
        syscall.SIGINT, syscall.SIGTERM)
    defer cancel()

    go func() {
        logger.Info("ready", "addr", httpSrv.Addr)
        if err := httpSrv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
            logger.Error("http", "err", err)
            os.Exit(1)
        }
    }()

    <-ctx.Done()
    logger.Info("shutting down")

    shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    httpSrv.Shutdown(shutdownCtx)
    logger.Info("shutdown complete")
}

func loggingMiddleware(logger *slog.Logger, next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r)
        logger.Info("req",
            "method", r.Method,
            "path", r.URL.Path,
            "dur_ms", time.Since(start).Milliseconds())
    })
}

func (s *Server) handleGetUser(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")
    var name string
    err := s.db.QueryRowContext(r.Context(),
        "SELECT name FROM users WHERE id=$1", id).Scan(&name)
    if err != nil {
        http.Error(w, "not found", 404)
        return
    }
    w.Write([]byte(name))
}

func (s *Server) handleCreateUser(w http.ResponseWriter, r *http.Request) {
    // omitted for brevity
}
```

~60 dòng cho production HTTP server với:
- Structured logging.
- DB connection pool.
- Graceful shutdown.
- Timeout config.
- Health check.
- Middleware.

Spring Boot equivalent: ~200 dòng + dependencies. Node.js equivalent: ~100 dòng + 500 npm package.

**Go stdlib productivity** = minimal code + minimal dependency + maximal clarity.

## 6. Kết nối với các phần khác

Khi đọc **Java Spring Boot** (chương 11), comparison stark: Spring provides everything (DI, auto-config, aspect, etc.), Go stdlib provides primitive. Trade-off productivity for simplicity.

Khi đọc **Kafka Go client** (Sarama, confluent-kafka-go), API tầng trên stdlib — socket, goroutine pattern. Consumer group logic built on channel coordination.

Khi đọc **Kubernetes** (chương 33), client-go uses net/http, context, encoding/json — foundation. K8s code = stdlib heavy + informer pattern.

Khi đọc **Postgres internals** (chương 26), pgx driver use `database/sql` hoặc native. Connection pool, prepared statement — same concept mọi ngôn ngữ, Go API minimal.

---

Go standard library là một trong những kỳ tích phần mềm ít được đánh giá đúng. Một thập kỷ qua, thư viện core giữ ổn định, refine incremental, thêm capability mới (modules, embed, slog, generics, new http routing) mà không break code cũ.

Kỹ sư Go dành time viết business logic, không wrap library. Quality của stdlib nghĩa là third-party có bar cao — không phải mọi package được add bừa; only if stdlib miss meaningful gap.

Rule thực dụng khi làm Go: **stdlib trước, third-party sau**. Nếu problem có thể solve với stdlib, đừng import. Dependencies cost: build time, audit burden, supply chain risk, maintenance. Go culture đánh giá cao "zero dependency" library — đôi khi explicit badge trong README.

Simplicity is a feature. Go stdlib is the most sustained demonstration of that principle trong mainstream programming language của thập niên qua.
