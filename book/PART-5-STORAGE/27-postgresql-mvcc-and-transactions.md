# 27 — PostgreSQL MVCC và Transactions

## 1. Bối cảnh lịch sử: tránh lock contention ở cluster lớn

Những năm 1970, database truyền thống dùng **locking** cho isolation. Reader acquire shared lock, writer acquire exclusive lock. Mutual exclusion qua lock table.

Vấn đề: reader block writer, writer block reader. **Read-write contention** là bottleneck classic. Một long-running report SELECT có thể block INSERT hàng phút.

Năm 1978, Philip Bernstein và Nathan Goodman công bố paper về **Multi-Version Concurrency Control (MVCC)**. Ý tưởng: **đừng overwrite; giữ nhiều version của row**. Reader see old version (snapshot at transaction start), writer create new version. Không conflict.

Oracle adopt MVCC năm 1984. Postgres từ đầu (1986). MySQL InnoDB từ 2001. SQL Server add "snapshot isolation" năm 2005.

Ngày nay: **MVCC là default** trong DB hiện đại. Cost: dead tuple, need vacuum. Gain: dramatic concurrency improvement. Trade-off worthwhile cho 99% workload.

## 2. Vấn đề cốt lõi: isolation nghĩa là gì thực sự

SQL standard define bốn isolation level:

**Read Uncommitted**: thấy uncommitted write của txn khác (dirty read).

**Read Committed**: chỉ thấy committed. Nhưng lần đọc lại có thể thấy khác (non-repeatable read).

**Repeatable Read**: trong cùng txn, đọc cùng row → cùng value (mỗi lần). Nhưng range query có thể thấy row mới (phantom).

**Serializable**: execute như thể txn chạy sequential (one-at-a-time).

Postgres implement:
- Read Uncommitted = Read Committed (không có dirty read thực sự).
- Read Committed (default).
- Repeatable Read = Snapshot Isolation. Nhưng actually prevent phantom via snapshot (not SQL standard strict).
- Serializable = Serializable Snapshot Isolation (SSI).

Anomaly ngoài standard:
- **Write Skew**: two txn read overlapping data, update disjoint, both commit, invariant violated. Serializable prevent, weaker not.
- **Lost Update**: A read X=5, B read X=5, A write X=6, B write X=6. Should be X=7 (both +1). One update lost.

Isolation level ảnh hưởng correctness. Choose wisely.

## 3. Cơ chế MVCC trong Postgres

### 3.1. Transaction ID và snapshot

Mỗi transaction có **xid** (transaction ID) khi modify data. xid monotonic increasing 32-bit.

Mỗi tuple có header:
- `xmin`: xid của transaction tạo tuple.
- `xmax`: xid của transaction xóa/update tuple (0 nếu live).

Txn bắt đầu nhận **snapshot**:
```
snapshot = {
  xmin: lowest active xid,
  xmax: next xid,
  xip: list of active xid at snapshot time,
}
```

Tuple visible tới snapshot if:
- `tuple.xmin < snapshot.xmax`
- `tuple.xmin` not in `snapshot.xip` (not active at snapshot time)
- `tuple.xmin` committed (check `pg_xact`)
- `tuple.xmax` = 0 or `tuple.xmax > snapshot.xmax` or `tuple.xmax` in xip or not committed

Logic complex nhưng deterministic. Each reader check visibility for each tuple.

### 3.2. Isolation level implementation

**Read Committed**: **new snapshot per statement**. Each statement see latest committed data.

```sql
BEGIN;
SELECT * FROM users WHERE age > 30;  -- snapshot #1
-- another txn commit INSERT
SELECT * FROM users WHERE age > 30;  -- snapshot #2, see new row
COMMIT;
```

**Repeatable Read** (Snapshot Isolation): **one snapshot per transaction**. All reads see same view.

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT * FROM users WHERE age > 30;  -- snapshot at BEGIN
-- another txn commit
SELECT * FROM users WHERE age > 30;  -- same result
COMMIT;
```

If RR txn write data modified by another committed txn → conflict → error. Client retry.

**Serializable**: snapshot isolation + **SSI algorithm** detect dependency cycle.

Background:
- Read-write dependency: RW between txn A (read) and txn B (write same data).
- Write-read dependency: WR.
- Serializable schedule exist iff dependency graph acyclic.

Postgres track dependency at runtime. Detect cycle → abort one txn. Client retry.

Cost: tracking overhead, false positive (abort txn even if no actual conflict).

### 3.3. Update và HOT

Simple UPDATE path:
1. Read tuple into buffer pool.
2. Mark old tuple xmax = current_txid.
3. Insert new tuple version xmin = current_txid.
4. Update index pointer from old to new (if indexed column changed).
5. WAL record.

**HOT (Heap-Only Tuple)** optimization: if no indexed column changed:
1. Skip index update.
2. New tuple in same page as old (if space).
3. Old tuple has pointer `ctid` to new tuple.

Index still point to old tuple; reader follow `ctid` chain to find current version. Reduce index bloat.

HOT fail if:
- Indexed column changed.
- Page full — insert on different page.

**Fill factor** config: reserve space on page for future HOT update. `ALTER TABLE ... SET (fillfactor=70)` — pages 70% full initial, 30% for updates. Helpful for update-heavy table.

### 3.4. Lock types

Even with MVCC, some locks needed:

**Row-level locks**:
- `FOR UPDATE`: acquire exclusive lock on row. Block other `FOR UPDATE` and UPDATE/DELETE on same row.
- `FOR NO KEY UPDATE`: weaker, allow concurrent `FOR UPDATE` from child table (foreign key).
- `FOR SHARE`: shared lock. Multiple readers, no writer.
- `FOR KEY SHARE`: weakest share.

Row lock stored in tuple header (`xmax` field used as lock holder).

**Table-level locks**:
- `ACCESS SHARE` (SELECT): compatible with others except `ACCESS EXCLUSIVE`.
- `ROW EXCLUSIVE` (INSERT/UPDATE/DELETE): compatible with SELECT.
- `SHARE`: block write.
- `EXCLUSIVE`: block all.
- `ACCESS EXCLUSIVE` (DROP, TRUNCATE, ALTER): block everything.

`ALTER TABLE ADD COLUMN` traditionally take ACCESS EXCLUSIVE — long block. Modern Postgres (11+) optimize: adding column with DEFAULT no longer rewrite table if default is constant — instant.

**Advisory lock**: user-defined lock identified by integer. Use for cross-transaction coordination.

### 3.5. Deadlock detection

Transaction A hold lock on row1, want row2. B hold row2, want row1. Deadlock.

Postgres deadlock detector run every `deadlock_timeout` (default 1s). Build wait-for graph, find cycle, kill one transaction with minimal work done.

Frequent deadlock → review query pattern. Access lock in consistent order (e.g., always lower ID first). Avoid long transaction.

### 3.6. Explicit LOCK TABLE

```sql
BEGIN;
LOCK TABLE accounts IN SHARE MODE;
SELECT ...;
COMMIT;
```

Manually acquire stronger lock. Rarely needed — MVCC sufficient most case.

Use case: consistent backup, bulk operation requiring no concurrent write.

## 4. Practical patterns

### 4.1. Optimistic vs pessimistic locking

**Pessimistic**: `SELECT ... FOR UPDATE` — lock row before modify.
```sql
BEGIN;
SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;
-- compute new balance
UPDATE accounts SET balance = ? WHERE id = 1;
COMMIT;
```

Pro: guaranteed no conflict. Con: block others.

**Optimistic**: version column, compare-and-swap.
```sql
UPDATE accounts
SET balance = ?, version = version + 1
WHERE id = 1 AND version = ?;
-- if 0 row affected, retry
```

Pro: no block. Con: retry on contention.

Rule: low contention → optimistic. High contention → pessimistic.

### 4.2. SERIALIZABLE for correctness

Concurrent write to overlapping data risk write skew. Classic example: doctor on-call:
```sql
-- must have at least 1 on-call doctor
SELECT count(*) FROM doctors WHERE on_call = true;
-- returns 2

-- if count >= 1, OK to go off-call
UPDATE doctors SET on_call = false WHERE id = 1;
```

Two doctor run simultaneously. Both see count=2, both update self off. Now 0 on-call. Invariant violated.

Fix with SERIALIZABLE: Postgres detect anomaly, abort one. Client retry.

Alternatively: application-level check with SELECT ... FOR UPDATE on all relevant row.

### 4.3. Avoid long transaction

Long txn (minute+) cause:
- Snapshot can't advance — VACUUM can't remove dead tuple newer than snapshot → bloat.
- Locks held long.
- Xid age grow, closer to wraparound.

Rule: transaction short. Read-only batch use `BEGIN; SET TRANSACTION READ ONLY; ...; COMMIT;` at worst.

If long work needed: break into small txn, use cursor with periodic commit.

### 4.4. Idempotent write

With retry (network error, etc.), same UPDATE may run twice.

Idempotent pattern:
```sql
INSERT INTO events(id, data) VALUES ($1, $2)
ON CONFLICT (id) DO NOTHING;
```

Or version-based:
```sql
UPDATE state SET value = $2, version = $3
WHERE id = $1 AND version = $3 - 1;
```

Application logic see "0 rows affected" means no-op (already done).

## 5. Entry point: bank transfer

```sql
BEGIN;
-- Lock both rows in consistent order (lower id first) to avoid deadlock
SELECT balance FROM accounts WHERE id IN (1, 2) ORDER BY id FOR UPDATE;

UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

-- Check non-negative
SELECT balance FROM accounts WHERE id = 1;
-- if < 0, ROLLBACK in app code

COMMIT;
```

Transaction flow in Postgres:
1. `BEGIN` — assign xid (lazy, first write).
2. SELECT FOR UPDATE — acquire row-level exclusive lock on row 1 and 2. Block if other txn hold.
3. UPDATE row 1 — write new tuple version (xmax old = xid, xmin new = xid).
4. UPDATE row 2 — same.
5. COMMIT — write COMMIT record to WAL, fsync WAL, update pg_xact.

At commit, write visible to future snapshot. Until commit, other txn don't see.

Alternative with SERIALIZABLE: skip FOR UPDATE, let Postgres detect conflict.

```sql
BEGIN ISOLATION LEVEL SERIALIZABLE;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
-- if serialization error (40001), retry in app
```

## 6. Isolation anomalies và fix

### Lost Update
```sql
-- txn A: x += 1
-- txn B: x += 1 (concurrent)
```
Read Committed + simple read-modify-write → lose update. 

Fix: `UPDATE accounts SET x = x + 1` (atomic in Postgres). Or FOR UPDATE. Or SERIALIZABLE.

### Non-repeatable Read
```sql
BEGIN;
SELECT balance FROM accounts WHERE id=1;  -- 100
-- other txn UPDATE ... WHERE id=1 COMMIT
SELECT balance FROM accounts WHERE id=1;  -- 50
COMMIT;
```

Read Committed allow. Repeatable Read prevent.

### Phantom Read
```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT count(*) FROM orders WHERE user_id=1;  -- 3
-- other txn INSERT INTO orders(user_id, ...) VALUES (1, ...) COMMIT
SELECT count(*) FROM orders WHERE user_id=1;  -- 3 (snapshot) — Postgres RR prevent phantom
COMMIT;
```

Actually Postgres RR prevent phantom via snapshot (stricter than SQL standard RR).

### Write Skew
```sql
-- txn A: read rows satisfying P, write row X based on that read
-- txn B: read same rows, write row Y
-- both commit; combined result: invariant violated
```

Only Serializable prevent.

## 7. Kết nối với các phần khác

Khi đọc **Postgres Internals** (chương 26), MVCC create dead tuple → autovacuum must clean. Connected.

Khi đọc **Kafka** (chương 21), Kafka transaction provide atomic write across partition. Same idea, different scale. Both use 2PC-style coordinator for cross-resource atomicity.

Khi đọc **Java Spring** (chương 11), `@Transactional` annotation configure isolation level. Default uses database default (Read Committed for Postgres). Change if need RR or Serializable.

Khi đọc **Distributed Systems** (chương 36), ACID vs BASE. Postgres = strong ACID. Distributed systems trade for scale (e.g., DynamoDB = BASE, with optional strong read).

Khi đọc **CAP theorem** (chương 37), Postgres sync replication = CP. Async = AP trong partition. Configuration choice.

---

MVCC là reason Postgres scale concurrent reader + writer. Writer create new version, reader see old — nobody block. Simple ý tưởng, complex implementation, but elegant result.

Isolation level là trade-off nhận thức, không chỉ performance. Read Committed (default) simple but miss anomaly. Serializable correct but retry cost. Choose per use case:

- Web-facing query: Read Committed default. Add FOR UPDATE for critical section.
- Financial txn: Serializable.
- Reporting batch: Repeatable Read for consistent snapshot.

Bugs in concurrent code easy miss in dev (single-user). Production with real concurrency expose. Load test with concurrent client critical.

Postgres transaction system sophisticated, maintained 40+ năm, battle-tested. Trust it. But understand enough to not shoot yourself in foot — default isolation doesn't prevent every anomaly. Know which need upgrade.
