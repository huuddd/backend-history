# 38 — Observability và Tracing

## 1. Bối cảnh lịch sử: từ monitoring đến observability

Năm 2000s, "**monitoring**" là: check server up (ping), check CPU (Nagios), look at log (grep). Reactive. Define alert for known failure mode.

Năm 2010s, Google internal paper "**Dapper**" (2010) về distributed tracing influence industry. Charity Majors (Honeycomb, 2016) popularize term "**observability**" — differ from monitoring.

**Monitoring**: predefined metric dashboard. Known unknowns.

**Observability**: ability ask ad-hoc question about system state. Unknown unknowns.

Distinction: when outage happen với cause you haven't seen before, monitoring fail. Observability help you query "why is p99 high for request with user_id X and payment method Y in region Z?" — question you never thought to dashboard.

2020s: **Three pillar** standard: Metrics, Logs, Traces. OpenTelemetry (2019+) unify instrumentation across language and vendor. Prometheus, Grafana, Jaeger, Loki, Datadog, New Relic, Honeycomb — ecosystem mature.

Năm 2024: observability là requirement, not luxury. Distributed system unobservable = undebugable = eventually catastrophic.

## 2. Vấn đề cốt lõi: bạn không biết cái bạn không đo

Production là black box to developer. Process run, request flow, but internal state hidden.

When something go wrong:
- What user affected?
- What common trait (version, region, browser)?
- Where in request path delay?
- What upstream dependency slow?
- Is error rate rising or stable?

Without instrument: silence. Guess. Add log, deploy, wait for repeat. Hours to days.

Instrumented: query dashboard, answer in minute.

Return on investment of observability: massive. Every minute debug time saved = minute feature work.

## 3. Ba trụ cột

### 3.1. Metrics

**Time-series numerical data**. Counter, gauge, histogram.

**Counter**: monotonically increasing. `http_requests_total`, `errors_total`. Rate() derive request per second.

**Gauge**: point-in-time value. `memory_usage_bytes`, `goroutine_count`. Can go up or down.

**Histogram**: distribution. `http_request_duration_seconds` bucket: 0.01s, 0.05s, 0.1s, 0.5s, 1s, 5s. Count per bucket. Derive p50, p95, p99 via quantile.

**Summary**: precomputed quantile. Alternative to histogram. Less flexible (can't aggregate across instance).

Label/tag: dimension. `http_requests_total{method="GET",status="200",path="/api/users"}`.

**Prometheus** (2012, SoundCloud, inspired by Google Borgmon) dominant: pull-based, time-series DB, PromQL query language.

```promql
# Request rate by endpoint
rate(http_requests_total[5m])

# p99 latency
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))

# Error rate %
rate(errors_total[5m]) / rate(requests_total[5m]) * 100
```

Grafana visualize PromQL.

### 3.2. Logs

**Event records**, typically text.

Traditional: unstructured text.
```
2024-01-15 10:23:45 INFO Connected to database
```

Hard to query at scale. grep + awk work for single server, not for thousand.

Modern: **structured log**. JSON:
```json
{
  "time": "2024-01-15T10:23:45Z",
  "level": "INFO",
  "msg": "Connected to database",
  "db_host": "pg-primary",
  "db_name": "users",
  "trace_id": "abc123",
  "user_id": "42"
}
```

Index in backend (Elasticsearch, Loki, CloudWatch Logs Insights). Query by field.

**Log level**: DEBUG, INFO, WARN, ERROR, FATAL. Production typically INFO and up. DEBUG disabled (or sampled).

**Cardinality**: how many distinct value per field. High cardinality (user_id, request_id) expensive to index. Low cardinality (level, region) cheap.

**Volume**: production generate GB/day. Cost significant. Sample or filter low-value log (health check, static asset access).

**Loki** (Grafana, 2019): cheap log store. Index only label (like Prometheus), full text searchable via grep on filtered data. Lower cost than Elasticsearch.

### 3.3. Traces

**Request path across service**. Span = unit of work. Trace = tree of span.

```
Trace abc123:
├── HTTP GET /api/orders (120ms)
│   ├── Auth (10ms)
│   ├── Query users_service (30ms)
│   │   └── SELECT from users (8ms)
│   ├── Query orders_service (50ms)
│   │   ├── SELECT from orders (15ms)
│   │   └── fetch product detail (25ms)
│   │       └── HTTP GET products-service/123 (20ms)
│   └── Serialize JSON (5ms)
```

See entire lifecycle. Identify bottleneck instantly.

**Span**: operation with start, end, duration. Attributes (key-value). Events (point-in-time log within span). Parent-child relationship.

**Trace ID**: unique identifier for entire trace. Propagate across service via HTTP header (W3C Trace Context: `traceparent`, `tracestate`).

**Sampling**: generate trace for 1-10% request (head sampling) or retain interesting (error, slow) trace (tail sampling). Full tracing every request expensive.

**Jaeger** (2017, Uber), **Zipkin** (2012, Twitter), **Tempo** (Grafana), **Honeycomb**, **Datadog APM**. Backend.

**OpenTelemetry** (OTel): standard SDK + protocol (OTLP). Vendor-neutral instrumentation.

## 4. Instrumentation pattern

### 4.1. Auto-instrumentation

Library hook into HTTP server, client, DB driver. Auto-emit span.

Java: OTel Java agent — JVM attach, no code change. Auto-instrument Servlet, JDBC, Kafka, gRPC.

Node.js: `@opentelemetry/auto-instrumentations-node` monkey-patch.

Go: manual (no runtime agent). Most SDK provide middleware.

Auto-instrumentation cover 80% case. Manual for custom business logic.

### 4.2. Manual span

```java
Span span = tracer.spanBuilder("processOrder")
    .setAttribute("order.id", order.getId())
    .setAttribute("order.amount", order.getAmount())
    .startSpan();

try (Scope scope = span.makeCurrent()) {
    // ... work
} catch (Exception e) {
    span.recordException(e);
    span.setStatus(StatusCode.ERROR);
    throw e;
} finally {
    span.end();
}
```

```go
ctx, span := tracer.Start(ctx, "processOrder",
    trace.WithAttributes(
        attribute.String("order.id", order.ID),
        attribute.Int("order.amount", order.Amount)))
defer span.End()

// ... work (use ctx for downstream)
if err != nil {
    span.RecordError(err)
    span.SetStatus(codes.Error, err.Error())
}
```

Context propagate trace ID through call chain. `ctx` in Go, implicit ThreadLocal in Java agent.

### 4.3. Correlation ID

Alternative / complement to full trace: single ID per request.

Generate at edge (load balancer, gateway). Propagate via header `X-Request-ID`. Include in every log.

Grep log by `request_id=abc123` across service. Minimal instrumentation, significant debug power.

### 4.4. Structured log with trace context

Combine:
```json
{"msg":"order placed","order_id":"123","trace_id":"abc","span_id":"def"}
```

Trace view link to log — see events within span.

Modern: **unified observability**. Grafana Explore, Datadog unified. Click span → see related logs → see metric → full context.

## 5. SLI, SLO, SLA

**SLI** (Service Level Indicator): metric measuring service. E.g., p99 latency, error rate.

**SLO** (Service Level Objective): target for SLI. "p99 < 500ms", "error rate < 0.1%".

**SLA** (Service Level Agreement): commitment to customer. Usually SLO - buffer. Legal.

Example:
- SLO: 99.9% success rate.
- SLA to customer: 99.5%.

**Error budget**: 1 - SLO = tolerable "bad time". 99.9% = 43 min/month bad.

Budget drive prioritization: if error budget burn fast, freeze feature, invest reliability. If budget healthy, ship feature aggressively.

Google SRE book popularize this. Widely adopted.

### 5.1. Alerting on SLO

Alert on **error budget burn rate**. E.g., "burning 1 hour's error budget per 5 min" → page.

Better than "CPU > 80%" alert (symptom, not impact).

**Multi-window burn rate** (Google SRE recommend):
- Fast burn: 1h window + 5m window. Catch severe issue.
- Slow burn: 6h window + 30m window. Catch sustained issue.

Page on fast, ticket on slow.

## 6. Cardinality và cost

Observability cost scale with **cardinality** × **volume**.

High cardinality explode storage. `user_id` label on metric: million user = million time-series. Prometheus choke.

Rule:
- **Metrics**: low cardinality label (region, service, endpoint). Not user_id.
- **Logs**: any cardinality OK. Cost scale with volume, not cardinality.
- **Traces**: high cardinality attribute OK (user_id, order_id). Sampling reduce volume.

For user-level debug: trace and log. Metrics is aggregate view.

**Sampling strategy**:
- Head: decide at trace start. Random 1%, or rate-based.
- Tail: collect all span, decide at end. Keep errors, slow, important.
- Deterministic sampling: hash of trace_id. Same trace always same sample decision across service.

Tail sampling expensive (buffer all span). Head sampling miss interesting trace. Hybrid: head + force-keep error via client flag.

## 7. Debugging workflow

Real incident:

**T=0**: PagerDuty alert — "API error rate > 1% in us-east-1".

**T+1 min**: on-call check Grafana dashboard.
- Error rate: 5%, up from 0.1%.
- Endpoint `/api/checkout` affected.
- Duration p99 from 100ms to 2s.

**T+3 min**: drill down.
- Metric `db_query_duration_seconds` spike.
- Specific: query on `orders` table.

**T+5 min**: log search.
- `level=ERROR service=checkout last 10m` → many "connection timeout" errors.
- `db_host=pg-primary` in all error.

**T+8 min**: trace view.
- Sample error trace.
- See DB call 5s, then timeout.
- DB span attribute: `query="SELECT ... FROM orders WHERE user_id = $1 AND status = 'pending'"`.

**T+10 min**: DB side.
- `pg_stat_activity` show many query waiting on lock.
- Single long-running DELETE on orders table holding lock.

**T+12 min**: identify — bad migration deploying. Cancel.

**T+15 min**: query resume, latency drop, error rate normalize.

**Postmortem**: fix migration to avoid long lock. Add alert on pg_locks_pending. Canary deploy migration.

Without observability: find would take hours, possibly days.

## 8. OpenTelemetry

OTel is the convergence point:

- **API**: vendor-neutral. Code use OTel API.
- **SDK**: reference implementation.
- **Protocol (OTLP)**: standard transport to backend.
- **Collector**: agent, receive OTLP, transform, forward to multiple backend.

Benefit:
- Switch backend (Jaeger → Honeycomb → Datadog) without code change.
- Multiple backend simultaneously (metrics to Prometheus, trace to Jaeger).
- Standard semantic convention (attribute names).

CNCF graduated project. Supported by most vendor.

Collector deployment:
- Agent (per host/container): receive, batch, forward.
- Gateway (per cluster): aggregate, sample, enrich.

## 9. Observability stack example

Production Kubernetes cluster:

**Metrics**:
- Prometheus scrape `/metrics` endpoint every 15s.
- Kube-state-metrics for cluster object.
- Node exporter for host.
- cAdvisor for container.
- Push metrics from app (OTel SDK → Prometheus).

**Logs**:
- Fluent Bit DaemonSet read container log (`/var/log/containers/*.log`).
- Forward to Loki (or Elasticsearch).
- Loki keyed by labels (namespace, pod, container).

**Traces**:
- App instrumented with OTel SDK.
- Send OTLP to OTel Collector.
- Collector tail-sample (keep all error, 1% success).
- Forward to Tempo (or Jaeger).

**Dashboard**:
- Grafana unified view.
- Prometheus (metrics) + Loki (log) + Tempo (trace) data source.
- Trace ID link metric → log → trace.

**Alert**:
- Alertmanager on Prometheus.
- Rule: SLO burn rate.
- Route to PagerDuty / Slack.

## 10. Kết nối với các phần khác

Khi đọc **Kafka** (chương 22-23), lag metric (`records-lag-max`) critical. Dashboard essential.

Khi đọc **Postgres** (chương 26), `pg_stat_*` view metric source. Slow query log.

Khi đọc **Kubernetes** (chương 33), pod metric, event stream, kubectl describe output.

Khi đọc **CDN** (chương 35), edge log, cache hit rate.

Khi đọc **Nginx** (chương 34), access log structured JSON critical.

Every system in book has observability angle. Production engineer spend majority time looking at dashboards, logs, traces — not writing code.

---

Observability is differentiator between production engineer who sleep at night and one who firefight. Investment early pay dividend forever.

Rules:
1. **Instrument from day 1**. Retrofit 10× harder.
2. **Correlation ID always**. Trace propagate through header. Log include.
3. **SLO-driven alert**. Not CPU threshold.
4. **Sample smart**. Keep interesting trace (error, slow). Head-sample rest.
5. **Structured log**. JSON. Indexable.
6. **Dashboard for every service**. Ownership clear.
7. **Postmortem every incident**. Update runbook, alert, instrumentation.

Observability is culture plus tool. Without culture (actually looking, actually fixing), dashboard unused. Without tool, culture frustrated.

Good news: tooling mature. OpenTelemetry + Grafana stack free open-source. Cloud managed service available.

Cost: 5-10% compute overhead for instrumentation. 1-5% of data budget for storage. Cheap vs downtime cost.

Observability transformation: from "production is black box" to "production is glass box". Clarity. Confidence. Ability act on data, not guess.

Decade 2020s is observability decade for ngành. Every company adopt. Those who don't → eventually surprised by outage without clue. Those who do → ship faster, sleep better, customer happier.
