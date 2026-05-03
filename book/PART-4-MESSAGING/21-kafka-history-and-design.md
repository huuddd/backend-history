# 21 — Kafka: Lịch sử và Thiết kế

## 1. Bối cảnh lịch sử: LinkedIn 2010

Năm 2010, LinkedIn có 150 triệu user, 500+ engineer, và một data integration nightmare. Mỗi service tạo dữ liệu (user activity, profile update, connection) cần chảy đến: **Oracle** (source of truth), **Hadoop** (batch analytics), **Voldemort** (key-value store cũ), **Elasticsearch** (search), **data warehouse** (BI). N service × M destination = N×M integration, mỗi cái custom code, mỗi cái có bug riêng, mỗi upgrade là coordinated nightmare.

Existing message queues không đáp ứng được: throughput chỉ 10K msg/sec, không retention, không replay, design cho transactional task không cho bulk data pipeline.

Jay Kreps, Neha Narkhede, Jun Rao đề xuất rewrite từ đầu. Core insight: **database transaction log là abstraction đúng cho data integration**. Log là:
- Append-only (immutable, simple).
- Ordered (replay deterministic).
- Persistent (replay-able).
- Decoupled from consumers (anyone can read).

Nếu mọi service write event vào một log chung, và mọi downstream system consume từ log đó, N+M integration thay vì N×M. Log là "data backbone" của công ty.

Họ đặt tên **Kafka** theo tác giả Franz Kafka — Kreps đùa "it was a system optimized for writing, and I liked Franz Kafka's writing". Name stuck.

Kafka open-source 2011. Apache top-level project 2012. Năm 2014, Kreps cùng đồng đội rời LinkedIn lập **Confluent** — commercial Kafka company. Đến 2024, Confluent public, Kafka chạy trên mọi cloud provider, thống trị event streaming. LinkedIn integration hell dẫn đến một trong những công nghệ infrastructure quan trọng nhất thập kỷ.

## 2. Vấn đề cốt lõi: log là abstraction trung tâm

Jay Kreps viết bài nổi tiếng "**The Log: What every software engineer should know about real-time data's unifying abstraction**" (2013). Thesis: **database transaction log** không chỉ là implementation detail; nó là abstraction cơ bản của distributed system.

Tại sao log là central:

**Database replication**: master-slave là log shipping. Master ghi log, slave apply log. Postgres WAL, MySQL binlog, MongoDB oplog — tất cả là log.

**Event sourcing**: state là projection của log. Replay log = reconstruct state. CQRS = command append log, query project log.

**Consensus**: Raft, Paxos — đồng thuận về log order. Distributed log là building block của distributed agreement.

**CDC (Change Data Capture)**: extract log của DB → feed downstream. Debezium, Maxwell — tất cả read binlog.

Nếu log là central everywhere, tại sao không build một **platform** cho log? Kafka là đáp án.

## 3. Cơ chế thiết kế

### 3.1. Topic và partition

**Topic** là logical log. Ví dụ `user-events`, `orders`, `page-views`.

**Partition** là physical log. Topic chia thành N partition. Mỗi partition là một file trên disk (thực tế: nhiều segment file).

```
Topic: user-events (4 partitions)
├── partition-0: [offset 0, 1, 2, 3, ...]
├── partition-1: [offset 0, 1, 2, ...]
├── partition-2: [offset 0, 1, ...]
└── partition-3: [offset 0, 1, 2, 3, 4, ...]
```

Partition:
- **Append-only**: producer append to tail.
- **Ordered**: offset monotonic increasing in partition.
- **Independent**: no ordering between partitions.
- **Unit of parallelism**: one consumer at a time per partition (within group).

Producer chọn partition:
- By key hash: `partition = hash(key) mod N`. Same key → same partition → ordered for key.
- Round-robin: distribute evenly, no ordering.
- Custom partitioner: business logic.

### 3.2. Broker, controller, ZooKeeper/KRaft

**Broker**: server Kafka. Store partition. Serve read/write.

**Cluster**: nhiều broker. Partition replicated across broker for HA.

**Controller**: one broker designated controller. Manages partition assignment, leader election when broker fail.

**Metadata coordinator**:
- **ZooKeeper** (Kafka 0.x - 2.x): external ZK cluster. Broker register, controller elect via ZK ephemeral node.
- **KRaft** (Kafka 2.8+ preview, 3.3+ production): Kafka tự implement Raft for metadata. No external ZooKeeper. Simpler operation.

KRaft transition là major architectural shift. ZooKeeper dependency was operational pain point. KRaft simplify deploy: one system to run, not two.

### 3.3. Replication và ISR

Partition có **replication factor** (thường 3). Một replica là **leader**, rest là **follower**. Producer/consumer chỉ talk to leader. Follower replicate từ leader passive.

**ISR (In-Sync Replica)**: set of replica đang "caught up" với leader (không lag quá `replica.lag.time.max.ms`, default 30s).

Producer `acks`:
- `acks=0`: producer không chờ broker ack. Fastest. Loss possible.
- `acks=1`: leader write, ack. Loss if leader fail before replicate.
- `acks=all` (hoặc `-1`): leader chờ ISR full write, rồi ack. Durable. Slowest.

`min.insync.replicas=2` + `acks=all`: message durable trên 2+ replica trước ack. Standard for durability-critical topic.

**Unclean leader election**: nếu ISR rỗng (all out-of-sync), có elect một non-ISR replica làm leader không? Default `unclean.leader.election.enable=false` — prefer unavailable over data loss. Some shop enable cho higher availability tại cost potential small data loss.

### 3.4. Consumer group

**Consumer group** là set of consumer cùng subscribe topic. Kafka distribute partition giữa consumer trong group — mỗi partition assigned to **exactly one consumer** trong group.

```
Topic: user-events (4 partitions)
Consumer group "analytics": [consumer-A, consumer-B]

Assignment:
  partition-0, partition-1 → consumer-A
  partition-2, partition-3 → consumer-B
```

Add more consumer → rebalance → redistribute.

N consumer > N partition → extra consumer idle. Partition count upper bound cho parallelism.

**Consumer group coordinator**: one broker manage group. Consumer heartbeat. If heartbeat timeout, trigger rebalance.

**Rebalance** là expensive — pause processing, redistribute partition, resume. Multi-second pause typical. New rebalance protocol (KIP-429 "Cooperative Rebalance") incremental — không pause all, chỉ move affected partition.

### 3.5. Offset và commit

Consumer maintain **offset** — next message to read per partition.

Offset stored in `__consumer_offsets` topic (internal Kafka topic). Consumer periodically commit offset — checkpoint progress.

Commit strategies:
- **Auto-commit** (default every 5s): convenient, but risk of loss/duplicate. Consumer process message, before commit crash → reprocess same message.
- **Manual commit after process**: explicit control. `consumer.commitSync()` after process. At-least-once guaranteed. Duplicate possible if crash between process and commit.
- **Commit per message**: too slow (RPC per message).
- **Batch commit**: process N messages, commit once. Balance.

Trade-off: manual commit complexity vs correctness. Production usually manual.

### 3.6. Retention và compaction

**Time-based retention**: delete segment older than `retention.ms` (default 7 days). Simple.

**Size-based retention**: keep latest `retention.bytes`. Prevent disk fill.

**Log compaction**: for "latest-value-per-key" semantics. Compaction merge, keep latest value per key. Useful for event sourcing, CDC.

```
Before compact:
[user1:"A"][user2:"X"][user1:"B"][user2:"Y"][user1:"C"]

After compact:
[user2:"Y"][user1:"C"]  // chỉ giữ latest per key
```

Topic `__consumer_offsets` dùng compaction — chỉ cần latest offset per (group, partition).

## 4. Các quyết định thiết kế quan trọng

### 4.1. Dumb broker, smart client

Kafka broker chỉ:
- Accept append.
- Store segment.
- Serve segment (by offset).
- Replicate.
- Elect leader.

Consumer logic (group coordination, offset management, rebalance) — **all in client library**. Broker chỉ participate via coordinator protocol.

Kết quả: broker C++/Scala codebase clean, focused. Client library phức tạp (Java, librdkafka cho C/Go/Python).

Benefit: scale broker horizontally. No per-connection state broker need maintain beyond fd.

Trade-off: client library challenging implement. Kafka official Java client 100K+ LOC. librdkafka multi-language support via C lib. Production code need robust client.

### 4.2. Log-centric, not queue-centric

RabbitMQ: message delete on ack. Queue is buffer.

Kafka: message persist (retention). Queue semantics emulated via consumer group.

Implication:
- **Multiple independent consumer** free — no cost. New consumer group read from beginning.
- **Replay** first-class: new version of service read old data, rebuild state.
- **Retention** limit storage, not behavior.

Downside: individual message retry awkward. Consumer process message 100 → fail. Can't "retry this one". Must seek back to offset 100, replay from there (affect all messages ≥ 100).

Workaround: retry topic pattern. Failed message → send to `retry-5-min` topic. Delayed consumer process later. Multiple level: `retry-1-min`, `retry-5-min`, `retry-30-min`, `dead-letter`.

### 4.3. Ordering only within partition

Strict global order require single partition = single consumer = no parallelism. Kafka explicit: **order per partition, not per topic**.

Partition by key → order per key preserved. E.g., partition by `user_id` → events cho 1 user ordered.

Cross-key ordering: impossible without external coordination. Accept weaker guarantee, redesign to not need cross-key order.

### 4.4. Zero-copy và batching — throughput driver

Kafka broker dùng `sendfile(2)` syscall: read segment file → socket to consumer, **không copy through userspace**. Data stay in kernel page cache.

Batch: producer không gửi từng message; accumulate vào batch, send batched. `linger.ms` delay send to batch more. `batch.size` max batch. Compress batch (snappy, lz4, zstd) — compression ratio 3-10x typical.

Consumer fetch: request batch of messages in one RPC. Up to `fetch.max.bytes`.

Result: Kafka throughput ~1M msg/sec per broker, with commodity hardware. Economics: disk sequential write ~500MB/s — Kafka exploit fully.

### 4.5. Exactly-Once Semantics (EoS)

Kafka EoS via:
- **Idempotent producer**: each producer has unique ID, each message has sequence number. Broker dedup on retry.
- **Transactional producer**: `beginTransaction` / `sendOffsetsToTransaction` / `commitTransaction`. Atomic multi-partition/multi-topic write.
- **Transactional consumer**: `isolation.level=read_committed` — consumer skip uncommitted message.

EoS within Kafka: exactly-once write. Within Kafka Streams job: exactly-once processing (input offset commit + output write atomic).

Cross-system EoS: still need idempotent consumer. Kafka → external DB, DB must dedup.

Cost: EoS ~30% throughput reduction. Enable if business require. Default: at-least-once + idempotent consumer, simpler.

## 5. Entry point: một topic, một partition, đời sống một message

Producer sendmessage `order-placed`:

1. Producer serialize message (Avro/JSON/Protobuf → bytes).
2. Producer compute partition: `hash(order_id) % num_partitions`.
3. Append to batch for that partition.
4. When batch full or linger timeout, producer send RPC to **leader broker** of partition.
5. Leader broker:
   - Append batch to segment file (`/data/kafka/order-placed-3/0000...00.log`). Sequential disk write.
   - Update index file (offset → byte position).
   - If `acks=all`, wait ISR replicas fetch this batch.
6. ISR followers pull batch from leader, write local segment, send ACK.
7. Leader mark batch committed, ACK producer.

Consumer poll:

1. Consumer in group `order-processor`. Coordinator assign partition-3 to this consumer.
2. Consumer request from leader broker: "send messages in partition-3 from offset 12345".
3. Broker `sendfile` segment bytes from offset 12345 → socket. Batch of messages.
4. Consumer deserialize, invoke handler.
5. After processing batch, `consumer.commitAsync()` → write to `__consumer_offsets` topic: (group, partition-3) = offset 12400.

Time: producer to consumer end-to-end ~5-50ms typical (batch linger + replication + fetch). Throughput: million msg/sec per broker.

Crash recovery:
- **Broker crash**: controller detect, elect new leader from ISR. Consumer reconnect to new leader, continue from last committed offset.
- **Consumer crash**: coordinator timeout, rebalance. Other consumer in group take over partition-3, resume from committed offset — process again any uncommitted.

## 6. Kết nối với các phần khác

Khi đọc **Kafka Internals** (chương 22), bạn sẽ xuống file system level: segment, index, memory-mapped file. Chính xác bytes move trên disk.

Khi đọc **Kafka Producer/Consumer** (chương 23), API sử dụng Java và Go — practical pattern producer idempotency, consumer group management.

Khi đọc **Kafka Streams** (chương 24), stream processing app atop Kafka. Aggregation, join, windowing — stateful processing với changelog topic cho fault tolerance.

Khi đọc **Distributed Systems** (chương 36), Kafka là ví dụ concrete của leader-follower replication, CAP trade-off (partition tolerance + availability), Raft consensus (KRaft).

Khi đọc **Postgres WAL** (chương 26), WAL là in-database cousin của Kafka. Same idea — append-only log for durability + replication. Different scope (single DB vs distributed).

---

Kafka không phải "better message queue". Kafka là realization rằng **log là central abstraction**, và khi bạn treat log as first-class citizen, properties emergent: replay, multi-consumer, decouple in time, event sourcing, CDC.

Operational reality: Kafka không đơn giản. Tune broker, manage ZooKeeper/KRaft, design partition count, handle rebalance, monitor lag, ensure ISR healthy. Dev team cần người chuyên. Managed service (Confluent Cloud, AWS MSK) giảm burden — với cost.

Nếu throughput requirement < 10K msg/s, bạn có thể không cần Kafka. RabbitMQ simpler. Redis Streams maybe. NATS lightweight.

Nhưng nếu bạn build event-driven architecture từ đầu, Kafka là default vì:
- Ecosystem (Kafka Connect, Streams, Schema Registry).
- Battle-tested ở scale Google-LinkedIn-Netflix.
- Concept (partition log) well-understood industrial-wide.

Boring winner. Kafka earned that status over 13 năm production.
