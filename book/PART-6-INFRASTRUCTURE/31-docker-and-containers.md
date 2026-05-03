# 31 — Docker và Containers

## 1. Bối cảnh lịch sử: container trước Docker

Container không phải Docker phát minh. Ý tưởng có từ 1979 với Unix `chroot` — giới hạn process's view of file system. Năm 2000, FreeBSD **jails** — isolation mạnh hơn. Năm 2004, Solaris **Zones**. Năm 2008, Linux **LXC (Linux Containers)** — dùng namespace + cgroup.

Vấn đề: LXC là powerful nhưng khó dùng. Manual setup namespace, copy rootfs, configure network. Dev không adopt.

Năm 2013, **Solomon Hykes** tại **dotCloud** demo Docker lần đầu ở PyCon. 5 phút demo thay đổi cách ngành deploy phần mềm mãi mãi. Docker wrap LXC với:
- **Image**: filesystem snapshot, layer-based, shareable.
- **Dockerfile**: declarative build script.
- **Docker Hub**: registry share image.
- **CLI**: `docker run nginx` — one command.

Zero-to-running container trong 30 giây vs LXC's hours of setup. Dev ecstatic. Adoption viral.

Năm 2014, Google release **Kubernetes**, open-source version của internal **Borg** system. Kubernetes dùng Docker image làm unit deploy. Cloud-native era launch.

Năm 2016-2020: Docker transition. Docker Inc. thương mại hóa. **containerd** (runtime) và **runc** (low-level) extract thành standalone projects. Kubernetes drop Docker Engine support (v1.24, 2022), dùng containerd/CRI-O trực tiếp. Docker CLI vẫn phổ biến cho dev; production orchestrator dùng containerd.

Năm 2024: container là default unit of deploy. "Works on my machine" bug nearly extinct. Every serious company containerize workload.

## 2. Vấn đề cốt lõi: virtual machine đắt, bare metal rigid

**Bare metal**: install app directly on OS. Conflict giữa app (libc version, python version). One OS per machine = waste resource.

**Virtual machine** (VMware, KVM, Xen): full OS per VM. Strong isolation. Heavy: GB RAM per VM, GB disk, minute boot.

**Container**: share host kernel. Isolate namespace + cgroup. MB RAM overhead, MB disk, second boot.

Container fit sweet spot: isolation enough cho multi-tenant, lightweight enough cho density (100+ container per host), fast enough cho elastic scale.

Trade-off: share kernel = less isolation than VM. Kernel exploit in container can escape to host. For untrusted code (shared cloud run others' code), VM safer. For own code, container fine.

## 3. Cơ chế: container là gì thực sự

Container không phải entity đặc biệt. Là **process** với extra isolation flag. Kernel Linux không có khái niệm "container" — chỉ có process tree + namespace + cgroup.

### 3.1. Namespaces

Linux có 8 loại namespace isolate:

**PID namespace**: process thấy subset of PID. Inside container, `ps` show container's process only. PID 1 inside = init process của container.

**Net namespace**: isolated network stack. Own virtual interface, routing table, iptables. Container `lo` interface is separate from host.

**Mount (mnt) namespace**: isolated view of mount point. Container rootfs is /, actually at `/var/lib/docker/overlay2/.../merged/` on host.

**UTS namespace**: isolated hostname + domain name. `hostname` inside container differs from host.

**IPC namespace**: isolated SysV IPC (message queue, shared memory, semaphore). Container process can't access host IPC.

**User namespace**: map UID inside to different UID outside. Root inside (UID 0) can be UID 10000 on host — limit host privilege escalation.

**Cgroup namespace**: limit cgroup visibility.

**Time namespace**: offset clock (Linux 5.6+). Rarely used.

Create namespace: `clone()` syscall with `CLONE_NEW*` flags, or `unshare()` from running process.

```c
clone(child_func, stack_top,
      CLONE_NEWPID | CLONE_NEWNET | CLONE_NEWNS | CLONE_NEWUTS | CLONE_NEWIPC | SIGCHLD,
      NULL);
```

That's the core of container creation. Docker orchestrate this + setup rootfs + network.

### 3.2. Cgroups (Control Groups)

Namespaces isolate **visibility**. Cgroups limit **resources**.

Cgroup controllers:
- `cpu`: CPU quota, shares.
- `memory`: RAM limit, swap limit. OOM kill if exceed.
- `io` (blkio in v1): disk bandwidth.
- `pids`: max PID count.
- `net_cls`, `net_prio`: network class, priority.
- `hugetlb`, `rdma`, `devices`, `freezer`, etc.

Cgroup v2 (hierarchical, unified) replace cgroup v1. Modern kernel default v2.

Resource file-based:
```
/sys/fs/cgroup/my-container/
├── cpu.max              "100000 100000"  (100ms/100ms = 1 CPU)
├── memory.max           "536870912"       (512MB)
├── memory.current       (actual usage)
├── cgroup.procs         (list of PID in cgroup)
```

Docker tạo cgroup per container, write limit. Kernel enforce.

OOM: if container exceed memory.max, kernel OOM killer kill process inside cgroup (not host process). Container crash, Docker restart (if `--restart` policy).

### 3.3. Union filesystem — image layer

Container image = stack of layer. Each layer is filesystem diff.

```
Image: myapp:1.0
├── Layer 4: my app code (100MB)
├── Layer 3: Node dependencies (200MB)
├── Layer 2: Node 20 runtime (50MB)
└── Layer 1: Debian slim base (70MB)
```

**Overlay2** (default driver) use OverlayFS. Stack layers. Container read: check top layer, then down. Write: copy-on-write to top-most writable layer (container layer).

Layers shared between container running same image. 100 container from nginx image = 1 copy of nginx bytes on disk.

Layer caching during build:
```dockerfile
FROM node:20
WORKDIR /app
COPY package*.json ./
RUN npm install           ← separate layer, cached if package.json unchanged
COPY . .
RUN npm run build
```

Common mistake: `COPY . .` before `RUN npm install` → dependency reinstall every code change. Separate layers for dependency vs code.

### 3.4. Networking

Default bridge network:

```
[Host eth0 10.0.0.5]
    │
[Bridge docker0 172.17.0.1]
    ├── [Container A veth 172.17.0.2]
    └── [Container B veth 172.17.0.3]
```

Each container has `veth` pair: one end inside container's netns, one on bridge. Bridge like switch — containers talk each other via L2.

NAT via iptables: container → host → outside. Return traffic translate back.

Port publish: `-p 8080:80` — iptables DNAT from host port 8080 to container port 80.

Custom network: `docker network create mynet`. Better isolation, built-in DNS (container name → IP resolution).

### 3.5. Docker daemon vs runtime

```
docker CLI ──(API)──▶ dockerd ──▶ containerd ──▶ runc
                        (daemon)    (manager)    (spawn process)
```

**Docker CLI**: client. Talk REST API to daemon.

**dockerd**: daemon. Build image, manage network, volume, container lifecycle orchestration.

**containerd**: container manager. Container lifecycle (create, start, stop, delete). Higher-level than runc.

**runc**: low-level runtime. Execute `clone()` with namespace, setup cgroup, exec user process. Single binary, conforms OCI Runtime Spec.

Kubernetes dùng containerd (hoặc CRI-O) trực tiếp, skip Docker daemon. Docker CLI separate path.

## 4. Dockerfile và best practice

### 4.1. Dockerfile anatomy

```dockerfile
FROM node:20-alpine          # base image
WORKDIR /app                  # working dir
COPY package*.json ./
RUN npm ci --only=production  # cached layer if files unchanged
COPY . .                      # app code
EXPOSE 3000                   # informational
USER node                     # non-root
CMD ["node", "server.js"]     # default command
```

Build: `docker build -t myapp:1.0 .`. Each instruction create new layer.

### 4.2. Multi-stage build

Separate build environment from runtime:

```dockerfile
# Stage 1: build
FROM node:20 AS builder
WORKDIR /build
COPY . .
RUN npm ci && npm run build

# Stage 2: runtime
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /build/dist ./dist
COPY --from=builder /build/node_modules ./node_modules
CMD ["node", "dist/server.js"]
```

Final image only contain production artifact. Compiler, build tools not shipped. Smaller, more secure.

For Go:
```dockerfile
FROM golang:1.22 AS builder
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o app ./cmd/server

FROM scratch
COPY --from=builder /src/app /app
ENTRYPOINT ["/app"]
```

Final image ~10MB. `scratch` is empty base — no OS at all.

For Java with layered jar:
```dockerfile
FROM eclipse-temurin:21 AS builder
WORKDIR /build
COPY . .
RUN mvn -B package -DskipTests
RUN java -Djarmode=tools -jar target/*.jar extract --layers --destination extracted

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=builder /build/extracted/dependencies/ ./
COPY --from=builder /build/extracted/spring-boot-loader/ ./
COPY --from=builder /build/extracted/snapshot-dependencies/ ./
COPY --from=builder /build/extracted/application/ ./
ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

### 4.3. Image size matters

Smaller image:
- Faster pull on deploy.
- Less disk on node.
- Smaller attack surface.

Ranking base:
- `scratch` (0 byte) — Go static binary.
- `alpine` (~5MB) — musl libc.
- `distroless` (~20MB, Google) — no shell, minimal lib.
- `debian-slim` (~50MB) — trimmed Debian.
- `ubuntu` (~70MB) — full.

Alpine quirk: musl libc not 100% glibc compatible. Java, some Python dependency issue. Use debian-slim if alpine problematic.

### 4.4. Security

- **Non-root user**: `USER node`. Container escape harder.
- **No secret in image**: `.env`, keys, tokens → env var or secret mount, not `COPY secret.key`.
- **Minimal image**: fewer CVE.
- **Pin version**: `FROM node:20.11.1-alpine3.19` vs `FROM node:latest`. Reproducible.
- **Scan images**: Trivy, Snyk detect CVE in layer.
- **Read-only rootfs**: `--read-only` flag if app don't write (or use tmpfs for write paths).

### 4.5. HEALTHCHECK

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=60s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1
```

Docker periodically run. Status reflect in `docker ps`. Orchestrator (Swarm, Kubernetes liveness probe) use.

Kubernetes prefer its own probes (HTTP endpoint, exec command) — often replace Dockerfile HEALTHCHECK.

## 5. Operation

### 5.1. Common commands

```bash
docker build -t myapp:1.0 .
docker run -d -p 8080:3000 --name myapp myapp:1.0
docker logs myapp
docker exec -it myapp sh
docker stop myapp
docker rm myapp
docker rmi myapp:1.0
docker system prune -a     # cleanup unused
```

### 5.2. Volumes

Persist data beyond container lifecycle:

**Bind mount**: host path → container path. `-v /host/data:/data`.

**Named volume**: Docker-managed. `-v mydata:/data`. Docker store at `/var/lib/docker/volumes/mydata/_data`.

**tmpfs**: RAM-backed. `--tmpfs /tmp`.

For production: volumes for state (DB files, uploaded media). Stateless container ephemeral.

### 5.3. Docker Compose

Multi-container app definition:
```yaml
version: "3.9"
services:
  app:
    build: .
    ports: ["8080:3000"]
    environment:
      DB_URL: postgres://postgres:postgres@db:5432/mydb
    depends_on: [db]

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: mydb
      POSTGRES_PASSWORD: postgres
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

`docker compose up` launch everything. Local dev standard.

### 5.4. Registry

Push image to registry for distribution:
```bash
docker tag myapp:1.0 registry.example.com/myapp:1.0
docker push registry.example.com/myapp:1.0
```

Public: Docker Hub, GitHub Container Registry (ghcr.io).
Private: AWS ECR, GCP Artifact Registry, Harbor, Nexus.

## 6. Trade-off và caveat

### 6.1. Container ≠ VM in isolation

Kernel shared. Vulnerability in kernel = attack host from container. Use `seccomp`, `AppArmor`, drop capabilities, rootless Docker.

For untrusted code: **gVisor** (user-space kernel), **Kata Containers** (VM per container), **Firecracker** (microVM from AWS).

### 6.2. Stateful container

Container ephemeral. Restart = new container, state lost unless volume.

Database in container: need persistent volume. Scale compute (can restart container) vs data (volume must migrate).

Kubernetes StatefulSet help. But "database in Kubernetes" is controversial; managed service often easier.

### 6.3. Resource limit

Without `--memory` limit, container can consume all host RAM. One container OOM → host unstable.

Always set limit in production:
```bash
docker run --memory=512m --cpus=1.0 myapp
```

Kubernetes enforce via resource request/limit in pod spec.

### 6.4. Log management

`docker logs` read from daemon's log file. OK for dev.

Production: log to stdout/stderr, orchestrator (Kubernetes, Fluent Bit) aggregate to log backend (Elasticsearch, Loki, Datadog).

Don't log to file inside container — ephemeral, hard to ship.

## 7. Entry point: dockerize a simple service

Node.js HTTP server:
```js
// server.js
const http = require('http');
http.createServer((req, res) => {
    res.end('Hello from container\n');
}).listen(3000);
```

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY server.js ./
EXPOSE 3000
USER node
CMD ["node", "server.js"]
```

```bash
docker build -t hello:1.0 .
docker run -d -p 8080:3000 --name hello hello:1.0
curl http://localhost:8080       # "Hello from container"
docker logs hello
docker stop hello && docker rm hello
```

What actually happened:
1. Docker parse Dockerfile. Each instruction → intermediate image.
2. Final image: series of layers + metadata (CMD, PORT).
3. `docker run`:
   - Create container from image.
   - Setup overlay2 mount.
   - Create namespaces (PID, NET, MNT, UTS, IPC).
   - Setup veth pair, connect to bridge.
   - Configure cgroup with limit.
   - `clone()` new process with namespace flag.
   - Execute CMD via runc in new namespace.
4. Node process PID 1 in container. Listen :3000.
5. `-p 8080:3000`: iptables DNAT host:8080 → container:3000.
6. Client curl to host:8080 → iptables → container → Node → response.

## 8. Kết nối với các phần khác

Khi đọc **Linux Kernel** (chương 2), namespace + cgroup là kernel feature. Docker is tooling on top.

Khi đọc **Kubernetes** (chương 33), K8s orchestrate container at cluster scale. Use same runtime (containerd). Pod = 1+ container share some namespace (net, ipc).

Khi đọc **Java build tools** (chương 13) và **Go project structure** (chương 18), multi-stage Dockerfile is standard packaging. Build in one stage, runtime in minimal base.

Khi đọc **Observability** (chương 38), container has unique challenge: ephemeral, high cardinality label. Prometheus + cAdvisor + log aggregator required.

Khi đọc **Nginx** (chương 34), Nginx container common reverse proxy. Mount config via volume, reload on change.

---

Docker democratized containers. Không phải inventor của namespace (1979 chroot, 2002 mount namespace) hay cgroup (2007 at Google). Nhưng packaging inventor. Dockerfile + image + registry = workflow Dev→Prod consistent.

11 năm sau, container là default. "Cloud-native" essentially means containerize + orchestrate. Legacy app containerize as "lift and shift". New app container-first.

Docker CLI có thể lu mờ trong K8s era. Nhưng Dockerfile, OCI image format — stable standard. Ecosystem beyond Docker Inc. is massive: Kubernetes, containerd, CRI-O, Podman (Red Hat rootless), nerdctl, Kata, gVisor. Ecosystem healthy.

Simple idea: "package app + dep into isolated unit". Simple but profound. Changed 15 năm ngành phần mềm. Next chapter zoom in on namespace + cgroup — the magic machinery below.
