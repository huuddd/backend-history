# 23 — Kafka Producers và Consumers

## 1. Bối cảnh: API là contract giữa dev và cluster

Broker Kafka tinh vi, nhưng developer typically không touch nó. Developer touch client library. Quality client API + correctly-used config = success in production. Nhiều Kafka outage bắt nguồn từ misconfigured producer/consumer, không phải broker fail.

Chương này xuống practical: làm sao viết producer không mất message, consumer không duplicate infinite, handle failure gracefully.

## 2. Vấn đề cốt lõi: ba loại correctness

Khi làm việc với Kafka, ba câu hỏi phải trả lời cho mỗi use case:

**Durability**: message được producer gửi nhưng crash trước khi gửi/ack → có mất không?

**Duplication**: consumer process message, crash trước khi commit offset → có duplicate không?

**Ordering**: event A trước event B trong business → consumer thấy A trước B không?

Mỗi câu hỏi có config knob. Sai knob → silent bug in production. Chương này walk through mỗi cái.

## 3. Producer

### 3.1. Config cơ bản

```java
Properties props = new Properties();
props.put("bootstrap.servers", "broker1:9092,broker2:9092");
props.put("key.serializer", StringSerializer.class);
props.put("value.serializer", StringSerializer.class);

Producer<String, String> producer = new KafkaProducer<>(props);
producer.send(new ProducerRecord<>("orders", orderId, orderJson));
producer.close();
```

Send flow:
1. Serialize key, value → bytes.
2. Compute partition (key hash or round-robin).
3. Add to **RecordAccumulator** — in-memory batch per partition.
4. Background **Sender thread** poll accumulator, send batch to broker.
5. Broker ack → Sender callback success.

`send()` returns `Future<RecordMetadata>`. Non-blocking (modulo accumulator buffer full).

### 3.2. Durability config

```java
props.put("acks", "all");                           // wait all ISR
props.put("min.insync.replicas", "2");             // broker side, on topic
props.put("enable.idempotence", "true");           // dedup on retry
props.put("retries", Integer.MAX_VALUE);           // unlimited retry
props.put("max.in.flight.requests.per.connection", "5");  // with idempotence OK
props.put("delivery.timeout.ms", "120000");        // 2 min total timeout
```

**acks=all**: most durable. ~2× latency than acks=1 but survive single broker loss.

**enable.idempotence=true**: producer assigned PID + epoch. Each batch has sequence number. Broker dedup if retry deliver same seq. Prevent duplicate on retry.

Without idempotence: retry after transient error → potential duplicate. With idempotence, safe to retry.

Idempotence is cluster-wide config implied — set it, do not worry.

### 3.3. Performance config

```java
props.put("batch.size", 65536);          // 64KB batch
props.put("linger.ms", 20);              // wait up to 20ms batching
props.put("compression.type", "lz4");    // or zstd, snappy
props.put("buffer.memory", 67108864);    // 64MB accumulator
```

**Batching** is key. Default `linger.ms=0` sends immediately — no batch, high overhead. Production: `linger.ms=5-50`, `batch.size=32-64KB`, compression enabled.

Latency: `linger.ms` is worst case batch delay. Add to p99. If ultra-low latency needed, smaller linger.

Throughput: batch + compression 10× typical. Test with realistic payload.

### 3.4. Producer pitfalls

**Fire and forget**: `producer.send(record)` without checking future. If acc queue full or broker down, exception silently swallowed.

```java
// BAD
producer.send(record);

// GOOD
producer.send(record, (metadata, exception) -> {
    if (exception != null) {
        log.error("send failed", exception);
        // handle: retry queue, DLQ, alert
    }
});

// Or block for critical path
RecordMetadata metadata = producer.send(record).get();
```

**Close not called**: producer has buffered message. Exit without `close()` → messages lost.

```java
// Use try-with-resources or shutdown hook
Runtime.getRuntime().addShutdownHook(new Thread(() -> producer.close(Duration.ofSeconds(30))));
```

**Thread safety**: `KafkaProducer` is thread-safe. Share one instance across threads, batch better, pool-like. Don't create per-request.

**Message too large**: broker default max 1MB. Large payload → `RecordTooLargeException`. Either increase `message.max.bytes` broker-side, or store blob externally (S3), send pointer.

### 3.5. Producer trong Go (Sarama hoặc confluent-kafka-go)

```go
// Sarama sync producer
config := sarama.NewConfig()
config.Producer.RequiredAcks = sarama.WaitForAll
config.Producer.Idempotent = true
config.Producer.Retry.Max = 10
config.Net.MaxOpenRequests = 1  // required with idempotent
config.Producer.Return.Successes = true

producer, _ := sarama.NewSyncProducer([]string{"broker:9092"}, config)
defer producer.Close()

partition, offset, err := producer.SendMessage(&sarama.ProducerMessage{
    Topic: "orders",
    Key:   sarama.StringEncoder(orderID),
    Value: sarama.StringEncoder(payload),
})
```

Sarama mature nhưng verbose. `confluent-kafka-go` wrap librdkafka — C library — better performance, more complete feature (EoS), but Cgo dependency.

## 4. Consumer

### 4.1. Basic loop

```java
Properties props = new Properties();
props.put("bootstrap.servers", "broker:9092");
props.put("group.id", "order-processor");
props.put("key.deserializer", StringDeserializer.class);
props.put("value.deserializer", StringDeserializer.class);
props.put("enable.auto.commit", "false");  // manual control
props.put("auto.offset.reset", "earliest");  // or "latest"

Consumer<String, String> consumer = new KafkaConsumer<>(props);
consumer.subscribe(List.of("orders"));

while (running) {
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(100));
    for (ConsumerRecord<String, String> record : records) {
        process(record);
    }
    consumer.commitSync();
}
consumer.close();
```

Poll loop:
- `poll(timeout)` block up to timeout, return batch (up to `max.poll.records`).
- Process batch.
- Commit offset.
- Next iteration.

**Commit after process** là key. If commit before process, message may be lost (commit say "done" but actually crash mid-processing, next consumer start after).

### 4.2. Consumer group rebalance

Rebalance xảy ra khi:
- Consumer join group.
- Consumer leave (close, crash, miss heartbeat).
- Topic partition count change.

Trong rebalance, consumer invoke `ConsumerRebalanceListener`:
```java
consumer.subscribe(List.of("orders"), new ConsumerRebalanceListener() {
    @Override
    public void onPartitionsRevoked(Collection<TopicPartition> parts) {
        // commit offset, cleanup state cho partition đang lose
        consumer.commitSync();
    }
    @Override
    public void onPartitionsAssigned(Collection<TopicPartition> parts) {
        // init state cho partition mới nhận
    }
});
```

On revoke, flush any pending work, commit. Otherwise, new owner process from last committed — may duplicate.

### 4.3. Idempotent processing — handle duplicate

At-least-once delivery → duplicate possible. Consumer must be **idempotent**.

Techniques:

**Dedup by message ID**: each message has unique `event_id`. Consumer check if processed:
```java
if (redis.setnx("processed:" + eventId, "1", 24h)) {
    // First time, process
    process(record);
} else {
    // Already processed, skip
}
```

**Natural idempotence**: operation itself idempotent. E.g., `UPDATE balance SET amount=X WHERE id=Y` (set absolute) is idempotent. `UPDATE balance SET amount=amount+X` is not.

**Database upsert with unique constraint**: `INSERT ... ON CONFLICT DO NOTHING`. If message already inserted, noop.

**Check-and-set**: version number, compare before update. Stale retry fail.

Duplicate handling isn't optional — it's requirement. Production consumer code without dedup logic is bug waiting.

### 4.4. Poll interval và max.poll

Consumer must call `poll()` within `max.poll.interval.ms` (default 5 min) — otherwise coordinator consider dead.

If processing batch of 500 records (default `max.poll.records`) takes > 5 min → rebalance triggered → consumer lose partition → "stuck in rebalance loop".

Fix:
- Reduce `max.poll.records` (e.g., 100).
- Increase `max.poll.interval.ms` (e.g., 10 min).
- Offload processing to thread pool (poll thread only poll; worker thread process).

Offload pattern:
```java
BlockingQueue<ConsumerRecord> queue = new LinkedBlockingQueue<>(10000);
Executor workers = Executors.newFixedThreadPool(10);

while (running) {
    ConsumerRecords records = consumer.poll(Duration.ofMillis(100));
    for (var record : records) {
        queue.put(record);  // block if queue full — natural backpressure
    }
    // commit offset periodically based on worker progress tracking
}

// worker
while (running) {
    var record = queue.take();
    process(record);
    tracker.markProcessed(record.partition(), record.offset());
}
```

Offset commit must track per-partition highest processed offset. Complex — easy mis-implement.

### 4.5. Consumer lag monitoring

Most important Kafka metric: **consumer lag** — gap between consumer offset and log end offset per partition.

```
producer LEO: 1000
consumer committed: 800
lag: 200
```

Lag growing → consumer can't keep up. Reasons:
- Processing too slow.
- Consumer count < needed parallelism.
- Broker issue (slow fetch).

JMX metric: `kafka.consumer:type=consumer-fetch-manager-metrics,client-id=..., records-lag-max`.

Server-side: `kafka-consumer-groups.sh --describe --group order-processor`.

Prometheus exporter (kafka-exporter, JMX exporter) → Grafana dashboard. Alert on sustained lag.

### 4.6. Go consumer với consumer group

```go
type handler struct{ ... }

func (h *handler) Setup(s sarama.ConsumerGroupSession) error   { return nil }
func (h *handler) Cleanup(s sarama.ConsumerGroupSession) error { return nil }
func (h *handler) ConsumeClaim(s sarama.ConsumerGroupSession, c sarama.ConsumerGroupClaim) error {
    for {
        select {
        case msg, ok := <-c.Messages():
            if !ok { return nil }
            if err := h.process(msg); err != nil {
                return err  // will rebalance
            }
            s.MarkMessage(msg, "")  // commit later in auto-commit
        case <-s.Context().Done():
            return nil
        }
    }
}

config := sarama.NewConfig()
config.Consumer.Offsets.Initial = sarama.OffsetOldest
group, _ := sarama.NewConsumerGroup([]string{"broker:9092"}, "order-processor", config)
defer group.Close()

for {
    err := group.Consume(ctx, []string{"orders"}, &handler{})
    if err != nil {
        return err
    }
    if ctx.Err() != nil {
        return nil
    }
}
```

Go idiom: channel + select. `ConsumeClaim` per partition-assigned. Rebalance re-invoke Consume.

## 5. Entry point: end-to-end flow

Scenario: order placement.

**Producer** (Order API):
```java
public void placeOrder(Order order) {
    saveToDatabase(order);

    ProducerRecord<String, String> record = new ProducerRecord<>(
        "order-placed",
        order.getId(),                       // key - partition by order id? or user?
        objectMapper.writeValueAsString(order));

    record.headers().add("idempotency-key", order.getIdempotencyKey());
    record.headers().add("trace-id", MDC.get("traceId"));

    producer.send(record, (metadata, ex) -> {
        if (ex != null) {
            log.error("publish failed, order saved but event missed", ex);
            // outbox pattern: mark order needs-republish
        }
    });
}
```

Issue: dual-write problem. DB write + Kafka write không atomic. If crash between, inconsistent.

**Outbox pattern** fix:
1. Transaction: `INSERT INTO orders ... INSERT INTO outbox(event_json) ...`
2. Separate process read outbox, publish to Kafka, delete outbox row.
3. Atomic DB transaction guarantee; outbox publisher can retry safely.

Alternative: Kafka transactional + DB? Distributed transaction. Complex. Outbox easier.

**Consumer** (Email service):
```java
@KafkaListener(topics = "order-placed", groupId = "email-service")
public void onOrderPlaced(ConsumerRecord<String, String> record) {
    Order order = objectMapper.readValue(record.value(), Order.class);
    String idempotencyKey = new String(record.headers().lastHeader("idempotency-key").value());

    if (redis.setnx("email-sent:" + idempotencyKey, "1", Duration.ofDays(7))) {
        emailService.send(order.getCustomerEmail(), generateTemplate(order));
    } // else: duplicate, skip
}
```

Spring Kafka auto-commit after `@KafkaListener` returns successfully. If exception, not committed → redeliver (controlled by `DefaultErrorHandler`).

## 6. Kết nối với các phần khác

Khi đọc **Kafka Internals** (chương 22), understand what happens when producer send / consumer poll. Batch → segment. Fetch → sendfile.

Khi đọc **Java Concurrency** (chương 9), consumer offload via thread pool — same pattern as any concurrent pipeline.

Khi đọc **Postgres** (chương 26), outbox pattern key for dual-write correctness. Transaction include outbox row.

Khi đọc **Observability** (chương 38), Kafka tracing — correlation ID via header. Consumer extract into MDC (Java) / context (Go). Trace span across async boundary.

---

Producer và Consumer API là where dev sees Kafka. 90% production issue là misconfig here. Rule:
- Producer: `acks=all`, `enable.idempotence=true`, batch config, send callback check error, close on shutdown.
- Consumer: manual commit, idempotent process, monitor lag, rebalance listener for cleanup, max.poll tune.

Idempotent processing isn't nice-to-have — là correctness requirement cho at-least-once delivery. Build it into handler signature:
```java
interface EventHandler<T> {
    boolean alreadyProcessed(T event);
    void process(T event);
}
```

Clear contract. Prevent forgotten dedup.

Kafka isn't plug-and-play. Fort Knox of messaging — powerful but requires discipline. Teams treat it carelessly get outages. Teams treat it seriously get backbone of event-driven architecture. Boring operational excellence is the difference.
