# 22 — Kafka Internals

## 1. Bối cảnh: từ abstraction xuống byte

Chương trước nhìn Kafka từ architecture. Chương này xuống sâu: **chính xác bytes move thế nào trên disk, trong memory, qua socket**. Hiểu layer này giúp tune đúng khi throughput không đạt kỳ vọng, hoặc khi disk space hết bí hiểm.

Kafka design là tribute cho Linux kernel. Tác giả hiểu rằng đĩa sequential read/write gần bandwidth memory, và kernel page cache + sendfile xử lý công việc tốt hơn bất kỳ application cache nào. Kafka embrace thay vì fight OS — đây là lý do throughput khủng khiếp.

## 2. Vấn đề cốt lõi: disk không phải chậm, random access mới chậm

Common wisdom: "disk slow, in-memory fast". Correct for random I/O. **Sequential disk I/O thì nhanh bất ngờ**:

- SSD NVMe random 4KB read: ~100μs, ~100K IOPS.
- SSD NVMe sequential read: ~3GB/s.
- HDD random seek: ~10ms, ~100 IOPS.
- HDD sequential: ~100-200MB/s (nếu không seek).

Ratio: sequential / random = 1000× cho HDD, 30× cho SSD. Kafka optimization: **only sequential I/O**.

Consequence: Kafka write throughput limited by disk bandwidth, không phải IOPS. Với SATA SSD (500MB/s write), Kafka broker có thể sustain 500MB/s write, ~500K msg/s cho 1KB message. NVMe nâng lên vài GB/s.

So với database (random I/O nhiều cho B-tree update): database max ~10-50K TPS. Kafka 10-100× faster, **because append-only**.

## 3. Cơ chế

### 3.1. Log segment — file layout

Mỗi partition trên disk:
```
/kafka-logs/my-topic-0/
├── 00000000000000000000.log       ← data, first segment
├── 00000000000000000000.index     ← offset → byte position
├── 00000000000000000000.timeindex ← timestamp → offset
├── 00000000000003500000.log       ← second segment
├── 00000000000003500000.index
├── 00000000000003500000.timeindex
├── leader-epoch-checkpoint
└── partition.metadata
```

**Segment**: file chunk (default 1GB). Name = starting offset. Append to active segment. When full, close, start new.

**.log** file: raw batch of messages. Format:
```
Batch header (61 bytes):
  baseOffset, batchLength, partitionLeaderEpoch, magic,
  crc, attributes (compression, timestamp type),
  lastOffsetDelta, baseTimestamp, maxTimestamp,
  producerId, producerEpoch, baseSequence, recordCount
Records:
  length (varint)
  attributes, timestampDelta, offsetDelta,
  keyLen, key, valueLen, value, headerCount, headers
```

Record compressed as batch — compressed together, so inter-record redundancy exploited. Snappy/lz4/zstd algorithm. Compression ratio 3-10× for typical JSON/Avro payload.

**.index** file: sparse index. Not every offset indexed; every N-th (default ~4KB data). `lookup(offset)` → binary search index → byte position in .log → scan forward to exact offset.

Sparse index save memory (full index for billions of offset would be GB). Trade-off: small scan for lookup.

**.timeindex** file: timestamp → offset mapping. Enable consumer seek by time (`consumer.offsetsForTimes`).

### 3.2. Writing: producer request

Producer batch arrive at broker:

1. Broker parse request, validate (auth, quota).
2. Append batch bytes directly to active .log file. One syscall (`write()` or `pwrite()`).
3. If byte exceeds segment size, close segment, create new.
4. Update .index và .timeindex (add sparse entry if needed).
5. **fsync not called** by default. OS page cache hold. Kernel flush lazy (every ~5s, or on `fsync`).

Wait — if fsync not called, isn't data lost on crash?

Yes, from single broker perspective. **Kafka rely on replication for durability**, not local fsync:
- `acks=all` + `min.insync.replicas=2`: data written to page cache of 2+ broker before ack. If 1 broker crash, 1+ other has data.
- Very unlikely 2+ broker crash simultaneously losing same uncommitted bytes.

Trade-off: fsync per write → 100-1000× slower write. Replication cheaper than fsync.

`log.flush.interval.messages` or `log.flush.interval.ms` force fsync — but usually disable in production, rely on replication.

### 3.3. Reading: consumer fetch

Consumer request `fetch(topic, partition, offset, maxBytes)`:

1. Broker lookup `.index` để tìm byte position.
2. Broker use `sendfile(2)` syscall:
```c
sendfile(socket_fd, log_fd, &position, maxBytes);
```
Kernel:
- Read page from page cache (or disk if cold).
- DMA to NIC.
- **No copy to userspace**. Kafka broker never see bytes.

3. Client receive batch. Decompress, deserialize, pass to handler.

Throughput consequence: broker CPU low. Network + disk are bottleneck.

Page cache: Linux cache disk page in RAM (unused RAM = cache). Recent data read from cache, not disk. Consumer "tail" (reading latest offset, stay near write) hit cache 100%. Historical scan (replay old data) miss cache → disk read.

Broker RAM size matter: more RAM → more page cache → better hit rate. Kafka recommend `total RAM = 32-64GB+`, JVM heap 6GB only — rest for OS page cache. **Don't over-allocate JVM heap**.

### 3.4. Replication protocol

Leader append batch. Follower fetch from leader to replicate.

Follower is **like a consumer**, polling leader:
1. Follower send `FetchRequest(topic, partition, fetchOffset=high-watermark, maxBytes)`.
2. Leader respond with batch.
3. Follower append to local log, update high-watermark.
4. Follower ACK high-watermark to leader in next fetch.
5. Leader update its view of follower's offset.

**High-watermark (HW)**: max offset replicated to all ISR. Consumer only see messages ≤ HW (prevent read "uncommitted" that might lose if leader fail).

**Log End Offset (LEO)**: max offset appended (may exceed HW if follower not caught up).

When leader fail, new leader from ISR. New leader has data up to old HW. Uncommitted tail (HW < offset ≤ LEO) may be lost — acceptable since consumer didn't see.

### 3.5. Controller và metadata

**Controller** là broker designated leader of leaders. Responsible:
- Detect broker failure (via ZooKeeper session or KRaft).
- Elect new partition leader from ISR.
- Communicate new leader to all broker.
- Maintain metadata (which broker own which partition leader).

In ZooKeeper era, controller elect via ZK ephemeral node (whoever first create `/controller` node wins).

In KRaft era, controller is dedicated quorum of 3 or 5 node running Raft. Metadata stored in Kafka log itself (`__cluster_metadata` topic). Metadata change propagate as Kafka message.

KRaft benefit:
- No ZK dependency (one system to run).
- Faster failover (Raft consensus millisecond).
- Scale to millions of partition (ZK ~200K limit).

### 3.6. Consumer group protocol

Consumer join group:
1. Consumer send `JoinGroupRequest` to coordinator (broker hosting group's offsets).
2. Coordinator collect all members in group, select one as **group leader**.
3. Leader execute **assignment strategy** (Range, RoundRobin, Sticky, Cooperative Sticky) — decide which consumer gets which partition.
4. Leader send assignment via `SyncGroupRequest`.
5. Each consumer receive its partition list via `SyncGroupResponse`.
6. Consumers start fetching assigned partitions.

Heartbeat:
- Consumer send `Heartbeat` every `heartbeat.interval.ms` (default 3s).
- Coordinator detect miss heartbeat after `session.timeout.ms` (default 10s).
- Trigger rebalance.

Also `max.poll.interval.ms` (default 5 min): if consumer not call `poll()` for this long, considered dead. This catch consumer livelock (processing single message too long) — rebalance trigger.

**Rebalance cost**: "stop the world" — all consumer in group pause, coordinator redistribute, all resume. Multi-second.

**Incremental Cooperative Rebalance** (KIP-429): don't pause all; only affected partition move. Minimize disruption.

### 3.7. Transactional producer

Exactly-once via transaction:
1. Producer `initTransactions()` — get PID (producer ID) and epoch from coordinator.
2. Producer `beginTransaction()` — start transaction.
3. Producer send messages (to one or more partition). Batch tagged with PID + transaction ID.
4. Producer `commitTransaction()` — coordinator write "commit marker" in every affected partition.
5. Consumer with `isolation.level=read_committed` skip uncommitted messages.

Control message (commit/abort marker) written to partition as special message. Consumer filter them out.

Cross-partition atomicity: coordinator 2PC-like ensure all marker written before confirming to producer.

EoS use case: Kafka Streams processing. Read from input topic, write to output topic, commit input offset — all atomic. Crash mid-process → nothing persisted, replay from last offset.

## 4. Trade-off và quyết định thiết kế

### 4.1. No fsync — controversial but practical

Kafka's default "no fsync" is well-known. Trade:
- Pro: 1000× faster write, page cache efficient.
- Con: single broker crash = lose uncommitted page cache (seconds of data).

Mitigation: replication. Durability via ISR, not local disk.

Challenge: if entire datacenter loses power, page cache of all replica lost → data loss possible. Mitigate via cross-DC replication (MirrorMaker 2) + battery-backed storage + UPS.

### 4.2. Partition count — scale unit

Partition count decide:
- Max parallelism (1 consumer per partition in group).
- Broker storage (large partition count → many small segment).
- Rebalance time (more partition → more metadata to distribute).
- Replication overhead (each partition replicated).

Rule thumb: 10-100 partition per topic initially. Scale up if consumer lag persistent. Hard to reduce later (redistribute data).

Max partition per cluster: KRaft supports millions (up from ZK's ~200K). Realistic: few 10K per cluster healthy.

### 4.3. Message size

Default `message.max.bytes` = 1MB. Larger requires tuning across producer, broker, consumer.

Kafka not designed for huge message (GB blob). Pattern: store blob in S3, Kafka carry pointer + metadata.

### 4.4. Retention vs disk

`log.retention.hours=168` (7 days). Disk fill if incoming rate × 7 days > disk size.

Tiered storage (Kafka 3.6+, KIP-405): old segment offload to S3/object storage. Broker disk keep hot, S3 keep cold. Transparent to consumer.

Huge cost saving. Unlimited retention possible.

## 5. Entry point: debug throughput issue

Symptom: producer see `request timeout`, consumer see `CONSUMER_LAG` metric climbing.

Check points:

**Broker side**:
- Disk IO saturated? `iostat -x 1` — look for `%util` near 100%, `await` high.
- Network IO saturated? `sar -n DEV 1`.
- Page cache hit rate? `free -h` — buff/cache growing or stable.
- Under-replicated partition? JMX metric `UnderReplicatedPartitions`. Non-zero = follower lagging.

**Producer side**:
- `batch.size` too small (< 16KB)? Increase.
- `linger.ms` = 0 (no batch wait)? Bump to 5-50ms.
- `compression.type` = none? Enable lz4 or zstd.
- `acks=all` required? Downgrade to `acks=1` if OK.
- Too many small request? Check `request.size.avg` JMX.

**Consumer side**:
- `max.poll.records` too low (default 500)? Consumer may be IO-bound on broker if too small batch.
- Processing per message too slow? `max.poll.interval.ms` trigger rebalance.
- Consumer count < partition count? Add consumer to parallelize.

**Typical fix**: producer batch config. Default Java producer config has `linger.ms=0` — every message sent immediately. Set `linger.ms=20, batch.size=65536, compression.type=lz4` — throughput 10× typical.

## 6. Kết nối với các phần khác

Khi đọc **I/O và syscalls** (chương 4), sendfile và zero-copy là optimization direct Kafka exploit. Kafka is textbook example of using kernel efficient.

Khi đọc **Linux page cache** (implied chương 2-3), Kafka relies on it heavily. Broker RAM allocation decision = how much for page cache.

Khi đọc **Postgres WAL** (chương 26), same principle: append-only log, sequential write, replicate to standby. Kafka scale out to cluster; Postgres WAL scale up within single DB.

Khi đọc **Kafka Streams** (chương 24), processor store state in RocksDB locally, backup via changelog topic in Kafka. Combine in-memory + local disk + Kafka for distributed stateful processing.

---

Kafka internals là masterclass về **systems engineering**. Every design choice trace back to physics: sequential disk fast, page cache free, sendfile zero-copy, replication cheaper than fsync. The sum: million msg/s per commodity box — unimaginable with naive implementation.

Khi bạn debug Kafka, xuống layer này. Dashboard show "consumer lag high" — câu hỏi thực sự: disk bottleneck? network? consumer slow? replication unhealthy? Answer at layer byte — ở đâu message kẹt.

Complexity Kafka operational là real. Nhưng complexity là price for capability. Nếu bạn want simple, use Redis Streams (but cap at 100K msg/s). Nếu bạn want scale, Kafka. Architectural trade-off không miễn phí.

Một nguyên tắc mà Kreps và team chứng minh qua Kafka: **khi abstraction đúng, performance trap đỉnh**. Log abstraction elegant về semantic; implementation exploit OS kernel đầy đủ. Kết quả: dominant cho 13 năm và đang tiếp tục. Đây là ví dụ hiếm trong phần mềm — giải pháp thắng vì đúng, không vì marketing.
