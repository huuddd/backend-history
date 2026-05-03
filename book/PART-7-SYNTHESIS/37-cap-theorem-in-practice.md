# 37 — CAP Theorem trong thực tế

## 1. Bối cảnh: một slide thay đổi ngành

Năm 2000, tại Symposium on Principles of Distributed Computing, Eric Brewer — giáo sư Berkeley, sau này VP Google Infrastructure — đưa ra keynote "**Towards Robust Distributed Systems**". Trong đó một slide với ba chữ: **Consistency, Availability, Partition tolerance**. Claim: chọn hai trong ba.

Năm 2002, Seth Gilbert và Nancy Lynch tại MIT formalize và prove. "**Brewer's conjecture and the feasibility of consistent, available, partition-tolerant web services**". CAP conjecture trở thành CAP theorem.

CAP trở thành **most-misunderstood result** trong distributed systems. Mọi blog từ 2005 đến 2015 "NoSQL chose AP". Reality: nuanced hơn nhiều.

Năm 2012, Brewer tự viết "**CAP Twelve Years Later: How the 'Rules' Have Changed**" clarify misconception. Thông điệp:
1. Partition rare (inside data center). Không luôn trade-off.
2. CAP áp dụng tại **moment of partition**. Lúc không partition, both C và A possible.
3. Consistency **spectrum**, không binary.
4. Thực tế: systems trade off **latency** for consistency often more than availability.

Năm 2015, Abadi đưa ra **PACELC**: during Partition, choose A or C; Else (no partition), choose L (latency) or C (consistency). More accurate.

## 2. Ba cuộc chiến

### 2.1. C — Consistency

**Trong CAP**: linearizable — mọi operation appear as single atomic event at single point in time. Global order.

Not same as ACID's C. Different concept.

Spectrum của consistency:
- **Linearizable**: strictest. Feel like single copy. Any read see most recent committed write.
- **Sequential**: all node see same order. Write's "real time" not guaranteed.
- **Causal**: if A happens before B, all see A before B. Concurrent events may differ.
- **Read-your-writes**: user see own writes immediately.
- **Monotonic read**: if user read X, subsequent read X' satisfies X' ≥ X (no "going back").
- **Eventual**: eventually all replicas converge (no bound).

Weakest: eventual. Strongest: linearizable. Strength decrease → implementation cheaper, latency lower.

### 2.2. A — Availability

Every request get response (non-error).

Real production: "high availability" — 99.9%, 99.99%, etc. Not absolute.

Availability SLA:
- 99.9% (3 nines) = 8.76 hour/year downtime.
- 99.99% (4 nines) = 52.56 min/year.
- 99.999% (5 nines) = 5.26 min/year.
- 99.9999% (6 nines) = 31.5 sec/year.

Each extra nine cost 10× infrastructure (typical).

### 2.3. P — Partition tolerance

Network partition: node group unable communicate with other group.

Partition tolerant: system continue operating (possibly degraded).

**Partition is given**. Cannot choose "no partition" in real network. So effective choice is C vs A **during** partition.

## 3. CAP applied — choose wisely

### 3.1. CP systems

Prioritize C. During partition, reject write (or all operation) to preserve consistency.

Examples:
- **etcd** (Raft): majority quorum. Minority partition unavailable. Consistent read always.
- **ZooKeeper**: similar.
- **HBase**: region server own region. Failed region server → region unavailable until reassigned.
- **MongoDB** (default): primary accept write. Partition away from primary → read-only until failover.
- **Postgres sync replication**: commit wait replica. Replica unreachable → commit stuck.

Use case: configuration store (etcd), coordination (ZooKeeper), leader election. Unavailable brief OK; wrong data unacceptable.

### 3.2. AP systems

Prioritize A. During partition, serve request (maybe stale).

Examples:
- **DynamoDB** (default): eventually consistent read. Strong read option available.
- **Cassandra**: tunable per-request consistency. AP bias.
- **Couchbase**: async replication.
- **Redis async replication**: primary write, replica async.
- **S3**: eventually consistent list (until 2020 update).

Use case: shopping cart, social feed, metrics. Stale OK, unavailable = lost user/revenue.

### 3.3. "CA" — myth

In real network, partition happen. No CA system without partition tolerance.

Some argue single-node DB = CA (no partition possible within single node). Technical correct but uninteresting for distributed context.

### 3.4. Spanner — break the rule?

Google Spanner: strongly consistent, highly available, globally distributed.

Trick: **TrueTime** (GPS + atomic clock) narrow uncertainty window to ~10ms. Private fiber network massively reduce partition rate.

Spanner is CP technically. But partition rare enough that availability in practice > 99.999%.

Cost: special hardware (atomic clock, GPS), Google-owned network. Not replicable by every company. Cloud Spanner expensive.

Lesson: **reduce partition rate** often better than picking CAP corner. Invest infrastructure. Accept cost.

## 4. PACELC — the fuller picture

Beyond partition, always trade:
- **Strong consistency**: coordination (every write quorum). Higher latency.
- **Weak consistency**: local write, async propagate. Lower latency.

No partition doesn't mean no trade-off.

```
PAC (during Partition, Availability or Consistency)
ELC (Else, Latency or Consistency)
```

Systems classified:
- Dynamo: PA/EL. Prefer A during partition, latency during normal.
- Cassandra (default): PA/EL.
- BigTable: PC/EC. Consistency always priority.
- MySQL async replication: PA/EL. Replica can serve stale.
- MySQL sync: PC/EC.

### 4.1. Per-operation choice

Modern systems let client choose per request:

Cassandra consistency levels:
- `ONE`: read from one replica. Fast, may be stale.
- `QUORUM`: majority. Balance.
- `ALL`: every replica. Strongest, slowest.

DynamoDB:
- `ConsistentRead: false`: eventually consistent read. Cheap (1 RCU half), fast.
- `ConsistentRead: true`: strongly consistent. Expensive (1 RCU full), slightly slower.

Right tool per call.

### 4.2. Hybrid approach

Mixed within one system:
- Payment processing → strong consistency.
- Like counter → eventual consistency.
- User profile → session-level read-your-write.

Don't force one model. Different operation different need.

## 5. Real-world case studies

### 5.1. Shopping cart — AP choice

Amazon famously designed Dynamo for shopping cart. AP.

Scenario: user add item, network partition. User still browse, add more. Partition heal. Two version of cart merge.

Resolution: union merge (add-set CRDT). Better to keep extra item than lose.

Lost sale is worse than duplicate item user can remove.

### 5.2. Banking — CP choice

Transfer $100 from A to B. Balance must not go negative.

Cannot tolerate AP: concurrent partition-side transfer could both succeed → overdraft.

Strict C required. Accept unavailable during partition.

Real banking: most systems CP. Transactions queued when unavailable, process when restored. User see "pending" status.

### 5.3. Social feed — eventual

Facebook timeline, Twitter feed. AP.

User see slightly stale post OK. Friend tweet 5 sec ago not shown immediately? Fine.

Scale requirement (billions read/sec) prohibit strong consistency. Architecture: fanout-on-write → eventual consistency across data center.

### 5.4. Session store — PA/EL

User login, session token. Hit any replica, get cached session.

If eventually consistent: user login, load-balanced to replica without propagated session → "logged out" false.

Mitigation: sticky session (user always to same node) or sync write (but latency).

Redis with cross-DC replication: typical challenge. Resolve by routing user to home region.

### 5.5. Configuration — PC/EC

etcd, ZooKeeper, Consul. Config critical for cluster operation.

Stale config could cause split brain, double-provision. CP is right.

Unavailable during partition → infrastructure can't change. Acceptable for window.

## 6. Measuring consistency

**Linearizability testing**: Jepsen framework. Simulate partition, inject, record ops, verify serialization exist.

Kyle Kingsbury's Jepsen blog famous for exposing consistency bug in DB. MongoDB, Cassandra, Elasticsearch, Redis Cluster — all have Jepsen-found issue over years.

Verdict: **many "consistent" DB have subtle bug under network stress**. Consistency claim vs practice differ.

Modern: many DB use Jepsen test themselves (CockroachDB, YugabyteDB, FoundationDB). Published report.

## 7. Strategic implication

Choose stack based on **most critical operation**:

**Always consistent**:
- Leader election for orchestrator: etcd, ZooKeeper.
- Payment: relational DB with strong transaction.
- Financial reporting: ACID DB.

**Acceptable eventual**:
- Product catalog read: cache, eventually consistent.
- Analytics data: warehouse lag minutes-hours OK.
- Recommendation: stale OK.
- CDN edge cache.

**Latency-critical**:
- Authentication token validation: strong read, but cached with TTL.
- Real-time bidding (ad): sub-100ms. Eventual consistency acceptable.

Mixed architecture normal. Multi-tier data layer with different consistency per tier.

## 8. CAP in design review

When reviewing architecture:

1. Does this service need strong consistency? Why?
2. What happen during partition? Graceful degradation plan?
3. Is eventual consistency window acceptable? Upper bound?
4. If AP, conflict resolution strategy?
5. If CP, failover mechanism? Max downtime during election?
6. Per-operation consistency choice available to client?

These questions catch most distributed bug early.

## 9. Beyond CAP — modern view

CAP is simplification. Real systems more nuanced:

**Consistency model** per operation.
**Availability level** per API.
**Latency budget** per request.
**Durability guarantee** per data type.

Modern DB offer matrix of option. Spanner: globally distributed, strong consistency, <10ms commit — previously impossible combination achieved via hardware + network investment.

FoundationDB: ACID transactional KV over distributed. Apple uses for iCloud.

CockroachDB: PostgreSQL-compatible, distributed, serializable. Spanner-inspired without Google hardware.

Limit shifting. But fundamental trade-off remain: **coordination is expensive** and **network is unreliable**. Hardware advance reduce but not eliminate.

## 10. Kết nối với các phần khác

Khi đọc **Distributed Systems** (chương 36), concepts apply here. CAP is one lens.

Khi đọc **Postgres** (chương 26-27), single-node strong C + A. Distributed setup: sync = CP, async = AP-ish.

Khi đọc **Redis** (chương 28-29), cluster is AP-ish. Raft variant in Redis consensus work.

Khi đọc **Kafka** (chương 21-22), AP-ish. ISR-based replication. `min.insync.replicas` tune.

Khi đọc **Kubernetes** (chương 33), etcd CP. Config agreement critical. Cluster network fast, partition rare.

---

CAP theorem là simple statement of deep truth: **distributed coordination has cost**. Cannot be wished away.

Engineer must:
1. **Know where in spectrum** each component sit.
2. **Match consistency model** to business requirement.
3. **Communicate trade-off** to stakeholder.

Too often: PM hear "eventual consistency" and think "bug". Communication fail.

Frame: "**Within 5 seconds, all users see consistent view.**" Concrete. Business understand. Acceptable typically.

Or: "**To ensure consistency during network issue, we reject 0.01% request briefly.**" Concrete. Business compare to loss of incorrect data.

CAP không phải excuse cho bug. Là honest description of engineering trade-off. Embrace it. Design explicit. Test for it. Document it. Users of your system deserve to know what they get.

A decade of misunderstanding of CAP made ngành suffer. Next decade, may we understand — and build — better.
