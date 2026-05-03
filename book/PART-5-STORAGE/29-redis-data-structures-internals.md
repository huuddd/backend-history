# 29 — Redis Data Structures Internals

## 1. Bối cảnh: internal design là lý do Redis nhanh

Chương trước giới thiệu data structure từ góc user. Chương này xuống implementation. Hiểu implementation quan trọng vì:
1. **Big-O complexity** — biết operation nào fast, operation nào dangerous.
2. **Memory footprint** — tune cho cost efficiency.
3. **Edge case performance** — tại sao small hash fast, large hash slower but still fast.

Salvatore design Redis với bắn vào từng primitive: chọn đúng data structure cho cost/benefit. Ví dụ skip list cho sorted set — **deliberately chosen** over B-tree or AVL tree.

## 2. Vấn đề cốt lõi: trade-off space và time

Mỗi data structure có Big-O profile:
- Array: O(1) random, O(N) insert middle.
- Linked list: O(N) random, O(1) insert head/tail.
- Hash table: O(1) average all op.
- Tree (balanced): O(log N) all op.
- Skip list: O(log N) all op probabilistic, simpler code.
- Trie: O(K) with K = key length.

Space overhead varies. Pointer overhead in linked list (2 pointer per node = 16 bytes 64-bit). Hash table bucket + entry overhead. Balance fractor in tree.

Redis optimize cho **small size case** (many small object) AND **large size case** (few large). Dynamic encoding switch based on size threshold.

## 3. Redis internal structures

### 3.1. SDS — Simple Dynamic String

Redis không dùng C string (null-terminated). Thay vào đó, **SDS**:

```c
struct sdshdr {
    int len;      // used length
    int free;     // remaining capacity
    char buf[];   // actual bytes, null-terminated for C compat
};
```

Advantage:
- O(1) length (no strlen scan).
- Binary safe (can contain null byte — store image, protobuf).
- Overallocate to amortize realloc on APPEND.

Used for all string value, key itself, buffer.

### 3.2. Dict — hash table

Internal `dict` struct:
```c
typedef struct dict {
    dictht ht[2];  // two hash tables
    long rehashidx;  // -1 if not rehashing
    ...
} dict;

typedef struct dictht {
    dictEntry **table;
    unsigned long size;
    unsigned long used;
} dictht;

typedef struct dictEntry {
    void *key;
    void *val;  // or union for int/ptr
    struct dictEntry *next;  // chaining
} dictEntry;
```

Collision handling: **separate chaining** (linked list).

**Incremental rehash**: when load factor exceed, allocate ht[1] double size. Rehash done incrementally — each operation move few bucket from ht[0] to ht[1]. No pause.

Why not all at once: Redis single-thread; full rehash of 1M key would block seconds. Incremental keeps latency low.

Used for: key space (top-level), hash type value, set type.

### 3.3. Intset — compact set of integer

When set contain only integer and size < 512 (config), use **intset**:
```c
typedef struct intset {
    uint32_t encoding;  // 16-bit, 32-bit, or 64-bit
    uint32_t length;
    int8_t contents[];  // sorted array
} intset;
```

Sorted array. Search binary O(log N). Insert O(N) (shift).

Memory: 8 byte per int64. 10 int = 80 byte + header. Very compact.

When set grow large, convert to hash table.

### 3.4. Ziplist / Listpack — compact sequence

For small list/hash/sorted-set, use **ziplist** (pre-7.0) or **listpack** (7.0+). Packed byte sequence.

```
<header> <entry1> <entry2> ... <entryN> <end marker>
```

Each entry variable-length encoding: small int packed, short string inline.

Advantage: very compact, cache-friendly (sequential memory).

Disadvantage: O(N) insert/delete anywhere (shift bytes). Update cascade if size change.

Threshold: `list-max-listpack-size`, `hash-max-listpack-entries`. Under threshold → listpack. Over → convert to linked list (list) or hash table (hash).

Typical threshold: 128 entry or 64 byte per value. Small object benefit; large object switch.

### 3.5. Quicklist — modern list

Redis 3.2+: list implemented as **quicklist** — doubly linked list of ziplist/listpack.

```
[LP of N entries] ←→ [LP of N entries] ←→ [LP of N entries]
```

Combines:
- Linked list: O(1) head/tail insert.
- Listpack: compact.

Balance size per node (config `list-max-listpack-size`). Typical 128 entry per node.

`LPUSH`, `RPUSH`: O(1) amortized. Middle access: O(N). Don't use Redis list for random access large data.

### 3.6. Skip list — sorted set

**Skip list** (Pugh, 1990) là probabilistic alternative to balanced tree.

```
Level 4: [0] ─────────────────────── [30] ─────────────── [∞]
Level 3: [0] ───── [10] ─────────── [30] ──── [50] ──── [∞]
Level 2: [0] ──── [10] ──── [20] ── [30] ──── [50] ──── [∞]
Level 1: [0] ─ [5] [10] [15] [20] [25] [30] [40] [50] ─ [∞]
```

Multiple level. Higher level fewer node. Each node probabilistically promoted to higher level.

Search: start top level, traverse right until overshoot, drop down one level, continue. O(log N) expected.

Insert: similar search, insert at each level up to random-chosen level.

Why over balanced tree:
- Simpler code (no rotation).
- Concurrent-friendly (though Redis single-thread, doesn't matter).
- Comparable performance.

Redis ZSET combine skip list + hash. Skip list for ordered range query (ZRANGEBYSCORE, ZRANGE). Hash for O(1) score lookup (ZSCORE member).

### 3.7. HyperLogLog

Cardinality estimation with bounded memory.

Idea: hash each element, look at leading zero count. Rare leading-zero-count estimate large set. Multiple register + bias correction → accurate.

Redis HLL = 12KB. Estimate up to 2^64 unique with <1% error.

```
PFADD hll element1
PFADD hll element2
PFCOUNT hll  -- estimated count
PFMERGE result hll1 hll2 hll3
```

Use case: unique visitor counter, distinct IP, etc. when exact count unnecessary.

### 3.8. Bitmap

String treated as bit array. `SETBIT key offset 0/1`.

Use case: day-by-day user active tracking. Key `user:42:active`, bit 0 = day 0, bit 1 = day 1, etc. Check if active day N: `GETBIT`. Count active days: `BITCOUNT`.

`BITOP AND/OR/XOR dest key1 key2`: bitwise on two bitmap. "Users active both day A and B" = `BITOP AND result day:A day:B`, `BITCOUNT result`.

Very memory-efficient for boolean-per-entity per-day style data.

### 3.9. Stream

Redis Streams (5.0+): append-only log with radix tree.

```
XADD mystream * key value
-- returns ID like 1234567890-0
XRANGE mystream - +
XREAD COUNT 10 STREAMS mystream 0
XGROUP CREATE mystream mygroup $
XREADGROUP GROUP mygroup consumer1 COUNT 10 STREAMS mystream >
```

Each entry has unique ID: `<milliseconds>-<sequence>`. Auto-generated via `*`.

Stored in **radix tree (rax)** for efficient prefix search. Consumer group track pending entries (PEL — Pending Entries List).

Simpler than Kafka but same feel. Single-node, limited to Redis RAM. Good for: small-to-medium event stream, replace Redis List queue with reliability.

## 4. Encoding và dynamic switch

Redis switch encoding based on size:

| Type | Small | Large |
|------|-------|-------|
| string | embstr (up to 44 bytes inline) | raw SDS |
| list | listpack | quicklist |
| hash | listpack | hashtable |
| set (int) | intset | hashtable |
| set (string) | listpack | hashtable |
| zset | listpack | skiplist+hash |

`OBJECT ENCODING key` show actual encoding.

Config:
```
list-max-listpack-size -2
hash-max-listpack-entries 128
hash-max-listpack-value 64
set-max-intset-entries 512
set-max-listpack-entries 128
zset-max-listpack-entries 128
zset-max-listpack-value 64
```

Tune if workload specific. Default generally optimal.

## 5. Memory và performance

### 5.1. Memory overhead

Each key has object header (~16 bytes) + type-specific struct. Millions key overhead significant.

Optimization: batch into hash.
- Bad: `SET user:1:name "A"`, `SET user:1:email "B"`, `SET user:1:age 30` — 3 keys, ~300 byte overhead.
- Good: `HSET user:1 name "A" email "B" age 30` — 1 key, ~100 byte overhead.

For millions user: saving hundreds MB.

### 5.2. Large object danger

`LRANGE mylist 0 -1` on 1M-item list = O(N) single-threaded Redis = block for seconds. Other client freeze.

Mitigation:
- `LRANGE 0 99` — page.
- `SCAN` family (SSCAN, HSCAN, ZSCAN) — cursor-based iteration, O(1) per call, O(N) total split across many.
- Cap size on write (LTRIM after LPUSH).

### 5.3. Fragmentation

Redis allocator (jemalloc default) can fragment. Free memory not return to OS. Observable as "used_memory_rss >> used_memory" in `INFO memory`.

`MEMORY DOCTOR` diagnose. `MEMORY PURGE` force jemalloc return. Usually not problem; monitor RSS.

### 5.4. Pipelining

Network RTT is overhead for small command. Pipelining batch commands.

```
MULTI
SET a 1
SET b 2
GET a
EXEC
```

Or client lib pipeline (no MULTI, just batch send/receive):
```python
pipe = redis.pipeline()
for i in range(1000):
    pipe.incr(f"counter:{i}")
pipe.execute()  # one network round-trip
```

Throughput 10× for small ops via pipeline.

## 6. Entry point: building a rate limiter

Implement sliding window rate limiter.

**Naive fixed window**:
```lua
local count = redis.call('INCR', KEYS[1])
if count == 1 then
    redis.call('EXPIRE', KEYS[1], 60)
end
return count <= tonumber(ARGV[1])
```

Problem: burst at boundary. 60/min limit → 60 req at 00:59, 60 at 01:00 → 120 in 2 sec.

**Sliding log**: store timestamp of each request in sorted set, trim old.
```lua
local key = KEYS[1]
local now = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local limit = tonumber(ARGV[3])

redis.call('ZREMRANGEBYSCORE', key, 0, now - window)
local count = redis.call('ZCARD', key)

if count < limit then
    redis.call('ZADD', key, now, now)
    redis.call('EXPIRE', key, window)
    return 1
end
return 0
```

Accurate. Cost: O(log N) per call. Memory ~16 byte per request within window.

**Sliding window counter** (approximate): two counter for current and previous window, weighted average.

Each pattern trade-off. Redis primitive enable either.

## 7. Kết nối với các phần khác

Khi đọc **Memory model** (chương 3), Redis RAM usage is direct — no GC, but also no sharing. Process RSS is Redis-owned.

Khi đọc **I/O and syscalls** (chương 4), single-threaded event loop with epoll. Redis source is textbook implementation.

Khi đọc **Kafka Streams** (chương 24), both Redis Streams và Kafka are append-only log. Redis Streams for lighter use case.

Khi đọc **Observability** (chương 38), Redis INFO command return dozens metric. Commands per second, memory, hit rate, slow log, replication status.

---

Redis internals là **clean systems engineering**. Single-threaded C, careful data structure choice, minimal dependency. Clone Redis source, read a few thousand lines, understand end-to-end — rare for production system.

Learning Redis internal là investment. Debugging "Redis slow" need understand if command O(N) or O(1), if encoding appropriate, if key count reasonable. Generic "cache" mental model insufficient.

Redis at 15 years: stable, fast, widely adopted, low ops burden. It's boring in best way. And everything "real-time" in modern infrastructure has some Redis underneath it, whether developer knows it or not.
