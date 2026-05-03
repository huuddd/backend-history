# 24 — Kafka Streams

## 1. Bối cảnh lịch sử: stream processing và câu trả lời Kafka-native

Trước Kafka Streams, stream processing là lãnh địa của **Apache Storm** (2011), **Apache Samza** (LinkedIn, 2013), **Apache Spark Streaming** (2013, micro-batch), **Apache Flink** (2014). Mỗi framework có cluster manager riêng (YARN, Mesos), programming model riêng, state management riêng. Phức tạp để setup, khó operate.

Năm 2016, Confluent release **Kafka Streams** — library (not framework). Không cluster. Chỉ là JAR bạn embed vào Java app. Processing logic chạy trong process của bạn; Kafka broker handle coordination + state store.

Triết lý: **nếu data đã ở Kafka, tại sao phải shuffle sang cluster khác?** Kafka Streams read từ topic, process, write về topic. State stored in local RocksDB + backed up to Kafka changelog. Scale: add more instance, Kafka rebalance partition.

Flink vẫn thống trị low-latency complex streaming (event-time processing, sophisticated windowing, state large). Kafka Streams thống trị "processing không quá phức tạp, scale đủ, operational simple". Trong 90% use case Kafka-based, Streams đủ.

## 2. Vấn đề cốt lõi: stream là table là stream

Martin Kleppmann phổ biến thought experiment: **"Turning the database inside out"**. Database có table (state) và log (WAL, change history). Chúng là hai view của cùng một thứ:
- Table = snapshot của current state.
- Log = all changes over time.
- Table = replay of log.
- Log = diff between consecutive table snapshots.

Kafka Streams formalize: **KStream** là log-view. **KTable** là table-view. Duality:
- `KStream.toTable()` → projection to latest-value per key.
- `KTable.toStream()` → emit changelog (old, new).

Code stream processing là combinator trên KStream và KTable — filter, map, aggregate, join, window.

## 3. Cơ chế

### 3.1. Topology

Kafka Streams app = **topology** (DAG of processor).

```java
StreamsBuilder builder = new StreamsBuilder();

KStream<String, Order> orders = builder.stream("orders");
KStream<String, Payment> payments = builder.stream("payments");

KStream<String, OrderWithPayment> joined = orders
    .join(payments,
        (order, payment) -> new OrderWithPayment(order, payment),
        JoinWindows.of(Duration.ofMinutes(5)));

KTable<String, Long> countByCustomer = joined
    .groupBy((k, v) -> v.getCustomerId())
    .count();

countByCustomer.toStream().to("customer-order-counts");

Topology topology = builder.build();
```

Under hood:
- Each source topic → source processor reading partition.
- Each operation → processor node.
- State stores attached to processor (for aggregate, join).
- Sink processor write to output topic.

Topology distributed across instance. Each instance own subset of partition (as consumer group), process locally.

### 3.2. KStream vs KTable

**KStream**: stream of record. Each record is independent event. Semantics: insert.

```java
KStream<String, Integer> clicks = builder.stream("click-events");
// Event-based: ("user-1", 1), ("user-1", 1), ("user-2", 1) — each click event
```

**KTable**: log-compacted or aggregated. Each key has latest value. Semantics: upsert.

```java
KTable<String, UserProfile> profiles = builder.table("user-profiles");
// State: ("user-1", latest profile), ("user-2", latest profile)
```

**GlobalKTable**: KTable replicated to **every** instance (not partitioned). For dimension table join without repartition.

### 3.3. Stateful operation: aggregate và groupBy

```java
KStream<String, Long> pageViews = builder.stream("page-views");

KTable<String, Long> viewCounts = pageViews
    .groupByKey()                    // already keyed by page_id
    .count(Materialized.as("view-counts-store"));
```

Under hood:
1. `groupByKey` does not repartition (already keyed). If group by non-key field, Kafka Streams repartition — write to internal topic, re-read. Invisible to user but cost.
2. `count()` maintain **state store** per partition. Each instance own state for its partition.
3. State store backed by **RocksDB** on local disk.
4. Every update also **write to changelog topic** in Kafka (internal topic, named `<app-id>-view-counts-store-changelog`).

Restart/failover: new instance read changelog to rebuild RocksDB.

### 3.4. Windowing

```java
KTable<Windowed<String>, Long> hourlyCount = pageViews
    .groupByKey()
    .windowedBy(TimeWindows.of(Duration.ofHours(1)))
    .count();
```

**Tumbling window**: fixed size, non-overlapping. Hour 0-1, 1-2, 2-3... Each event in exactly one window.

**Hopping window**: fixed size, overlapping. Size 1 hour, advance 15 min → event in up to 4 window. Moving average use case.

**Session window**: dynamic size based on inactivity gap. Session = activity burst separated by idle period. Great for user session analysis.

**Sliding window**: custom — event-time based sliding.

Event time vs processing time:
- Processing time: wall clock when processor receive event. Simple but depend on latency.
- Event time: timestamp embedded in event (when event actually happened).

Kafka Streams default uses event time from record timestamp (set by producer). Correct semantics for out-of-order events.

**Late event handling**: `grace period` — how long to accept late event for already-closed window. After grace, event dropped (or sent to DLQ via `suppress`).

### 3.5. Join

**Stream-stream join**: join two stream within time window. Hot events match.

```java
KStream<String, Click> clicks = builder.stream("clicks");
KStream<String, Impression> impressions = builder.stream("impressions");

KStream<String, ClickThrough> joined = impressions
    .join(clicks,
        (imp, click) -> new ClickThrough(imp, click),
        JoinWindows.of(Duration.ofMinutes(5)));
```

Within 5-min window: impression and click with same key (ad_id) pair. Each join materialize state store for both stream.

**Stream-table join**: enrich stream with latest table value. Table is "dimension".

```java
KTable<String, User> users = builder.table("users");
KStream<String, Order> orders = builder.stream("orders");

KStream<String, OrderWithUser> enriched = orders.join(users,
    (order, user) -> new OrderWithUser(order, user));
```

Order event arrive, lookup user from KTable (latest value), emit enriched.

**Table-table join**: join two table. Inner, left, outer.

### 3.6. Exactly-once processing

Kafka Streams support EoS v2:
```java
props.put(StreamsConfig.PROCESSING_GUARANTEE_CONFIG, "exactly_once_v2");
```

Mechanism:
- Consumer poll with `isolation.level=read_committed`.
- Producer transactional — each processing cycle is one transaction.
- Transaction scope: read from input, update state, write to output, commit offset. All atomic.

Crash → abort transaction → next start reread input, no partial effect.

Cost ~30% throughput. Use for billing, financial processing. Skip for analytics OK with at-least-once.

## 4. Trade-off và quyết định thiết kế

### 4.1. Kafka Streams vs Flink

Kafka Streams:
- Library, no cluster to operate.
- State in RocksDB + Kafka changelog.
- Scale by adding instance + Kafka rebalance.
- Limit: max state ~TB per instance (RocksDB overhead).
- Event-time processing basic.

Flink:
- Dedicated cluster (JobManager + TaskManager).
- State in RocksDB + distributed snapshot (Chandy-Lamport algorithm).
- Scale independent of Kafka partition count.
- State massive (10TB+).
- Event-time processing sophisticated (watermark, allowed lateness, timers).

Decision:
- Simple aggregation/transformation, already Kafka-heavy → Kafka Streams.
- Complex multi-stream join, large state, low-latency, CEP → Flink.
- Team small/ops limited → Kafka Streams.
- Team experienced stream processing, state large → Flink.

### 4.2. Stateless vs Stateful

Stateless: `map`, `filter`, `flatMap`. No state store. Scale perfectly.

Stateful: `aggregate`, `count`, `reduce`, `join`, windowing. Require state store + changelog.

Stateful cost:
- Local disk for RocksDB.
- Kafka storage for changelog.
- Recovery time on failover (rebuild RocksDB from changelog).

If state large, failover slow. `num.standby.replicas` config — hot standby keeping RocksDB warm on other instance. Faster failover, cost 2× state storage.

### 4.3. Repartition topic

Operation change key (`selectKey`, `map`, `groupBy`) trigger **repartition**. Kafka Streams auto-create internal topic, write with new key, re-read.

Cost: double write + read to Kafka.

Optimization: reduce unnecessary repartition. Keep same key through pipeline when possible. Sometime `groupByKey` (already keyed) enough.

### 4.4. Testing

`TopologyTestDriver`: unit test topology without real Kafka.

```java
TopologyTestDriver testDriver = new TopologyTestDriver(topology, props);
TestInputTopic<String, Integer> input = testDriver.createInputTopic("input",
    Serdes.String().serializer(), Serdes.Integer().serializer());
TestOutputTopic<String, Integer> output = testDriver.createOutputTopic("output",
    Serdes.String().deserializer(), Serdes.Integer().deserializer());

input.pipeInput("key1", 10);
input.pipeInput("key1", 20);
assertEquals(30, output.readValue());
```

Fast feedback cycle. No Docker Kafka needed for logic test.

## 5. Entry point: real-time analytics pipeline

Scenario: real-time counter of events per entity per minute. Write-scale event processing (như Go/Java projects trong workspace gốc).

```java
public Topology buildTopology() {
    StreamsBuilder builder = new StreamsBuilder();

    KStream<String, Event> events = builder.stream("raw-events",
        Consumed.with(Serdes.String(), eventSerde));

    // key by (entityId, eventType)
    KStream<String, Event> keyed = events
        .selectKey((k, v) -> v.getEntityId() + "|" + v.getEventType());

    // tumbling window 1s
    KTable<Windowed<String>, Long> counts = keyed
        .groupByKey()
        .windowedBy(TimeWindows.of(Duration.ofSeconds(1)).grace(Duration.ofSeconds(5)))
        .count(Materialized.as("event-counts-store"));

    // emit to output topic
    counts.toStream()
        .map((windowed, count) -> {
            String[] parts = windowed.key().split("\\|");
            AggregatedCount agg = new AggregatedCount(
                parts[0], parts[1], windowed.window().start(), count);
            return KeyValue.pair(parts[0], agg);
        })
        .to("aggregated-counts", Produced.with(Serdes.String(), aggSerde));

    return builder.build();
}
```

Flow:
1. Read raw event stream (2M events/sec).
2. Re-key by (entityId, eventType) — repartition to internal topic.
3. Group by new key, window 1s tumbling with 5s grace.
4. Count — stateful, backed by RocksDB + changelog.
5. On window close, emit aggregated count to output topic.
6. Downstream consumer read `aggregated-counts` (100K msg/sec now — 20× reduction) and write to DB.

Config for production:
```java
props.put(StreamsConfig.APPLICATION_ID_CONFIG, "event-aggregator");
props.put(StreamsConfig.BOOTSTRAP_SERVERS_CONFIG, "broker1:9092");
props.put(StreamsConfig.NUM_STREAM_THREADS_CONFIG, 4);          // parallelism
props.put(StreamsConfig.PROCESSING_GUARANTEE_CONFIG, "at_least_once");
props.put(StreamsConfig.NUM_STANDBY_REPLICAS_CONFIG, 1);         // warm standby
props.put(StreamsConfig.STATE_DIR_CONFIG, "/data/kafka-streams");
props.put(StreamsConfig.CACHE_MAX_BYTES_BUFFERING_CONFIG, 50 * 1024 * 1024); // 50MB cache
```

Cache reduces output rate: intermediate aggregate result buffered, emit at commit interval (default 30s) or when cache full. Trade-off: latency vs output rate.

## 6. Kết nối với các phần khác

Khi đọc **Kafka Internals** (chương 22), changelog topic dùng log compaction — giữ latest value per key. Đây là chính xác requirement cho state restore.

Khi đọc **Java Spring Boot** (chương 11), Kafka Streams có Spring Boot starter — auto-configure, healthcheck, actuator metric. Spring idiom.

Khi đọc **Go** projects (chương 14-19), Go không có Kafka Streams equivalent mature. `go-streams` library nhỏ. Go teams thường roll own stream processing với goroutine + Sarama consumer. Trade-off: simpler Go, more code vs Kafka Streams Java abstraction.

Khi đọc **Distributed Systems** (chương 36), Kafka Streams state sharding + replication = distributed state machine. Raft-like thông qua Kafka changelog topic + consumer group.

Khi đọc **Observability** (chương 38), Kafka Streams expose metric qua JMX: throughput, lag, skipped records, processed, restore progress. Critical observability cho streaming app.

---

Kafka Streams biến Kafka từ "message bus" thành "**stateful stream processing platform**". Ý tưởng đơn giản — "library, not framework" — giải phóng stream processing khỏi cluster operational burden.

Trade-off:
- Tight coupling với Kafka (không thể dùng với Kinesis hay Pulsar natively).
- Max state per instance limit (RocksDB + memory).
- Java-only (có Scala API, nhưng polyglot support yếu).
- Complex event-time semantics không mạnh như Flink.

Nhưng cho Kafka-heavy shop, Streams là no-brainer. Reuse Kafka cluster, reuse ops knowledge, reuse Kafka guarantee (partition scale, EoS, replication).

Xu hướng lớn hơn: **stream processing trở thành default architecture cho data pipeline**. Batch (nightly job) là legacy. Stream (real-time) là standard. Dashboards refresh seconds-level, not next-morning. Fraud detection intercept, not after-the-fact alert. Inventory real-time, not yesterday's snapshot.

Kafka Streams, Flink, Spark Streaming, Beam — ecosystem chín cho dùng hàng ngày. Engineer không viết stream processing năm 2025 đang fall behind. Chương này là entry point — sau đó production experience là thứ dạy phần còn lại.
