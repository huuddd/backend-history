# 20 — Tại sao Message Queue tồn tại

## 1. Bối cảnh lịch sử: từ mainframe integration đến event-driven

Vấn đề integration giữa các hệ thống có trước ngành IT hiện đại. Những năm 1970, IBM mainframe chạy CICS có **IMS (Information Management System)** với queue-based messaging để chuyển giao dịch giữa các module. Khi mainframe không thể chịu tải thực hiện mọi thứ đồng bộ, queue được sinh ra: ghi vào queue nhanh, backend xử lý dần.

Những năm 1990, **MQSeries của IBM** (1993) trở thành sản phẩm message queue thương mại mainstream. Các ngân hàng dùng MQSeries để chuyển transaction giữa core banking, ATM, teller. Reliable, transactional, expensive — mỗi license nghìn đô la.

Những năm 2000-2010, **JMS (Java Message Service)** và các implementation mã nguồn mở đáp ứng nhu cầu enterprise Java: **ActiveMQ** (2004), **RabbitMQ** (2007), **HornetQ** (sau thành Artemis). Design cho "thousands of messages per second", topology complex (exchange, queue, binding), acknowledge modes, dead letter queue.

Năm 2010, tại LinkedIn, ba kỹ sư — **Jay Kreps, Neha Narkhede, Jun Rao** — đối mặt vấn đề khác: đồng bộ dữ liệu giữa **Oracle OLTP, Hadoop batch, search index Elasticsearch, real-time analytics**. Mỗi cặp hệ thống cần integration riêng. N hệ thống × N-1 integration = ~N² connector. Không scale. Và không có message queue hiện hành handle được volume LinkedIn: hàng triệu event/giây từ user activity.

Kreps & team nhìn vấn đề dưới lens khác: **cần không phải queue, cần distributed log**. Append-only, persistent, replayable. Consumer tự track vị trí (offset) — không broker push. Kết quả: **Apache Kafka** (2011). Đây không phải incremental improvement của RabbitMQ; đây là paradigm shift.

Ngày nay, 2024: Kafka thống trị event streaming. RabbitMQ vẫn mạnh cho traditional task queue. Redis Streams, NATS, Pulsar, Kinesis, Google Pub/Sub — mỗi cái niche. Message queue không còn là single technology; là category với nhiều trade-off axis.

## 2. Vấn đề cốt lõi: direct call không đủ

Gọi trực tiếp giữa hai service (HTTP, gRPC, RPC) là pattern đơn giản nhất. Nhưng có giới hạn fundamental:

**Tight coupling**: service A gọi service B đồng bộ. Nếu B down, A cũng fail. Cascading failure. Circuit breaker giảm symptom, không giải quyết — A vẫn "không thể hoàn thành request".

**Synchronous latency**: A phải chờ B respond. End-to-end latency = sum của mọi hop. 10 service đồng bộ × 20ms = 200ms chưa tính work thực sự.

**Back-pressure ngược**: nếu B chậm hơn A có thể gửi, A queue internally hoặc rate limit client. Cả hai đều ở A — B không thấy load thực tế.

**Scale coupling**: A và B phải scale together. Nếu A throughput x10 trong spike, B cũng phải x10 trong cùng khoảnh khắc. Mua capacity x10 luôn sẵn sàng — đắt.

**No fan-out cheap**: A gửi đến B và C. Gọi hai lần sync? Hoặc A gọi B, B tự forward C? Tight coupling chồng lên nhau.

Message queue giải quyết bằng **indirection**:
- A ghi message vào queue. Không chờ B.
- B consume từ queue khi sẵn sàng.
- Nếu B down, message tích lũy trong queue. A không biết, không care.
- Nếu B chậm, queue grow — natural back-pressure signal.
- Nhiều consumer subscribe: pub-sub. Fan-out mà sender không care.

Indirection không miễn phí — thêm hop, thêm complexity, phải reason về eventual consistency. Nhưng cho pattern đúng, trade-off worthwhile.

## 3. Cơ chế: hai mô hình lớn

### 3.1. Queue semantics (RabbitMQ, ActiveMQ, SQS)

Message vào queue. Một consumer pick up, ack. Message biến mất.

```
Producer ─▶ [msg1] [msg2] [msg3] ─▶ Consumer
                  Queue
```

Properties:
- **Competing consumers**: nhiều consumer, mỗi message đến một consumer. Load balancing natural.
- **Ack-based**: consumer ack sau process. Nếu crash trước ack, broker redeliver.
- **TTL, dead letter**: message timeout → move to DLQ for inspection.
- **Priority**: high priority message đi trước.
- **Routing**: exchange (AMQP) route message to queue based on key/header.

Use case: task queue (email send, image resize), job queue, work distribution.

### 3.2. Log semantics (Kafka, Kinesis, Pulsar)

Message append vào log. Consumer đọc từ offset. Message persist (retention period), không xóa khi consume.

```
Producer ─▶ [msg1][msg2][msg3][msg4][msg5]...  (append-only log)
             ↑                  ↑
         consumer A          consumer B
         offset=1            offset=3
```

Properties:
- **Multiple independent consumers**: mỗi consumer track offset riêng. Replay từ bất kỳ điểm.
- **Ordered within partition**: strict order per partition (key).
- **Persistent**: retention days/weeks. Rewind, replay là first-class.
- **Partitioned**: parallelism via partition count.
- **Pull-based**: consumer poll. Broker dumb, client smart.

Use case: event streaming, event sourcing, CDC, metrics, analytics.

### 3.3. Delivery guarantee

Three level, hierarchical:

**At-most-once**: message có thể mất. No duplicate. Simple. Use case: metric that can tolerate loss.

**At-least-once**: message có thể duplicate. Not lost. Standard for most queue. Consumer must handle duplicate (idempotency).

**Exactly-once**: no loss, no duplicate. Hard — fundamentally requires distributed transaction or idempotency end-to-end.

Kafka có "exactly-once semantics" (EoS) via transactional producer + transactional consumer + idempotent producer — scope: within Kafka ecosystem. Cross-system exactly-once vẫn cần idempotent consumer hoặc 2PC.

### 3.4. Ordering guarantee

**No order**: SQS standard, fast.

**FIFO per queue**: SQS FIFO, RabbitMQ single queue. One producer, one consumer for strict.

**FIFO per key (partition)**: Kafka. Message cùng key → cùng partition → ordered. Trade parallelism for ordering.

**Total order**: single partition, single consumer. Bottleneck. Rarely needed — usually per-key suffice.

## 4. Các quyết định thiết kế

### 4.1. Push vs Pull

RabbitMQ push: broker push message đến consumer as available. Low latency. Nhưng: consumer overload nếu không kịp, back-pressure khó (AMQP có prefetch count — implicit back-pressure).

Kafka pull: consumer poll broker. Latency một chút cao hơn (poll interval). Nhưng: consumer control pace. Back-pressure natural — poll khi sẵn sàng.

Tradeoff: push for low-latency task queue; pull for high-throughput stream.

### 4.2. Smart broker vs Smart client

RabbitMQ smart broker: exchange routing, queue binding, TTL, dead-letter, priority — all broker logic. Client simple.

Kafka dumb broker: broker chỉ append và serve. Consumer logic (group coordination, rebalance, offset commit) — client. Broker simple, scale easy. Client library complex.

Kafka client libraries are sophisticated — multi-thousand line. Smart client era shifts complexity khỏi broker, allows broker horizontal scaling.

### 4.3. Persistent vs In-memory

**Persistent**: message survive broker restart. Durability guarantee. Disk write cost.

**In-memory**: Redis Pub/Sub, NATS Core. Fast (microsecond latency). Message lost on restart.

Redis Streams bridge: persistent-ish (in-memory với optional AOF), performance Redis-level. Middle ground.

Decision: data loss acceptable → in-memory fine. Business event → persistent.

### 4.4. Topic vs queue model

Topic: pub-sub. Multiple consumer independent.

Queue: point-to-point. One message one consumer.

Modern systems (Kafka, Pulsar): unified — consumer group pattern mimic queue on top of topic. Pulsar explicit: subscription mode (exclusive, shared, failover, key-shared).

Convergence: boundary between "topic" and "queue" blur. Semantics matter, name doesn't.

### 4.5. Tại sao Kafka thắng event streaming

Kafka không phải "better RabbitMQ". Kafka giải quyết different problem:

- **Volume**: 1M+ msg/sec per cluster. Kafka throughput > 10x traditional MQ.
- **Retention**: days to indefinite. Replay first-class. Event sourcing viable.
- **Fan-out free**: N consumer group đọc cùng log, không multiply storage.
- **Partition scaling**: parallelism via partition count. Predictable.

Trade-off Kafka:
- **Latency cao hơn**: tail 10-100ms (vs RabbitMQ 1-5ms) do batch, replication.
- **Operation complex**: ZooKeeper (trước 3.x), KRaft (mới), tune broker, rebalance consumer.
- **Not task queue**: Kafka không delete after ack; individual message retry awkward.

Khi nào dùng RabbitMQ: task queue, RPC-style messaging, complex routing, low message rate.

Khi nào dùng Kafka: event streaming, CDC, high throughput, replay-able pipeline.

## 5. Entry point: order placement với MQ

Ví dụ e-commerce: user place order.

**Without MQ** (synchronous):
```
POST /orders
  ─▶ OrderService
      ─▶ Validate
      ─▶ Reserve Inventory (sync HTTP)
      ─▶ Charge Payment (sync HTTP)
      ─▶ Send Email (sync SMTP)
      ─▶ Update Analytics (sync HTTP)
      ─▶ Return 200
```

Latency: 20ms (validate) + 50ms (inventory) + 100ms (payment) + 500ms (email SMTP) + 30ms (analytics) = **700ms**. User wait.

Nếu email service down → order fail (user churn).
Nếu analytics slow → order slow (bottleneck mismatched).

**With MQ** (event-driven):
```
POST /orders
  ─▶ OrderService
      ─▶ Validate
      ─▶ Reserve Inventory (sync — critical path)
      ─▶ Charge Payment (sync — critical path)
      ─▶ Publish OrderPlacedEvent to Kafka
      ─▶ Return 200   (120ms latency)

OrderPlacedEvent
  ├──▶ EmailService (consume, send async)
  ├──▶ AnalyticsService (consume, update metric)
  ├──▶ RecommendationService (consume, update ML features)
  └──▶ InventoryAuditService (consume, log)
```

Latency user-facing: **170ms**. Fan-out vô hạn without slowdown. Email service down → events accumulate, process khi recover. Analytics change schema → replay events for backfill.

Trade-off: eventual consistency. Email arrives 200ms after order, not simultaneously. Acceptable for business.

## 6. Kết nối với các phần khác

Khi đọc **Kafka History & Design** (chương 21), bạn sẽ thấy structural detail: partition, replication, controller — implementation của principles discussed here.

Khi đọc **Kafka Internals** (chương 22), append-only log thực sự là file on disk với index. Sendfile zero-copy serve consumer.

Khi đọc **Distributed Systems** (chương 36), event sourcing + MQ là pattern tránh distributed transaction. Saga pattern orchestrate workflow via events.

Khi đọc **Observability** (chương 38), tracing qua async MQ khó hơn sync RPC. Correlation ID propagate qua message header. OpenTelemetry context propagation trên Kafka — instrumentation challenge.

Khi đọc **Java WebFlux** (chương 12) + **Go channel** (chương 17), reactive stream và Go channel đều là **in-process MQ**. Same ideas scale down: backpressure, decouple, async. Message queue is channel at cluster scale.

---

Message queue ban đầu trông như engineering trick — thêm middle layer để solve problem. Theo thời gian, nó trở thành architectural paradigm: **event-driven architecture**. Thay vì "request tạo response", "event tạo ra reaction". Không lên-down, mà pub-sub.

Trade-off thực: latency thêm, operational complexity, reason về consistency. Đổi lại: decoupling, scale, resilience, fan-out cheap, replay, audit.

Không phải project nào cần MQ. Monolith với vài hundred request/s không cần. Microservice với dozens service và heavy integration — gần như luôn cần.

Rule: nếu service gọi service đồng bộ nhiều hơn một hop, hỏi "tại sao không event?". Câu trả lời đôi khi đúng là "vì latency critical và need strong consistency". Đôi khi câu trả lời là "chưa ai nghĩ tới". Trường hợp thứ hai phổ biến hơn mọi người tưởng.

Kafka và cả category MQ đã định nghĩa lại architecture trong mười năm qua. Event-first thinking là skill kỹ sư hiện đại phải có — không phải để copy-paste pattern, mà để biết khi nào hypothesis "synchronous call là đủ" sai.
