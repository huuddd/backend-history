# 18 — Go Project Structure

## 1. Bối cảnh lịch sử: từ GOPATH đến modules

Go 1.0-1.10 (2012-2018) có **GOPATH** model:
```
$GOPATH/
├── src/
│   ├── github.com/user/project/    # code của bạn
│   └── github.com/other/lib/       # dependency
├── pkg/                            # compiled package
└── bin/                            # installed binary
```

Every Go code phải trong `$GOPATH/src`. Import path là path under `src/`. Dependency: `go get github.com/x/y` clone to `$GOPATH/src/github.com/x/y`.

Vấn đề:
- **No version**: `go get` luôn pull latest commit. Library owner push breaking change → bạn break.
- **One copy**: cả machine chỉ có một version của lib. Dự án A cần v1, dự án B cần v2 → conflict.
- **GOPATH rigid**: không thể có code Go ngoài GOPATH.

Năm 2016-2017, community fragmentation với third-party tools: `dep`, `glide`, `godep`, `govendor`. Mỗi tool incompatible.

Go 1.11 (2018) release **Go modules** — official solution. `go.mod` file declare module path + dependency + version. `go.sum` lock hash. Code có thể ở bất kỳ directory nào, không cần GOPATH (cho module mode).

Go 1.16 (2021) modules default. GOPATH mode deprecated.

Ngày nay: modules standard. Project layout simple.

## 2. Vấn đề cốt lõi: convention lỏng, flexibility cao

Java có Maven convention strict (`src/main/java`, `src/test/java`). Go không có official convention — language không dictate layout.

Community-created convention: [golang-standards/project-layout](https://github.com/golang-standards/project-layout). Popular nhưng **không official** — Go team explicitly say nó không endorse.

Kết quả: Go project layout varies. Mỗi team convention riêng. Có pros (flexible, fit domain) and cons (consistency lower).

Convention phổ biến:

```
my-project/
├── cmd/                    # main packages (binary entry points)
│   ├── server/main.go
│   └── cli/main.go
├── internal/               # private packages (không import được từ ngoài)
│   ├── handler/
│   ├── service/
│   └── repository/
├── pkg/                    # public packages (library có thể import)
│   └── client/
├── api/                    # API spec (proto, openapi)
├── configs/                # config files
├── scripts/                # build/deploy scripts
├── migrations/             # DB migrations
├── go.mod
├── go.sum
├── Makefile
└── README.md
```

Ý nghĩa:
- `cmd/`: mỗi subdirectory là một binary. `go build ./cmd/server` tạo `server` executable.
- `internal/`: Go compiler enforce — package trong `internal/` không import được từ ngoài module. Encapsulation.
- `pkg/`: public library. Nếu module của bạn là library, đây là API surface.

## 3. Cơ chế

### 3.1. go.mod

```
module github.com/myorg/myproject

go 1.22

require (
    github.com/gorilla/mux v1.8.1
    github.com/lib/pq v1.10.9
    go.uber.org/zap v1.27.0
)

require (
    github.com/golang/protobuf v1.5.4 // indirect
)

replace github.com/old/lib => github.com/new/lib v1.0.0

exclude github.com/bad/lib v0.9.0
```

Directive:
- `module`: module path. Import path của package = module path + path in repo.
- `go`: Go version required (compiler enforce).
- `require`: direct + transitive dependency with version.
- `replace`: override dependency source (local dev, fork).
- `exclude`: disallow specific version.

### 3.2. Semantic versioning và import path

Go modules enforce **semver**:
- v0.x.x: unstable.
- v1.x.x: stable, backward compatible.
- v2+: **import path change**. Must be `github.com/x/y/v2`. Enforce visibility — upgrading v2 is explicit break.

Major version bump không silent — import path change force code to update.

Pseudo-version for commits without tag: `v0.0.0-20230101120000-abc123def456`. Timestamp + commit hash.

### 3.3. go.sum

Hash of dependency content + go.mod. Lock file for reproducibility.
```
github.com/gorilla/mux v1.8.1 h1:abc...
github.com/gorilla/mux v1.8.1/go.mod h1:def...
```

`go build` verify hash. Any tamper fail. Security — protect against malicious mirror.

### 3.4. Dependency resolution — Minimal Version Selection

Maven: "nearest wins" (arbitrary). npm: version range resolve complex.

Go: **Minimal Version Selection (MVS)**. Rule: use lowest version that satisfies all requirement.

Example:
- Your go.mod: require A v1.2
- A's go.mod: require B v1.3
- Your go.mod: require B v1.1

Final B version: **v1.3** (max of v1.3 and v1.1).

Philosophy: build reproducible, không surprise upgrade. Upgrade is explicit — `go get lib@v1.5`.

### 3.5. Package visibility

Go không có `public`, `private` keyword. **Case-based visibility**:
- Identifier start với uppercase → exported (public).
- Lowercase → unexported (package-private).

```go
package user

type User struct {
    Name string   // exported
    age  int      // unexported
}

func (u *User) Greet() {}    // exported
func (u *User) internal() {} // unexported
```

Simple rule. Enforce by compiler.

### 3.6. Import và package

Every Go file start:
```go
package foo

import (
    "fmt"
    "log"

    "github.com/myorg/myproject/internal/handler"
    "github.com/gorilla/mux"
)
```

Import path = module path + path to package. Compiler find in module cache `$GOPATH/pkg/mod` (downloaded from proxy).

**No circular import**. Compiler enforce. Refactor when circular appear — usually sign of poor design.

**Internal packages**: path `.../internal/...` — import only from descendant of `internal/`'s parent.

```
myproject/
├── internal/
│   └── privatelib/
├── subpkg/
│   └── file.go   // OK: can import privatelib
```

Other module cannot import `myproject/internal/...` — compiler error.

## 4. Tooling

### 4.1. Go command — toàn năng

```bash
go build ./cmd/server       # compile
go run ./cmd/server         # compile + run
go test ./...               # test all packages
go test -race ./...         # with race detector
go test -cover ./...        # coverage
go vet ./...                # static analysis
go fmt ./...                # format code
go mod tidy                 # update go.mod/go.sum
go mod graph                # dependency graph
go get -u ./...             # update dependencies
go install github.com/x/y   # build + install binary
go doc fmt.Println          # show doc
```

Một tool. Simple. Opposite Java (mvn, gradle, javac, jlink, jps, jmap, jhat — 10+ tools).

### 4.2. go fmt — no style debate

Go fmt là official formatter. One style. Run on save (IDE). No bikeshed on tab vs space (Go uses tab), brace style, line length.

Team productivity: không code review comment về style.

### 4.3. go vet và staticcheck

`go vet` — built-in static analysis. Detect:
- Unreachable code.
- Wrong Printf format verb.
- Shadow variable.
- Struct tag misuse.

`staticcheck` (third-party) — deeper analysis. Dead code, simplify, deprecated API.

Combined with `golangci-lint` aggregator — run 20+ linter in one command. Most Go project CI run linter + test.

### 4.4. Build — cross-compile dễ

```bash
GOOS=linux GOARCH=amd64 go build -o server-linux
GOOS=windows GOARCH=arm64 go build -o server-windows.exe
GOOS=darwin GOARCH=arm64 go build -o server-mac
```

One binary, múa platform. No cross-compiler toolchain needed — Go ship với every target.

Build flags useful:
- `-ldflags "-X main.version=1.0.0"` — inject variable at build (version, commit hash).
- `-ldflags "-s -w"` — strip debug info, smaller binary.
- `-trimpath` — remove absolute path from binary (reproducible).
- `CGO_ENABLED=0` — pure Go, no libc dependency, works in scratch Docker.

### 4.5. go generate

Code generation hook:
```go
//go:generate protoc --go_out=. foo.proto
```

`go generate ./...` run directive. Common use: protobuf, mock, stringer (enum-to-string), templates.

Generated code committed to repo — consistent with Go philosophy "explicit > implicit".

## 5. Entry point: typical microservice layout

```
myservice/
├── cmd/
│   └── server/
│       └── main.go              # entry, DI wire-up
├── internal/
│   ├── config/
│   │   └── config.go            # env var parse
│   ├── transport/
│   │   ├── http/
│   │   │   ├── server.go        # HTTP setup, middleware
│   │   │   ├── handler_user.go
│   │   │   └── handler_order.go
│   │   └── grpc/
│   │       └── server.go
│   ├── service/
│   │   ├── user.go              # business logic
│   │   └── order.go
│   ├── repository/
│   │   ├── user_pg.go           # Postgres impl
│   │   └── order_pg.go
│   └── domain/
│       ├── user.go              # entity, value object
│       └── order.go
├── migrations/
│   ├── 001_init.up.sql
│   └── 001_init.down.sql
├── deployments/
│   ├── Dockerfile
│   └── k8s/
├── scripts/
├── go.mod
├── go.sum
├── Makefile
└── README.md
```

main.go:
```go
func main() {
    cfg := config.Load()
    
    logger, _ := zap.NewProduction()
    defer logger.Sync()

    db, err := sql.Open("postgres", cfg.DBURL)
    if err != nil {
        logger.Fatal("db connect", zap.Error(err))
    }
    defer db.Close()

    userRepo := repository.NewUserPG(db)
    orderRepo := repository.NewOrderPG(db)
    userService := service.NewUser(userRepo, logger)
    orderService := service.NewOrder(orderRepo, logger)

    httpSrv := http.NewServer(cfg.HTTPAddr, userService, orderService, logger)

    ctx, cancel := signal.NotifyContext(context.Background(),
        syscall.SIGINT, syscall.SIGTERM)
    defer cancel()

    go func() {
        if err := httpSrv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
            logger.Fatal("http", zap.Error(err))
        }
    }()
    logger.Info("ready", zap.String("addr", cfg.HTTPAddr))

    <-ctx.Done()
    logger.Info("shutdown")

    shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    httpSrv.Shutdown(shutdownCtx)
}
```

Đặc điểm:
- **Manual DI**: không framework. Construct dependency tree explicit.
- **Interface small**: repository interface define ở service package, implemented ở repository package. Consumer define interface (dependency inversion).
- **Graceful shutdown**: context propagate cancel từ signal → HTTP server. Drain request in-flight.
- **Config via env**: no config file (cloud-native pattern).

## 6. Kết nối với các phần khác

Khi đọc **Java project structure** (chương 10), comparison:
- Java: Maven convention, DI framework magic, annotation-driven.
- Go: loose convention, manual DI, explicit code.

Java productivity từ framework. Go productivity từ simplicity + fast compile. Trade-off: Java framework shields complexity (beginner productive faster); Go forces explicit (senior ship faster, junior slower at first).

Khi đọc **Docker** (chương 31), Go multi-stage Dockerfile tiêu chuẩn:
```dockerfile
FROM golang:1.22 AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o server ./cmd/server

FROM scratch
COPY --from=builder /app/server /server
ENTRYPOINT ["/server"]
```

Final image ~20MB. No OS — `scratch`. `CGO_ENABLED=0` essential.

Khi đọc **Kubernetes** (chương 33), Go binary with env-based config fits 12-factor app perfectly. ConfigMap + Secret → env var → config.Load(). Deployment YAML straightforward.

---

Go project structure reflects language philosophy: **loose convention, strong tooling, explicit code**. Kết quả: mỗi project có personality, nhưng Go engineer dễ dàng đọc code mới — because no hidden framework magic, no annotation mystery, no classpath surprise.

Nếu bạn đọc code Kubernetes, Docker, Prometheus, bạn sẽ thấy layout tương tự trên — `cmd/`, `internal/`, `pkg/`. Not because required, but because community converged trên cái work. Convention thành pattern through practice — most Go way.

Boring project structure thắng clever project structure. Khi team expand từ 2 lên 20, predictable layout valuable hơn creative layout. Go ensures predictability qua convention implicit — loose enough for variety, strong enough for familiarity.
