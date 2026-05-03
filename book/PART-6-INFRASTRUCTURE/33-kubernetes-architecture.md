# 33 — Kubernetes Architecture

## 1. Bối cảnh lịch sử: Borg, Omega, Kubernetes

Trong Google, từ đầu 2000s, **Borg** — orchestrator internal — chạy mọi thứ: Search, Gmail, AdWords, YouTube. Borg manage hàng trăm ngàn job trên hàng trăm ngàn máy. Application team submit job; Borg schedule, place, restart nếu fail.

Năm 2013, Google thấy cloud computing booming, competitor AWS lead. Chọn: open-source Borg-inspired system để **define industry standard**. Team do Brendan Burns, Joe Beda, Craig McLuckie lead.

Năm 2014 tại DockerCon, Kubernetes announce. Tên Hy Lạp "κυβερνήτης" (helmsman, pilot). K8s = 8 chữ giữa K và s.

Năm 2015, **CNCF (Cloud Native Computing Foundation)** form, Google donate Kubernetes. Vendor-neutral governance.

2016-2019: adoption explode. Every cloud provider managed K8s (GKE, EKS, AKS). Most enterprise plan or run K8s.

2024: Kubernetes là de facto standard. "Cloud-native" essentially means K8s. Alternative (Nomad, Docker Swarm, Mesos) tồn tại nhưng niche.

Kubernetes không phải first container orchestrator. Mesos (2009), Docker Swarm (2014), Nomad (2015) all predate or parallel. But K8s won vì: Google pedigree, CNCF neutrality, early cloud provider backing, ecosystem mass.

## 2. Vấn đề cốt lõi: manage hundreds of container at scale

Few container on few machine: SSH, `docker run`, `docker logs`. Manual.

Thousand container on dozen machine: script hell. Which container on which node? What if node fail? How scale up? How roll out update without downtime?

Kubernetes abstract cluster as **single logical pool of compute**. You declare intent ("I want 10 replica of this container, expose port 80, network accessible"). K8s enforce.

**Declarative**: you describe desired state. K8s continuously reconcile actual vs desired.

**Self-healing**: container crash → K8s restart. Node fail → K8s reschedule pod to healthy node.

**Rolling update**: update app with zero downtime. K8s gradually replace old pod with new.

## 3. Architecture

### 3.1. Control plane vs node

```
┌───────────────────────────────────────┐
│       Control Plane (master)          │
├───────────────────────────────────────┤
│ ┌────────┐ ┌──────────┐ ┌──────────┐  │
│ │kube-api│ │controller│ │scheduler │  │
│ │server  │ │manager   │ │          │  │
│ └───┬────┘ └──────────┘ └──────────┘  │
│     │                                  │
│ ┌───▼────┐                             │
│ │  etcd  │                             │
│ └────────┘                             │
└───────────────┬───────────────────────┘
                │
          ┌─────┴─────┬─────────┐
          │           │         │
      ┌───▼───┐   ┌───▼───┐ ┌──▼────┐
      │Node 1 │   │Node 2 │ │Node N │
      ├───────┤   ├───────┤ ├───────┤
      │kubelet│   │kubelet│ │kubelet│
      │kube-  │   │kube-  │ │kube-  │
      │proxy  │   │proxy  │ │proxy  │
      │       │   │       │ │       │
      │ Pods  │   │ Pods  │ │ Pods  │
      └───────┘   └───────┘ └───────┘
```

**Control plane** components (usually 3+ replicas for HA):

- **kube-apiserver**: REST API front-end. Validate, persist to etcd, emit events.
- **etcd**: distributed key-value store (Raft consensus). Source of truth for cluster state.
- **kube-scheduler**: watch new pod (spec but no node), assign to node.
- **kube-controller-manager**: run control loops (Deployment, ReplicaSet, Node lifecycle, endpoint).
- **cloud-controller-manager**: cloud-specific (LoadBalancer, Volume provision).

**Node** components (each worker):

- **kubelet**: agent. Watch apiserver for pod assigned to this node, ensure containers running.
- **kube-proxy**: implement Service abstraction via iptables/IPVS.
- **Container runtime**: containerd, CRI-O. Actually create container.

### 3.2. API-driven

Everything in K8s is **API object** stored in etcd. Deployment, Pod, Service, ConfigMap — all REST resource.

```
GET /api/v1/namespaces/default/pods
POST /apis/apps/v1/namespaces/default/deployments
PATCH /api/v1/namespaces/default/pods/mypod
```

`kubectl` is thin wrapper on REST API. Also controllers and other tools.

Declarative: submit YAML (or JSON). apiserver validate, write etcd. Controllers observe change, act.

### 3.3. Controller pattern

**Control loop**:
```
while true:
    desired = watch spec from apiserver
    current = observe cluster
    if current != desired:
        reconcile (take action)
```

Deployment controller example:
1. Spec: "3 replicas of myapp:v1".
2. Current: 2 pods running (one died).
3. Action: create 1 new pod.

Controllers are idempotent. Run continuously. Reach desired state.

Custom controller (CRD + operator pattern) — extend K8s. Prometheus Operator, cert-manager, ArgoCD all built on this pattern.

### 3.4. etcd — critical dependency

All state in etcd. Lose etcd data = lose cluster state (pods live but untracked).

etcd run as 3 or 5 node Raft cluster. Quorum = N/2+1. 3-node tolerate 1 failure; 5-node tolerate 2.

Backup etcd frequently. Lose data → restore from backup.

Performance: etcd latency critical. Local SSD, low-latency network. apiserver → etcd every write. High write rate (many pod churn) stress etcd.

## 4. Core objects

### 4.1. Pod

**Pod**: 1+ container share namespace (network, IPC, optionally storage). Atomic unit of scheduling.

Multi-container pod rarely used. Common: sidecar (logging agent, proxy), init container (setup).

Single container pod typical.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  containers:
  - name: app
    image: myapp:1.0
    ports:
    - containerPort: 8080
    resources:
      requests:
        cpu: 100m
        memory: 256Mi
      limits:
        cpu: 500m
        memory: 512Mi
```

**Requests** = guaranteed. Scheduler ensure node has this available.

**Limits** = max. Exceed CPU → throttle. Exceed memory → OOM kill.

Pod has unique IP in cluster CIDR. Pod die → new pod has different IP.

### 4.2. Deployment, ReplicaSet

Don't create Pod directly. Use **Deployment**:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: app
        image: myapp:1.0
```

Deployment creates **ReplicaSet** (ensure N replica). ReplicaSet creates Pod.

On update (new image):
- Deployment create new ReplicaSet with new image.
- Scale up new ReplicaSet gradually (surge), scale down old (unavailable).
- `maxSurge`, `maxUnavailable` config rollout pace.

Rolling update zero-downtime (if app support). Rollback via `kubectl rollout undo`.

### 4.3. Service

Pod IP ephemeral. Client can't hardcode. **Service** provide stable address.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  selector:
    app: myapp           # match Pod label
  ports:
  - port: 80
    targetPort: 8080
  type: ClusterIP          # internal, default
```

Service types:
- **ClusterIP**: virtual IP inside cluster. DNS resolve `myapp.default.svc.cluster.local` → Service IP → iptables/IPVS → pod IP.
- **NodePort**: expose on static port every node. `curl <any-node-ip>:30080`.
- **LoadBalancer**: cloud provider provision external LB. Cloud-specific.
- **ExternalName**: DNS CNAME.

kube-proxy setup iptables:
```
iptables -t nat -A KUBE-SERVICES -d <service-ip> -p tcp --dport 80 -j KUBE-SVC-XXX
iptables -t nat -A KUBE-SVC-XXX -j KUBE-SEP-AAA (random, 33%)  # pod 1
iptables -t nat -A KUBE-SVC-XXX -j KUBE-SEP-BBB (random, 33%)  # pod 2
iptables -t nat -A KUBE-SVC-XXX -j KUBE-SEP-CCC                # pod 3
```

Load balance via iptables random. IPVS mode (alternative) use kernel L4 LB — faster for large service.

### 4.4. Ingress

L7 routing (HTTP host/path) → Service. Service is L4; Ingress adds L7.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp
spec:
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: myapp
            port:
              number: 80
```

Ingress Controller (Nginx, Traefik, HAProxy) watch Ingress, configure itself. Cluster need Ingress Controller installed (not built-in).

### 4.5. ConfigMap và Secret

**ConfigMap**: config key-value. Mount as env var or file.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  DB_HOST: postgres
  LOG_LEVEL: info
```

In pod spec:
```yaml
envFrom:
- configMapRef:
    name: app-config
```

**Secret**: same but for sensitive data. Base64-encoded by default (NOT encryption — just obfuscation). For real encryption, use KMS, Sealed Secrets, External Secrets Operator.

### 4.6. StatefulSet

Deployment for stateless. **StatefulSet** for stateful:

- Stable network identity: `pod-0`, `pod-1`, `pod-2` (ordered, not random).
- Stable storage: each pod get own PersistentVolumeClaim.
- Ordered deployment/scale: pod-0 before pod-1 before pod-2.

Use case: Postgres, MongoDB, Kafka broker.

Debate: run stateful in K8s? Complex. Managed service often better unless cluster specialized.

### 4.7. PersistentVolume và PersistentVolumeClaim

**PersistentVolume (PV)**: actual storage (EBS, PD, NFS, Ceph). Cluster-scoped.

**PersistentVolumeClaim (PVC)**: pod request for storage. Namespace-scoped.

Dynamic provisioning: PVC ↔ StorageClass → cloud provider create PV. Auto.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 10Gi
  storageClassName: gp3
```

Pod mount PVC as volume.

### 4.8. Namespace

Logical isolation within cluster. Teams, environments.

Default: `default`, `kube-system`, `kube-public`, `kube-node-lease`.

RBAC, NetworkPolicy can scope to namespace.

Not hard isolation. Pod in different namespace still share kernel, network (unless NetworkPolicy restrict).

## 5. Scheduling

Scheduler assign pod to node. Considerations:

**Filtering** (which nodes qualify):
- Resource fit (CPU, memory request satisfiable).
- Node selector match.
- Affinity rules.
- Taints and tolerations.
- Volume attach-ability.

**Scoring** (rank qualified nodes):
- Balance resource.
- Least used.
- Image locality (node has image avoid pull).
- Topology spread.

Default scheduler fine for most. Custom scheduler for specialized (batch, ML).

### Affinity/Anti-affinity

"Place this pod near that pod":
```yaml
affinity:
  podAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchLabels:
          app: database
      topologyKey: kubernetes.io/hostname
```

"Avoid placing on same node":
```yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchLabels:
          app: myapp
      topologyKey: kubernetes.io/hostname
```

Spread replica across nodes for HA.

### Taints and tolerations

Node "taint" (avoid scheduling here) unless pod tolerates.

Use: dedicated nodes (GPU, high memory). Taint `gpu=true:NoSchedule`. Only pod with matching toleration schedule.

## 6. Probes

**Liveness probe**: is container alive? Fail → restart.

**Readiness probe**: ready to serve traffic? Fail → remove from Service endpoint, pod stay running.

**Startup probe**: for slow-start app. Disable liveness until startup succeed.

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  periodSeconds: 5
```

Configure properly avoid:
- Restart loop (liveness too strict).
- Serving traffic before ready (no readiness).
- Killed during GC pause (short liveness timeout + long GC).

## 7. HPA (Horizontal Pod Autoscaler)

Scale replica based on metric (CPU, memory, custom).

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

Custom metric: Kafka consumer lag, queue depth (via Prometheus Adapter, KEDA).

## 8. Operations

### 8.1. kubectl common

```bash
kubectl apply -f manifest.yaml
kubectl get pods
kubectl describe pod myapp-xxx
kubectl logs myapp-xxx
kubectl exec -it myapp-xxx -- bash
kubectl port-forward pod/myapp-xxx 8080:8080
kubectl rollout status deployment/myapp
kubectl rollout undo deployment/myapp
kubectl scale deployment/myapp --replicas=5
```

### 8.2. Helm

Package manager. Templatize YAML with values.
```bash
helm install myapp ./chart -f values.yaml
helm upgrade myapp ./chart -f values.yaml
helm rollback myapp
```

### 8.3. GitOps

Desired state in Git. Operator (ArgoCD, Flux) sync to cluster.

Benefit: audit (git log), rollback (git revert), review (PR).

Ngày nay standard for production K8s.

## 9. Kết nối với các phần khác

Khi đọc **Docker** (chương 31), Pod container = Docker container essentially. K8s orchestrate at cluster scale.

Khi đọc **Namespaces + cgroups** (chương 32), pod get dedicated namespace. Resource limit via cgroup. Kernel primitives.

Khi đọc **etcd** (mentioned here), Raft consensus. Distributed system core.

Khi đọc **Nginx** (chương 34), Nginx as Ingress Controller common choice. Or as in-cluster reverse proxy.

Khi đọc **Observability** (chương 38), Prometheus scrape pod metric. Grafana dashboard cluster state. Log aggregation via Fluent Bit DaemonSet.

---

Kubernetes is **complex** — deliberately so. Cloud-native abstraction. Learning curve steep.

But abstraction is right for problem. Declarative + self-healing + horizontal scale + rolling update — problems every ops team eventually have. K8s bakes solutions in.

Controversy: "is K8s overkill?" For 2-service app, yes. For 20+ service, distributed team, multi-env, maybe necessary. Evaluate honestly.

Managed K8s (EKS, GKE, AKS) remove control plane burden. Worker node management still yours. Platform-as-service (App Runner, Cloud Run) simpler for pure web service.

For infrastructure engineer, K8s is essential knowledge. Custom resource definition, operator, network policy, admission webhook — advanced chapters. This is entry point. Beyond: years of practice. But understand architecture = have map of territory before exploring.
