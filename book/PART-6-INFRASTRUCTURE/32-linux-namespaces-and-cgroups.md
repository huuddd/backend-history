# 32 — Linux Namespaces và Cgroups

## 1. Bối cảnh lịch sử: 15 năm building blocks

Containers trên Linux không phải đột phá duy nhất. Là tích lũy của hai thập kỷ small feature được add vào kernel:

**1979**: `chroot()` system call. First isolation primitive. Limited (root inside chroot có thể escape).

**2002**: **Mount namespace** — Linux 2.4.19. First real namespace. Al Viro refactor VFS layer.

**2006**: **UTS namespace** — isolate hostname.

**2006**: **IPC namespace** — isolate System V IPC.

**2007**: **PID namespace** — isolate process ID. Required significant kernel refactor (PID is fundamental identifier).

**2007**: **cgroups v1** — merged by Paul Menage from Google. Google using internally cho **Borg** since 2003.

**2009**: **Network namespace** — isolate network stack. Complex: requires separate routing table, iptables, interface.

**2013**: **User namespace** — complete. UID mapping. Enabler for rootless container.

**2016**: **cgroup v2** — unified hierarchy. Cleaner API.

**2020s**: **Time namespace**, improvements.

Google Borg used containers (Linux cgroup + private filesystem) for 10+ năm trước Docker. Contributed cgroups upstream. LXC tool use all of this from 2008. Docker (2013) was UX breakthrough on top of existing kernel feature.

Point: **container magic is in kernel**, not Docker. Docker orchestrate. Understand kernel = understand what can and cannot do.

## 2. Vấn đề cốt lõi: multi-tenant trên một kernel

Cloud provider run thousands of customer workload. Each customer wants:
- Feel like own machine (own PID 1, own network).
- Can't see neighbor's data.
- Get promised resource (CPU, RAM).

VM give all three via hypervisor — full OS per customer. Heavy.

Container: **share kernel, isolate view + resource**. Lightweight. Trade-off: kernel vulnerability expose.

Linux namespace = view isolation. Cgroup = resource isolation. Together = container.

## 3. Namespaces — chi tiết

### 3.1. Process model of namespace

Namespace is attribute of **task_struct** (Linux kernel's process struct). Task has:
```
task->nsproxy {
    mnt_ns, pid_ns, net_ns, uts_ns, ipc_ns, user_ns, cgroup_ns, time_ns
}
```

Pointer to 8 namespace instances. Two task with same pointer share that namespace.

**Inherit**: child process inherit parent's namespace (pointer copy).

**Create new**: `clone(..., CLONE_NEW*)` set new namespace pointer.

**Enter existing**: `setns()` syscall — change task's pointer. Requires CAP_SYS_ADMIN.

```bash
# List namespace of process
ls -l /proc/$$/ns/
lrwxrwxrwx ... mnt -> 'mnt:[4026531840]'
lrwxrwxrwx ... net -> 'net:[4026531992]'
lrwxrwxrwx ... pid -> 'pid:[4026531836]'
...
```

Numbers are inode of namespace. Same inode = same namespace.

### 3.2. Mount namespace

Traditional Unix: mount table global. Mount anywhere visible everywhere.

Mount namespace: per-namespace mount table.

Inside new mnt ns: initial mount table is copy of parent. Mount/unmount within namespace doesn't affect parent (with `private` propagation).

Propagation types (systemd, Docker config):
- `shared`: mount event propagate both ways.
- `slave`: receive from master, don't send.
- `private`: isolated.

Container: private propagation typical. `rootfs` inside container is `chroot`-like but via mount + pivot_root.

### 3.3. PID namespace

Inside PID namespace, process see different PID.

PID 1 inside = init process. If PID 1 die, entire namespace die (all child killed).

Host see all PID. Container PID N inside = host PID M (some larger number).

Nested namespace possible. Container contain container (Docker-in-Docker).

Implication:
- `kill -1 1` inside container = kill init = container terminate.
- Container init process run by runtime (containerd-shim, tini, dumb-init). It reap zombie, forward signal.

### 3.4. Network namespace

Each netns has:
- Own loopback (`lo`).
- Own network interface.
- Own routing table.
- Own iptables / nftables.
- Own socket namespace.

Virtual ethernet (`veth`): pair of interface, like cable. One end each side. Traffic in one end = out other.

Setup bridge networking manually:
```bash
# Create netns
ip netns add myns

# Create veth pair
ip link add veth-host type veth peer name veth-ns

# Move one end into ns
ip link set veth-ns netns myns

# Configure host side
ip addr add 172.16.0.1/24 dev veth-host
ip link set veth-host up

# Configure ns side
ip netns exec myns ip addr add 172.16.0.2/24 dev veth-ns
ip netns exec myns ip link set veth-ns up
ip netns exec myns ip link set lo up

# Default route
ip netns exec myns ip route add default via 172.16.0.1

# Enable IP forwarding + NAT on host
sysctl -w net.ipv4.ip_forward=1
iptables -t nat -A POSTROUTING -s 172.16.0.0/24 -j MASQUERADE
```

Now myns has internet access via NAT through host. This is essentially what Docker does with bridge network — programmatically.

### 3.5. User namespace

UID mapping:
```
/proc/$PID/uid_map:
  0 100000 65536
  (inside UID 0 maps to outside UID 100000)
  (range 65536 UIDs)
```

Root inside container = UID 100000 on host. Can't affect host files owned by real root.

Useful for **rootless container**: container run as non-root on host, but container process believe is root. Podman default rootless.

Security: user namespace escape easier than other namespace historically. Many CVE. Use with care.

### 3.6. IPC, UTS, cgroup, time namespace

**IPC**: SysV shared memory, semaphore, message queue isolated. Modern app rarely use, but namespace exist.

**UTS**: hostname and domain name.

**cgroup namespace**: limit visibility of cgroup hierarchy. Container only see own cgroup tree.

**Time namespace** (5.6+): offset `CLOCK_MONOTONIC`, `CLOCK_BOOTTIME`. Useful for checkpoint/restore (CRIU).

## 4. Cgroups — chi tiết

### 4.1. Cgroup hierarchy

Cgroup is tree. Root is `/sys/fs/cgroup/`. Every process in exactly one cgroup per controller.

V1: separate tree per controller.
```
/sys/fs/cgroup/cpu/        ← cpu controller tree
/sys/fs/cgroup/memory/     ← memory controller tree
```

V2 (unified): one tree.
```
/sys/fs/cgroup/
├── docker/
│   ├── abc123.../        ← container cgroup
│   └── def456.../
└── system.slice/          ← systemd services
```

Process assign: write PID to `cgroup.procs` file.
```bash
echo 12345 > /sys/fs/cgroup/mygroup/cgroup.procs
```

Now PID 12345 governed by `mygroup` cgroup.

### 4.2. CPU controller

```
cpu.max: "100000 100000"
```
Format: `<quota> <period>` in microseconds. `100000 100000` = 100ms out of 100ms = 1 full CPU.

`200000 100000` = 2 CPU equivalent.
`50000 100000` = 0.5 CPU.

**cpu.weight** (v2) or **cpu.shares** (v1): relative priority. 100 default, 200 double share when contention.

Implementation: CFS (Completely Fair Scheduler) of Linux respect cgroup limit. Process in cgroup with 0.5 CPU quota throttled when cumulative runtime exceed quota in period.

### 4.3. Memory controller

```
memory.max: "536870912"       (512 MiB)
memory.current: "123456789"   (current usage)
memory.high: "400000000"      (soft limit, reclaim pressure)
memory.low: "100000000"       (protected from reclaim)
memory.oom.group: "1"         (kill entire cgroup on OOM)
```

`memory.max` hard limit. Process allocate beyond → OOM kill.

OOM killer select process inside cgroup to kill (by oom_score). With `oom.group=1`, kill all process in cgroup.

**Memory accounting**: anonymous pages, page cache, kernel memory. Tight accounting — page cache used by app count.

### 4.4. Block IO

```
io.max: "8:16 rbps=104857600 wbps=10485760"
```

Limit read/write bandwidth for device 8:16 (major:minor).

Controversial: disk IO hard to limit fair. Cgroup v2 with io.latency more sophisticated.

In cloud, typically limit via VM-level IOPS, not cgroup.

### 4.5. PIDs

```
pids.max: "1024"
```

Limit number of PID in cgroup. Prevent fork bomb.

Modest limit like 1024 catch runaway process creation.

### 4.6. Cgroup v1 vs v2

V1: multiple hierarchies. Process can be in different cgroup per controller. Flexible but complex.

V2: unified hierarchy. One tree. Simpler reasoning.

Modern Linux default v2. Kubernetes 1.25+ fully support v2. Docker 20.10+ support v2.

Older systems still v1 — transitional.

## 5. Trade-off và thực tế

### 5.1. Namespace leak

Network namespace has **abstract socket**. Accessible via Unix socket abstract address. Can leak info between container in some cases.

Mitigation: AppArmor, SELinux policy restrict.

### 5.2. Shared kernel = shared vulnerability

**Dirty COW** (2016), **container escape** CVE few per year. Update kernel. Use seccomp profile to limit syscall — reduce attack surface.

**seccomp-bpf**: BPF filter decide which syscall allowed. Docker default profile block ~50 dangerous syscall (mount, ptrace, etc.).

### 5.3. Cgroup limit semantics

`--memory=512m` doesn't mean "up to 512MB". Process try alloc beyond → OOM. Not "slow down" — abrupt kill.

JVM inside cgroup: must inform JVM of limit via `-Xmx`. JVM pre-Java 10 didn't read cgroup, see host RAM → set heap too big → OOM kill. Java 10+ `-XX:+UseContainerSupport` (default on) read cgroup limit.

Similar for Go: `automaxprocs` or manual `GOMAXPROCS`.

### 5.4. Performance overhead

Namespace: near zero overhead. Just pointer indirection.

Cgroup: small overhead for accounting. Measurable at extreme IO scale, negligible typically.

Overlay filesystem: slight overhead for write (copy-up). Read hit fast.

Network: veth + bridge + iptables = a few microseconds added latency. Host network (`--network host`) remove for latency-critical app.

## 6. Entry point: manually run a container

No Docker. Just kernel primitives.

```bash
# Prepare rootfs
debootstrap --variant=minbase focal /tmp/myfs http://archive.ubuntu.com/ubuntu/

# Create namespace and exec
unshare --mount --pid --uts --ipc --net --user --map-root-user --fork \
    chroot /tmp/myfs /bin/bash

# Inside:
mount -t proc proc /proc
hostname mycontainer
ps aux      # only see process in this ns
```

That's a container. `--user --map-root-user` map host user to root inside.

Add cgroup limit:
```bash
# Host side
mkdir /sys/fs/cgroup/mygroup
echo "100000000" > /sys/fs/cgroup/mygroup/memory.max

# Run process in cgroup
echo $BASHPID > /sys/fs/cgroup/mygroup/cgroup.procs
# From here, this shell limit 100MB
```

Networking requires additional setup (veth, bridge, routing) — more involved.

Tools like `nsenter`, `unshare`, `ip netns` expose kernel features directly. Knowing these = can debug container issue at deepest level.

## 7. Kết nối với các phần khác

Khi đọc **Docker** (chương 31), everything here is what Docker wire up. Docker = UX.

Khi đọc **Kubernetes** (chương 33), pod = group of container share some namespace (net, IPC typically). Kubelet talk to CRI runtime which talk to containerd → runc → kernel primitive.

Khi đọc **Process model** (chương 2), task_struct + namespace pointer = container. No separate kernel object for "container".

Khi đọc **Observability** (chương 38), cAdvisor read cgroup stat for container metrics. Prometheus `container_cpu_usage_seconds_total` come from cgroup accounting.

---

Namespace và cgroup are unsexy kernel feature. Nobody write blog "10 cool things about mount namespace". Yet they are infrastructure of modern computing. Every pod in every Kubernetes cluster in every cloud provider runs on these.

Understand them = debug container issue beyond "Docker say X". Cgroup throttling? Check `cpu.stat`. Memory pressure? Check `memory.events`. Network slow? Tcpdump inside netns.

In next decade, kernel primitive evolve further. **eBPF** (extended Berkeley Packet Filter) add programmable logic to kernel — network policy, observability, security — all via BPF. Cilium, Falco use eBPF heavily. Kernel trend: more programmable, more observable, more secure.

Docker simplify access to feature. But feature itself is kernel. Real abstraction to learn is not Docker commands — is what kernel does when container created. That's forever-useful. Docker CLI might change tomorrow; kernel stays.
