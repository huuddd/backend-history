# 26 — PostgreSQL Internals

## 1. Bối cảnh lịch sử: từ Ingres đến Postgres hiện đại

Năm 1973, **Michael Stonebraker** tại UC Berkeley bắt đầu project **Ingres** — research database tiên phong relational. Commercial spin-off năm 1980s.

Năm 1986, Stonebraker khởi động project kế tiếp: **Postgres** (Post-Ingres). Mục tiêu: extend relational với object-relational features — user-defined type, inheritance, function. Research project đến 1994.

Năm 1995, Andrew Yu và Jolly Chen thay query language sang SQL. Tên thành **PostgreSQL**. Hình thành community-driven project. Release 6.0 năm 1997.

Từ 1997, Postgres release version đều đặn. Mỗi version add major feature:
- 7.x (2000-2003): WAL, foreign keys, tablespace.
- 8.x (2005-2008): savepoint, 2PC, autovacuum, Windows native.
- 9.x (2010-2015): streaming replication, hot standby, JSON, FDW (foreign data wrapper), logical replication.
- 10-17 (2017-2024): declarative partitioning, parallel query, logical replication production, MERGE, incremental sort, SQL/JSON.

Năm 2024: Postgres là **most loved database** in StackOverflow survey 4 năm liên tiếp. Adoption skyrocket — AWS Aurora Postgres, Google Cloud SQL, Supabase, Neon. Postgres trở thành default cho startup và enterprise mới.

Tại sao thắng: combination của **feature completeness + SQL standard compliance + extensibility + commercial-friendly license + không có corporate bài bác**. MySQL (Oracle own) bị perception issue. Oracle, SQL Server commercial. Postgres trung lập, community-governed, đủ mạnh cho mọi workload non-trivial.

## 2. Vấn đề cốt lõi: ACID trên hardware không tin được

Postgres phải đảm bảo:
1. **Durability** trên disk có thể fail.
2. **Atomicity** với crash bất kỳ lúc nào.
3. **Isolation** với hàng ngàn concurrent connection.
4. **Consistency** với constraint, trigger, foreign key.

Add on thực tế:
5. **Replication** async/sync cho HA.
6. **Performance** — throughput, latency, concurrency.
7. **Extensibility** — custom data type, index, function.

Mỗi target là engineering challenge. Postgres code ~1.5M dòng C, accumulated 30+ năm.

## 3. Cơ chế

### 3.1. Process architecture

Postgres là **process-per-connection**. Master process **postmaster** listen port, fork process cho mỗi connection (backend process).

```
postmaster (main process)
├── backend 1 (handle connection 1)
├── backend 2 (handle connection 2)
├── wal writer (async WAL flush)
├── checkpointer (periodic checkpoint)
├── autovacuum launcher + workers
├── background writer (flush dirty page)
├── stats collector (query stats)
├── logical replication workers
└── ...
```

Process-per-connection:
- Pro: isolation (one backend crash, others safe), simple concurrency model.
- Con: process creation expensive, ~2-10ms per connection. High overhead for many short-lived connection.

Standard solution: **PgBouncer** connection pooler in front. Client connect to PgBouncer (fast), PgBouncer multiplex onto backend connection.

### 3.2. Storage: table, tuple, page

Table = set of **page** (default 8KB). Page contain **tuple** (row).

```
Page layout:
┌────────────────────────┐
│ Page header (24 bytes)  │
├────────────────────────┤
│ Item pointer array      │ ← offset, length of each tuple
│ ...                     │
├────────────────────────┤
│ Free space              │
├────────────────────────┤
│ Tuple N                 │
│ Tuple N-1               │
│ ...                     │
│ Tuple 1                 │
└────────────────────────┘
```

Tuple contain:
- Header (23 bytes): xmin (creating txn), xmax (deleting txn), null bitmap, attributes.
- Data: column values.

When INSERT: allocate tuple in page with free space, write xmin = current txid.

When UPDATE: **don't overwrite**. Insert new tuple with xmin = new txid, old tuple xmax = current txid. Two versions of row.

When DELETE: mark tuple xmax = current txid. Not physically removed.

**Multi-Version Concurrency Control (MVCC)**: never overwrite, always append new version. Readers see old version, writers create new version. No read-write lock conflict.

### 3.3. Buffer pool (shared_buffers)

In-memory cache of disk page. Default `shared_buffers=128MB`, production typically 25% RAM.

Pages requested via `buffer_manager`:
1. Hash lookup: page in buffer?
2. Hit: return pointer.
3. Miss: find free buffer (or evict via clock sweep algorithm), read page from disk, insert, return.

Dirty pages: modified pages. Background writer + checkpointer flush dirty pages to disk.

LRU-like algorithm "**clock sweep**": each buffer has usage count 0-5. Clock hand walk around, decrement; when count = 0, evictable. Balance recency and access frequency.

OS page cache below buffer pool: double cache actually. Postgres reads go through both. Large buffer pool reduce OS cache benefit. Tune: typically `shared_buffers` 25%, let OS cache rest.

### 3.4. WAL — Write-Ahead Log

Every modify write WAL record first. Format:
```
WAL record:
  xid (transaction ID)
  resource manager (heap, btree, gin, ...)
  operation (INSERT, UPDATE, DELETE, ...)
  data (actual change)
  CRC checksum
```

Transaction flow:
1. `BEGIN` — transaction start, assign xid.
2. Each statement modify data:
   - Read page into buffer pool.
   - Modify buffer.
   - Append WAL record.
3. `COMMIT`:
   - Write COMMIT record to WAL.
   - **fsync WAL** to disk — durability guarantee.
   - Mark transaction committed in `pg_xact`.
4. Return success to client.

Data page itself may not be flushed yet — stay dirty in buffer pool. Checkpointer flush later.

Why WAL first: crash after WAL fsync but before page flush → on restart, replay WAL, apply to page. Data consistent.

Crash after commit: ACK already sent to client, but process die. Client thinks committed. On recovery, WAL contains COMMIT record → replay → data consistent. Client's perception correct.

`synchronous_commit`:
- `on` (default): wait WAL fsync. Most durable.
- `off`: WAL write but not fsync. Possible loss of recent commit (seconds). Still consistent.
- `local`, `remote_apply`, `remote_write`: for replication scenario.

### 3.5. Checkpoint

Periodically (default every 5 min or when WAL accumulate > `max_wal_size`): flush all dirty pages to disk, write checkpoint record to WAL.

Purpose: limit recovery time. On restart, only replay WAL since last checkpoint.

Trade-off: frequent checkpoint → low recovery time, high IO burst. Infrequent → faster normal operation, slower recovery.

`checkpoint_timeout`, `max_wal_size`, `checkpoint_completion_target` tune.

### 3.6. Autovacuum

MVCC leave dead tuple (deleted/old version). Dead tuple accumulate → bloat → query slow (scan dead tuples), disk grow.

**VACUUM** reclaim dead tuple space. `autovacuum` daemon invoke automatically when dead tuple ratio exceed threshold.

VACUUM:
- Scan table, identify dead tuple (xmax committed + not visible to any snapshot).
- Mark space as free.
- Update visibility map, free space map.

**VACUUM FULL**: rewrite entire table, remove bloat. Require exclusive lock. Blocking. Use rarely (during maintenance window).

**Autovacuum tuning** is production pain point. Large table + high churn → autovacuum can't keep up → bloat. Multiple config knob per table.

### 3.7. Transaction ID wraparound

xid is 32-bit. ~4 billion transactions before wraparound.

If wraparound happen without vacuum: transaction "in the future" (actually past) become visible to current. Corruption.

VACUUM also **freeze** old tuple: mark xmin as "frozen" (always visible). Prevent wraparound problem.

If autovacuum fail for too long, Postgres **force stop accepting writes** when getting close to wraparound. Emergency mode. Catastrophic if not maintained.

Watch: `pg_stat_activity`, `pg_catalog.pg_database`. Queries like "age of oldest xid".

### 3.8. Indexes

**B-tree**: default, ordered, range + equality, most columns.

**Hash**: equality only, useful for specific case.

**GIN** (Generalized Inverted Index): for composite value like array, JSONB, tsvector.

**GiST** (Generalized Search Tree): for geospatial (PostGIS), text search.

**BRIN** (Block Range Index): for very large tables with natural ordering (time-series). Index store min/max per block range. Small, effective for range scan.

**Partial**: `CREATE INDEX ... WHERE active`.

**Expression**: `CREATE INDEX ... ON users(lower(email))`.

**Covering** (INCLUDE clause): store additional columns in index, enable index-only scan.

### 3.9. Query planner

Postgres planner is cost-based (CBO).

For query:
```sql
SELECT * FROM orders o
JOIN users u ON o.user_id = u.id
WHERE u.country = 'VN'
  AND o.status = 'paid';
```

Planner consider:
- Which index to use?
- Nested loop join, hash join, or merge join?
- Scan order: users first or orders first?

Cost = estimated CPU + IO. Optimizer try many plan, pick cheapest.

Statistics crucial. `ANALYZE` (manual) or autovacuum analyze — update row count, distinct value, MCV (most common value), histogram. Planner use stats to estimate.

Stale stats → bad plan → slow query. `ANALYZE` after bulk load.

**EXPLAIN** show plan. **EXPLAIN ANALYZE** run query, show actual timing. Essential tool.

```
EXPLAIN ANALYZE SELECT ...;

Hash Join  (cost=3.45..10.20 rows=100 width=128) (actual time=0.5..2.1 rows=95 loops=1)
  Hash Cond: (o.user_id = u.id)
  ->  Seq Scan on orders o  (cost=0..5.50 rows=500 width=64) (actual time=0.01..0.5 rows=500 loops=1)
        Filter: (status = 'paid'::text)
  ->  Hash  (cost=2.50..2.50 rows=50 width=64) ...
        ->  Seq Scan on users u  ...
              Filter: (country = 'VN'::text)
```

Read cost, actual time, rows. Gap between estimated and actual row = stats issue.

## 4. Trade-off và quyết định thiết kế

### 4.1. Process-per-connection cost

Max connection typical 100-500. Beyond → memory exhaust (each backend ~10MB).

For 10K concurrent user → **connection pooler**:
- **Transaction pooler** (PgBouncer): backend reuse after each transaction. Most connection share few backend. Limit: no session-level feature.
- **Session pooler**: 1:1 mapping within pool duration. Less share.

Modern alternative: `pg_bouncer` + `pg_wal` replication. Or use cloud managed service (Aurora, Neon) which abstract this.

### 4.2. MVCC cost

Pro: read-write don't block. Readers see consistent snapshot.

Con: bloat. Every UPDATE create new tuple. Heavy update → table grow, even without new data.

Classic case: one row updated rapidly (counter, session, hot key). Row bloated, index bloated. Mitigation:
- `HOT (Heap-Only Tuple)` update: if no indexed column change, new tuple stored in same page, old tuple linked to new. Index not updated. Efficient.
- Still accumulate dead tuple. Autovacuum must keep up.

Anti-pattern: frequent UPDATE on same row → contention, bloat. Better: log event, aggregate offline.

### 4.3. Foreign key: correctness vs performance

FK enforce referential integrity. INSERT to child verify parent exist. DELETE parent cascade or restrict.

Cost:
- Each INSERT do extra lookup.
- DELETE parent require scan child (if ON DELETE CASCADE) or check (if RESTRICT).

Large scale: some disable FK for write throughput, enforce at app layer. Controversial — risk corrupt state.

Rule: enable FK unless specific performance issue. Correctness compound.

### 4.4. JSONB — flexibility vs performance

`JSONB` column store JSON in binary format. Indexable via GIN.

Pro: flexible schema, no ALTER TABLE, JSON operations.

Con:
- Slower than column for frequent access (parse JSONB each read).
- Larger storage (no column compression).
- No constraint on nested structure.

Rule: structured data → columns. Truly variable schema or sparse → JSONB. Hybrid common.

## 5. Entry point: a query's journey

```sql
SELECT email FROM users WHERE id = 42;
```

1. **Connection**: client send over TCP. Backend process handle (existing or newly forked).
2. **Parse**: SQL → AST. Lex, yacc (bison) grammar.
3. **Analyze**: resolve table/column name. Check permission.
4. **Rewrite**: apply rule (view expansion).
5. **Plan**: generate execution plan. For simple PK lookup:
   - Index scan on `users_pkey` (B-tree).
6. **Execute**:
   - B-tree lookup: traverse tree (3-5 level for million rows). Each node = page.
   - Page in buffer pool? Hit: fast. Miss: read from disk.
   - Reach leaf, get tuple pointer (page number, offset).
   - Read tuple page into buffer pool.
   - Check visibility (xmin/xmax vs current snapshot).
   - Extract email column.
7. **Return**: format result in wire protocol, send to client.

Time: sub-millisecond typical for indexed lookup with cached page. Disk access adds 100μs-10ms.

## 6. Kết nối với các phần khác

Khi đọc **Postgres MVCC** (chương 27), detail về transaction isolation, snapshot, serializable.

Khi đọc **Kafka** (chương 21-22), so sánh: Postgres WAL là Kafka log at smaller scale. Stream WAL to replica = Kafka partition replication.

Khi đọc **Java JDBC** hoặc **Go database/sql**, connection pool, prepared statement, transaction API — map to Postgres process model.

Khi đọc **Docker** (chương 31), run Postgres in container: volume mount for data, configure memory limit for shared_buffers.

Khi đọc **Kubernetes StatefulSet** (chương 33), Postgres HA deploy: replication, failover với Patroni, Stolon, cloud-native-pg.

Khi đọc **Observability** (chương 38), Postgres metric: pg_stat_* views, slow query log, connection count, replication lag, bloat.

---

Postgres là thành tựu engineering 40 năm. Code base to, but logic coherent — mỗi subsystem address một khía cạnh ACID. Learning Postgres internal giống unpacking 40 năm distributed systems research.

Ngày mà production query đi từ 1ms lên 1s và không có code change, bạn sẽ xuống layer này. Query planner stats out of date? Autovacuum fail? Bloat? Index missing? Lock wait? Connection pool exhaustion?

Mỗi cái có diagnosis. Mỗi cái trong Postgres docs — dày cỡ 3000+ trang, community-maintained. Reading Postgres docs là một trong những education best cho backend engineer.

Postgres thắng vì nó **đủ mạnh cho 99% use case** và **đủ stable để tin tưởng**. Không có flavor mới của tháng. Boring, battle-tested, ever-improving. Choice safest cho next 10 năm.
