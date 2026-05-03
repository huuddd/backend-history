# 25 — Tại sao Database tồn tại

## 1. Bối cảnh lịch sử: từ file đến relational

Trước database, data ở trong file. Mỗi ứng dụng có format riêng. Muốn query: đọc file, parse, filter trong code. Muốn share giữa ứng dụng: agree on format, hope no one breaks it. Muốn concurrent access: file lock, hope no deadlock. Muốn crash recovery: rebuild from backup, hope backup recent.

Những năm 1960, IBM's **IMS** (Information Management System) introduce hierarchical database cho Apollo program. Data as tree. Query navigate tree. Efficient cho specific pattern, rigid cho khác.

Năm 1970, **Edgar F. Codd** tại IBM San Jose Research Lab công bố paper "**A Relational Model of Data for Large Shared Data Banks**". Ý tưởng cách mạng: **data là tập hợp của relation (table)**, query qua algebra (set operations). User không care physical storage — logical model tách khỏi physical.

Codd initially không được IBM support — IBM đang bán IMS. Nhưng academia và Larry Ellison (Oracle, 1977) adopt. System R (IBM, 1974-1979) prove feasibility. **SQL** (Structured Query Language) emerge. Năm 1980s, relational database thắng: Oracle, IBM DB2, Sybase, Ingres, Microsoft SQL Server. Postgres (1986) và MySQL (1995) free/open-source.

Năm 2000s, web scale ép nứt model. Google BigTable (2006), Amazon Dynamo (2007) chọn **NoSQL** — sacrifice relational for scale. MongoDB (2009), Cassandra (2008), Redis (2009) — mỗi cái một trade-off.

Năm 2015+, **NewSQL** hoặc **distributed SQL** — CockroachDB, TiDB, Spanner, YugabyteDB — cố gắng scale của NoSQL với consistency của SQL. Postgres ecosystem extend với Citus (sharding), Timescale (time-series).

Năm 2024: **relational vẫn default**. 50 năm sau Codd, SQL vẫn thắng cho đa số use case. NoSQL tồn tại cho niche. Relational winner về longevity.

## 2. Vấn đề cốt lõi: bốn tính chất tạo nên database

**ACID** — acronym từ 1983 (Gray, Reuter):

**Atomicity**: transaction hoặc thành công toàn bộ hoặc không gì cả. "Transfer money from A to B" — deduct A và credit B atomic. Crash giữa chừng: rollback, cả hai không đổi.

**Consistency**: transaction giữ invariant. Sum of balance không đổi sau transfer. Foreign key, unique, check constraint enforced.

**Isolation**: concurrent transaction không see each other's uncommitted state. Level:
- Read uncommitted (dirty read OK).
- Read committed (no dirty, phantom OK).
- Repeatable read (no phantom in single row).
- Serializable (no anomaly at all).

Strict isolation cost performance. Each level trade-off.

**Durability**: once committed, persist. Crash → restart → data still there. Require disk sync (fsync), WAL.

Database tồn tại vì **viết ACID code manually từ file là impossible in practice**. Even simple concurrent counter on file require lock file + careful fsync + read-modify-write. Scale to million row, complex transaction — nghìn lines of boilerplate. Database encapsulate ACID correctness in platform.

## 3. Cơ chế: các thành phần database

### 3.1. Storage engine

Physical layer: cách data trên disk.

**Row-oriented** (Postgres, MySQL InnoDB, Oracle): row lưu together. Good for OLTP (single-row access).

**Column-oriented** (ClickHouse, DuckDB, BigQuery): column lưu together. Good for OLAP (aggregate over column).

**Key-value** (LMDB, RocksDB): byte key → byte value. Low-level primitive, build other DB on top.

**Document** (MongoDB, CouchDB): nested JSON/BSON. Flexible schema, index on nested field.

Most RDBMS use **B-tree** or **B+ tree** for indexes. Page-oriented (4KB-16KB page). Traversal O(log N).

**LSM-tree** (RocksDB, Cassandra, ScyllaDB): write-optimized. Writes go to memtable (in-memory), flush to SSTable on disk. Background compact merge SSTable. Read may check multiple level. Trade read amplification for write throughput.

Choice: write-heavy → LSM. Read-heavy → B-tree.

### 3.2. Query processor

Parse SQL → **AST** (abstract syntax tree).

Semantic check: table exist? column exist? permission?

**Query planner** generate logical plan (relational algebra tree).

**Optimizer** cost-based (CBO) or rule-based (RBO). Choose join order, index to use, etc. Use statistics (row count, distinct value, histogram) to estimate cost.

**Executor** run plan. For each operator (scan, join, filter, aggregate), pipeline row-by-row or batch.

Why optimizer matter: query `SELECT * FROM a JOIN b ON ...` có thể 100× slower hoặc faster tùy join order. Optimizer do this invisibly.

### 3.3. Transaction manager

Coordinate concurrent transaction. Two main approach:

**Pessimistic locking**: acquire lock before read/write. Conflict wait. Simple but deadlock risk.

**Optimistic (MVCC)**: each row have multiple version. Transaction see snapshot. Write create new version. Conflict detect at commit. Postgres, Oracle use.

Deadlock detection: graph of "who wait for whom". Cycle = deadlock. Kill one transaction.

### 3.4. WAL và recovery

**Write-Ahead Log (WAL)**: before modify data page, write change to log. WAL sequential (fast). Data page can be async flushed.

Crash recovery:
1. On start, scan WAL from last checkpoint.
2. Redo: apply WAL entry to data pages (ensure committed changes persist).
3. Undo: rollback uncommitted transactions (in row-based DB with undo log; Postgres MVCC handle via visibility rules).

**Checkpoint**: periodically flush dirty pages + mark WAL position. Limit recovery time (replay from last checkpoint only).

Durability = commit wait WAL fsync. No WAL fsync → data loss on crash. fsync per commit là bottleneck của OLTP DB performance.

### 3.5. Replication

**Sync replication**: primary wait replica ack before commit. Durability higher. Latency +RTT.

**Async replication**: primary commit locally, replica catch up eventually. Low latency. Potential loss if primary fail.

**Quorum**: write to N/2+1 replica, read from N/2+1. Consistency via overlap. Dynamo, Cassandra use.

Logical vs physical replication:
- Physical: byte-level, WAL shipping. Identical replica.
- Logical: row change level. Cross-version compatible, selective table.

### 3.6. Index

Without index: table scan O(N).

B-tree index: sorted tree on column. O(log N) lookup, range scan efficient.

Hash index: O(1) lookup equality, no range.

Bitmap index: for low-cardinality column (e.g., gender, status). Compressed bit vector per distinct value.

Inverted index: for text. Word → list of doc ID. Elasticsearch, Postgres `tsvector`.

**Covering index**: index include all column query need. Index-only scan, no table access.

**Partial index**: `CREATE INDEX ... WHERE active = true`. Smaller, faster for common filter.

Trade-off: index speed up read, slow down write (update index on INSERT/UPDATE/DELETE). Disk space.

Rule: index high-selectivity column + those in WHERE clause. Over-index → write slow. Under-index → read slow. Tune based on actual query.

## 4. Các loại database chính

### 4.1. OLTP (Online Transaction Processing)

Characteristic: many small transaction (insert, update single row), low latency.

Examples: Postgres, MySQL, Oracle, SQL Server, CockroachDB, Spanner.

Use case: banking, e-commerce, social app primary store.

Metric: TPS (transactions per second), p99 latency.

### 4.2. OLAP (Online Analytical Processing)

Characteristic: few large query, scan GB-TB of data, aggregate.

Examples: ClickHouse, Snowflake, BigQuery, Redshift, DuckDB (embedded).

Use case: business intelligence, dashboard, reporting.

Optimization: columnar storage, compressed, massively parallel.

### 4.3. Key-Value

Simple map: key → value. Fastest.

Examples: Redis (in-memory), DynamoDB, Cassandra (wide-column), etcd, Consul.

Use case: cache, session, config, feature flag.

### 4.4. Document

Schema-less nested JSON.

Examples: MongoDB, Couchbase, RavenDB.

Use case: content management, variable schema, nested data.

### 4.5. Graph

Node + edge. Query traversal (friends of friends, shortest path).

Examples: Neo4j, ArangoDB, Amazon Neptune.

Use case: social network, recommendation, fraud detection, knowledge graph.

### 4.6. Time-series

Optimized for timestamp-ordered data.

Examples: InfluxDB, TimescaleDB, Prometheus (metric), Victoria Metrics.

Use case: monitoring, IoT, finance.

### 4.7. Search

Full-text, relevance ranking.

Examples: Elasticsearch, OpenSearch, Solr, Meilisearch.

Use case: site search, log analysis, document search.

### 4.8. Vector

Similarity search on high-dimensional vector (embedding).

Examples: Pinecone, Weaviate, Milvus, Qdrant, pgvector (Postgres).

Use case: semantic search, RAG (retrieval-augmented generation for LLM), recommendation.

**Polyglot persistence**: modern system use multiple DB type. Postgres for primary, Redis for cache, Elasticsearch for search, Pinecone for embedding. Complexity vs specialization trade-off.

## 5. Trade-off cơ bản

### 5.1. Consistency vs Availability (CAP)

Brewer's CAP theorem: partition tolerance is given (network will fail). Choose C or A.

**CP systems**: Postgres with sync replication, HBase, etcd, MongoDB (with majority write concern). Prefer reject request over serve stale. Strict consistency.

**AP systems**: Cassandra, DynamoDB (default), Couchbase. Prefer serve data (possibly stale) over fail. Eventual consistency.

Reality: no system purely C or A. Spectrum. "CAP" is simplification; "PACELC" refine (trade during Partition, also during non-Partition between Latency and Consistency).

### 5.2. ACID vs BASE

**ACID**: Atomicity, Consistency, Isolation, Durability. Strong. Relational default.

**BASE**: Basically Available, Soft state, Eventually consistent. NoSQL pattern. Trade consistency for scale.

Not either-or. Many NoSQL now offer configurable consistency (Cassandra QUORUM, DynamoDB strong read).

### 5.3. Normalize vs Denormalize

Normalized: each fact one place. Foreign key link table. Update once, consistent.

Denormalized: redundant copy for query speed. Join eliminated. Update must sync all copy (or stale).

Rule: start normalized. Denormalize specific query hotpath. Premature denormalization causes bug.

## 6. Entry point: choosing database for a service

Scenario: build e-commerce platform.

**Orders**: need ACID (payment, inventory). SQL default. Postgres.

**Product catalog**: read-heavy, need search (name, description, facet). Postgres + Elasticsearch replica. Or MongoDB + search.

**User session**: fast read/write, ephemeral. Redis.

**Product images blob**: object storage. S3 / MinIO.

**Shopping cart**: semi-durable, per user. Redis with AOF, or DynamoDB.

**Analytics (page view, click)**: high write volume, aggregate queries. Kafka → ClickHouse. Not OLTP.

**Recommendation embedding**: vector similarity. Pinecone or pgvector.

**Config / feature flag**: small, read-heavy, durable. etcd or Consul, or Postgres with cache.

8+ data store. Each optimized for workload. Operation complexity high but each simple.

Monolith alternative: Postgres for everything. Scale limit ~10K TPS, but simpler. Early stage sensible.

## 7. Kết nối với các phần khác

Khi đọc **Postgres Internals** (chương 26-27), apply concepts here: B-tree, WAL, MVCC — concrete implementation.

Khi đọc **Redis** (chương 28-29), fundamentally different: single-thread, in-memory, data structure as primary model.

Khi đọc **Object Storage / MinIO** (chương 30), S3 là đối lập với relational — flat namespace, immutable, eventually consistent. Complement không thay thế.

Khi đọc **CAP Theorem** (chương 37), formal treatment. Apply to database choice and architecture.

Khi đọc **Observability** (chương 38), DB metrics crucial: connection count, slow query, replication lag, cache hit rate. DB is usually bottleneck.

---

Database 50 năm vẫn là trung tâm mỗi ứng dụng. Mọi feature state-ful đều hit database. Mọi outage major thường trace back to database.

Rule ngành:
1. **Default SQL**. Postgres cho mới starting. Upgrade chỉ khi chứng minh scale limit.
2. **Normalize first, denormalize surgical**. Premature denormalization bug factory.
3. **Know your workload**. Read-heavy, write-heavy, analytical, mixed — driver cho tech choice.
4. **Cache liberally**. DB là source of truth. Cache reduce load to DB.
5. **Monitor everything**. Slow query log, connection pool, lock wait, replication lag — dashboard required.

Database là abstraction cao nhất bạn dùng hằng ngày mà hiếm ai hiểu sâu internals. Chapter tiếp theo xuống từng cái — Postgres, Redis, MinIO — để demystify.

Khi ngày tồi tệ đến và production query hang không rõ nguyên nhân, người hiểu internal fix trong phút; người chỉ biết ORM loay hoay giờ. Biết database là biết bottleneck của hệ thống. Không có shortcut.
