# 36 — Tại sao Distributed Systems khó

## 1. Bối cảnh lịch sử: một nửa thế kỷ của khó khăn

Năm 1975, Leslie Lamport — sẽ đoạt Turing Award năm 2013 — công bố paper "**Time, Clocks, and the Ordering of Events in a Distributed System**". Thông điệp: **trong hệ thống phân tán, không có đồng hồ toàn cục; không có "before" và "after" tuyệt đối**. Chỉ có causal order local.

Khởi đầu modern distributed systems theory. Lamport sau đó (1982) công bố "**The Byzantine Generals Problem**" — làm sao node đồng thuận khi một số node malicious. Năm 1998, Paxos — consensus algorithm quintessential. Năm 2000, Brewer đưa ra CAP conjecture (formal proof 2002 by Gilbert & Lynch).

Trong 50 năm nay, distributed systems khó. Không phải vì engineer dở. Vì **bản chất toán học**: có những kết quả impossible được prove — không workaround nào vượt được.

## 2. Vấn đề cốt lõi: partial failure và uncertainty

Single machine: process run or crash. Binary.

Distributed: node A send request to node B. B:
1. Không nhận (network drop).
2. Nhận, crash trước khi process.
3. Process complete, crash trước respond.
4. Respond, response drop.
5. Respond, delay — A đã timeout và retry.

A observe: timeout. A không biết which scenario. Cannot distinguish "B down" from "network slow".

This is **fundamental**. Not engineering failure. Physics.

**FLP Impossibility** (Fischer, Lynch, Paterson, 1985): in asynchronous network with even one crash failure, no deterministic algorithm can solve consensus. Theoretical proof.

In practice: we use **timeout + assumption network mostly reliable**. Not deterministic, but practical.

## 3. Core concepts

### 3.1. Two Generals Problem

Two armies on mountaintops. Must attack at same time to win. Messenger run through valley — can be captured.

General A send "attack at dawn". B receive. B send "confirmed". But did A receive confirmation? A must send "confirmed confirmation". But did B receive that?

**Infinite regress**. No protocol guarantees both agree in finite rounds with unreliable channel.

Implication: **no perfect agreement over unreliable network**. Ever.

Workaround:
- Idempotent ops (retry safe).
- Accept uncertainty, design for it.
- At-least-once delivery + dedup.

### 3.2. CAP theorem

**Eric Brewer, 2000**. **Gilbert & Lynch proof, 2002**.

In presence of network **P**artition, must choose **C**onsistency or **A**vailability.

- **CP**: reject request during partition. Consistency preserved. Available only when network healthy.
- **AP**: serve request during partition. May return stale data.

**No CA**: during partition, cannot be both. During no partition, both are trivial.

Real systems are **PACELC**: during Partition, choose A or C; Else (no partition), choose Latency or Consistency.

Examples:
- Postgres sync replication: CP. Write fail if replica unreachable.
- DynamoDB (default): AP. Stale read possible.
- Google Spanner: CP with very low partition rate (private fiber network).
- Cassandra tunable: per-request CL (consistency level).

### 3.3. Clocks

**Physical clocks lie**. NTP sync ±1-100ms accuracy. GPS ±1μs. Atomic ±ns.

Between machine: clock skew. Events across machine can have timestamps contradicting causal order.

**Logical clocks** (Lamport 1978):
- Increment counter on local event.
- Send counter with message.
- Receive: `my_counter = max(my_counter, received_counter) + 1`.
- If A HB B, then `A.counter < B.counter`.

Only partial order. Two events with same counter: concurrent (no causal relation).

**Vector clocks**: counter per node. Capture causality exactly.
```
Node A: [3, 0, 0]
Node B: [3, 2, 0]
Node C: [4, 2, 5]
```

If `A.vec ≤ B.vec` element-wise, A HB B. Otherwise concurrent.

**Hybrid logical clock (HLC)**: combine physical + logical. Start with physical time, break tie with logical counter. Close to real time but preserve causality.

**Google TrueTime** (Spanner): GPS + atomic clock. Report interval [earliest, latest] — uncertainty bound, typically <10ms. Commit wait: transaction wait out uncertainty before marking committed. **External consistency** (serializability across datacenter) achievable.

### 3.4. Consensus

Multiple node agree on single value.

**Paxos** (Lamport 1989, paper "Part-Time Parliament"):
- Phase 1 (prepare): proposer ask quorum, get promise not to accept smaller number.
- Phase 2 (accept): proposer propose value, quorum accept if no higher promise.
- Decided when majority accept.

Complex to implement correctly. Lamport himself admit obscure.

**Raft** (Ongaro, 2013): redesigned for understandability.
- **Leader election**: term-based. If leader timeout, follower candidate, request vote. Majority vote win.
- **Log replication**: leader append log, replicate to follower, commit when majority ack.
- **Safety**: never two leader in same term. Log election rule ensure no divergence.

Raft powers: etcd, CockroachDB, TiKV, Kafka KRaft, Consul.

**ZAB (ZooKeeper Atomic Broadcast)**: similar to Raft. ZooKeeper internal.

**Byzantine Fault Tolerance (BFT)**: tolerate malicious node, not just crash. Much harder — need 3f+1 node to tolerate f Byzantine faults. Used in blockchain (PBFT, Tendermint).

### 3.5. Replication strategy

**Primary-backup**: one primary accept write, replicate to backup. Simple. Primary single point of failure — require failover.

**Multi-primary (multi-master)**: write at any primary. Conflict possible → resolve (last-write-win, CRDT, app logic).

**Quorum**: N replica. Write W, read R. If W + R > N, read sees recent write.
- N=3, W=2, R=2: strong consistency for single key.
- N=3, W=1, R=1: eventually consistent, highest availability.

Dynamo, Cassandra use quorum.

### 3.6. Conflict resolution

Concurrent write to same key different node. Which wins?

**Last-Write-Wins (LWW)**: timestamp. Highest win. Simple. Data loss if clock skew.

**Vector clock + merge**: detect concurrent. Surface conflict to app or merge policy.

**CRDT (Conflict-free Replicated Data Type)**: data structure that merge deterministically.
- G-counter: only increment. Max of each node's counter.
- G-set: only add. Union.
- LWW-register: timestamped.
- OR-set: add/remove with unique tag.

Used: Redis CRDT (Redis Enterprise), Riak, collaborative editor (Automerge, Yjs).

**Operational Transform (OT)**: transform concurrent op to reconcile. Google Docs uses.

## 4. Common patterns

### 4.1. Idempotency

Every remote operation must be idempotent or have idempotency key.

```
PUT /api/orders/123 {...}   # idempotent by ID
POST /api/orders + Idempotency-Key: abc   # dedup by key
```

Database: `INSERT ... ON CONFLICT DO NOTHING`, or `UPDATE WHERE condition`.

### 4.2. Retry with backoff

Failure transient? Retry. But:
- Thundering herd: all client retry simultaneously → overload.
- Fix: exponential backoff + jitter.
```
delay = min(max_delay, base * 2^attempt) * (0.5 + random(0.5))
```

### 4.3. Circuit breaker

Prevent cascading failure. If dependency fail rate exceed threshold → "open circuit" — reject request immediately (don't wait timeout). After cooldown, "half-open" — allow few test. If succeed, "close" (normal).

Hystrix (Netflix, now maintenance), Resilience4j, Go circuit breaker libs.

### 4.4. Bulkhead

Isolate resource. Per-dependency thread pool, connection pool.

If database A slow, thread pool for A exhaust. But B's pool fine. B request still serve. Failure contained.

### 4.5. Saga pattern

Distributed transaction without 2PC. Chain of local transaction + compensation.

Order flow:
1. Reserve inventory. (if fail → stop)
2. Charge payment. (if fail → release inventory)
3. Create shipment. (if fail → refund + release)

Each step local transaction. Compensation undo previous step on failure.

Orchestration (central coordinator) vs choreography (event-driven) — pattern variation.

Eventual consistency. Not isolation guaranteed between concurrent saga.

### 4.6. Event sourcing + CQRS

State = projection of event log. Write: append event. Read: build projection.

Decouple write model from read model. Different store. Scale independent.

Complex: event schema evolution, projection rebuild, eventual consistency.

### 4.7. Leader election

Coordinator task (e.g., assign partition): one node lead.

Tool: etcd lease, ZooKeeper ephemeral node, Consul session, Redis SET NX with TTL.

Fence token: monotonic counter. Prevent split-brain where old leader still think itself leader.

### 4.8. Gossip protocol

Node randomly tell few peer about state. Over rounds, state propagate to all.

Scale to thousand node. Eventually consistent membership list.

Used by: Cassandra, Consul, Serf.

## 5. Real-world failures

### 5.1. GitHub 2018 outage

Cross-DC network partition. MySQL cluster split. Failover to backup site. Data inconsistency between site. Manual repair, 24+ hours.

Lesson: failover across DC hard. Plan chaos, test.

### 5.2. AWS S3 2017 outage

Typo in runbook removed more server than intended. Critical subsystem down. Recovery slow because hadn't boot from scratch in years — tooling didn't scale.

Lesson: regularly exercise recovery procedure. Boot from scratch test.

### 5.3. Cloudflare Regex 2019

Single bad regex in WAF deployed globally. Consume CPU, worker die. 30 minutes outage.

Lesson: gradual rollout. Test in staging at scale.

### 5.4. Facebook 2021 BGP

BGP config change withdraw Facebook prefix. Facebook disappeared from internet. Engineer couldn't access remote management (also on FB infra). Physical access to DC required.

Lesson: out-of-band management. Don't dog-food emergency access.

## 6. Distributed patterns in this book

- **Kafka replication** (chương 22): ISR-based, leader-follower. AP leaning.
- **Postgres replication** (chương 26): WAL shipping, sync or async.
- **Redis Sentinel** (chương 28): leader election for master promotion.
- **Redis Cluster**: hash slot, no cross-slot transaction.
- **Kubernetes etcd** (chương 33): Raft consensus. CP.
- **CDN** (chương 35): eventually consistent cache.
- **S3** (chương 30): strong consistency for single key, eventual for list.

Every piece touch distributed system concept.

## 7. Evaluating distributed system

Questions to ask when choosing/designing:

**Consistency model**: strong, sequential, causal, eventual? What does client see?

**Failure model**: crash only? Byzantine? Network partition? Slow node?

**Read/write pattern**: read-heavy, write-heavy, balanced? Access pattern?

**Scale dimension**: data size, request rate, geographic distribution?

**Latency budget**: p50, p99? Acceptable?

**Operational complexity**: team capacity? 24/7 on-call?

**Cost**: infrastructure, license, people?

Don't pick distributed tool for "future scale". Scale when need. Simple system run longer than expected.

## 8. Kết nối với các phần khác

Entire book is distributed systems in practice:

- **Fallacies** (chương 1): 8 lies. All concepts here address them.
- **Kafka** (chương 21-24): log-based replication at scale. Pragmatic CAP position.
- **Postgres** (chương 26-27): ACID single-node, CP in replication.
- **Redis cluster** (chương 28): sharded, AP.
- **Kubernetes** (chương 33): declarative orchestration. etcd Raft. Controller pattern.
- **CDN** (chương 35): geographic distribution, eventual consistency.

---

Distributed systems là **hard by nature, not by implementation**. Impossible result are real. Some problems inherently have no perfect solution.

Practical engineer learn to:
1. **Identify what consistency actually needed**. Not every service need strong consistency. Use eventually consistent where OK.
2. **Design for failure**. Components will fail. Plan for it.
3. **Use proven primitive**. Don't implement Paxos yourself. Use etcd, ZooKeeper.
4. **Test chaos**. Kill instance in production (Netflix Chaos Monkey). If can't survive, fix now before real failure.
5. **Monitor causal**. Correlate events across service. Distributed tracing (Jaeger, Zipkin).
6. **Plan for scale gradually**. Don't premature optimize. Identify bottleneck, fix.

Distributed systems = art + science. Science from 50 năm research. Art from experience, judgment, trade-off.

Reading list for deeper:
- **"Designing Data-Intensive Applications"** by Martin Kleppmann — textbook reference.
- **"Distributed Systems"** by van Steen & Tanenbaum — academic.
- **Jepsen analyses** — real system tested for failure mode. Eye-opening.
- **Papers**: Paxos Made Simple, Raft, Spanner, Dynamo, CAP.

Không có short-cut. Engineering distributed systems requires humility. Ta building system that lies to itself about time and agreement. Awareness of that is first step toward not being fooled by the illusion.
