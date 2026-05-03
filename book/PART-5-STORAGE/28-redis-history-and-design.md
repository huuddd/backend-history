# 28 — Redis: Lịch sử và Thiết kế

## 1. Bối cảnh lịch sử: Salvatore và LLOOGG

Năm 2009, **Salvatore Sanfilippo** — một developer người Ý — đang xây một real-time analytics product tên **LLOOGG**. Ý tưởng: visitor website track dưới dạng stream, show to site owner realtime.

Performance requirement: track millions event, query latest in sub-millisecond. Database relational không đủ fast. Memcached — standard cache thời đó — chỉ có string get/set, không có data structure cho "lấy 100 item mới nhất".

Salvatore viết custom prototype với ý tưởng: **in-memory database with data structures as first-class citizen**. Not just key → string. Key → list, set, sorted set. LLOOGG cần LIST for activity stream, SORTED SET cho top-N query.

C code, vài trăm dòng ban đầu. Single-threaded event loop. Ổn định rất nhanh. Salvatore open-source as **Redis** (REmote DIctionary Server). Năm 2010, Pieter Noordhuis join.

Popularity explode trong community developer. GitHub, Instagram, Stack Overflow, Twitter, Weibo adopt. Redis trở thành "go-to" for cache, session, counter, leaderboard, pub-sub, queue.

Năm 2013, VMware hire Salvatore. Năm 2015, Redis Labs (sau đổi tên **Redis Inc.**) lead commercial. Năm 2020, Salvatore step down từ BDFL, project transition sang governance committee.

Năm 2024: Redis là **most popular in-memory database**. AWS ElastiCache, GCP Memorystore, Azure Cache for Redis — managed service khắp nơi. RedisJSON, RediSearch, Redis Streams, Redis Graph — module extend core.

Interesting: Salvatore never design for "scalability". Design for **correctness, simplicity, performance at single node**. Cluster came later (3.0, 2015), and thậm chí vẫn limited vs Cassandra/DynamoDB.

## 2. Vấn đề cốt lõi: in-memory là đủ nhanh cho hầu hết

Reason Redis fast isn't algorithm. Is **RAM is 100-1000× faster than disk**.

- RAM random access: ~100ns.
- SSD random read: ~100μs (1000× slower).
- HDD random: ~10ms (100,000× slower).

For workload fit RAM (most workload for analytics, cache, counter), no disk access is huge win.

Redis RAM-only decision: **no mixed in-memory/disk, no cache eviction to disk**. Data fit RAM or doesn't fit Redis (rejected or evict).

This constraint is feature, not bug. Simplicity enable performance.

## 3. Cơ chế thiết kế

### 3.1. Single-threaded event loop

Redis process mọi command trong **single thread**. Đúng. Không multithreading cho command execution.

Why? Simplicity. Concurrent data structure hard. Lock expensive. Consistency without lock is hard.

Single thread:
- No lock.
- No race condition (within Redis).
- Command atomic by default.

Loop:
```
while true:
    poll fd (epoll/kqueue) for ready connection
    for each ready connection:
        read command bytes
        parse command
        execute command (this is the only CPU work)
        write response
```

On modern CPU, Redis single thread ~1M ops/sec for simple GET/SET. Per-command CPU time ~1μs.

Scale beyond 1 core:
- **Redis cluster**: sharded. Each shard single-thread.
- **Redis 6.0+ I/O threading**: multi-thread only for reading/writing socket, not command execution. Command still serial.

For vast majority workload, 1M ops/sec on 1 core is enough. Don't over-engineer.

### 3.2. Data structures

**Strings**: binary safe, up to 512MB. Not just char; raw bytes. Store JSON, image, counter, whatever.

Operations: `GET`, `SET`, `INCR`, `APPEND`, `GETRANGE`.

**Lists**: linked list (classic) or quicklist (newer, compact). Double-ended.

Operations: `LPUSH`, `RPUSH`, `LPOP`, `RPOP`, `LRANGE`, `LTRIM`. Useful for queue, activity stream.

**Hashes**: field → value map within a key. Like JSON object.

Operations: `HSET`, `HGET`, `HGETALL`, `HINCRBY`. Useful for object representation.

**Sets**: unique unordered collection.

Operations: `SADD`, `SMEMBERS`, `SINTER`, `SUNION`. Useful for tag, friend relationship, unique count.

**Sorted sets (ZSET)**: set ordered by score (double).

Operations: `ZADD`, `ZRANGE`, `ZRANGEBYSCORE`, `ZINCRBY`. Implemented via **skip list + hash**. Useful for leaderboard, priority queue, time-window aggregate.

**Streams**: append-only log with consumer group support.

Operations: `XADD`, `XREAD`, `XGROUP`. Similar to Kafka at smaller scale. Single-node persistence.

**HyperLogLog**: probabilistic count of unique item. ~12KB memory estimate billions unique with <1% error.

**Bitmap**: bit-level operation on string. Bit 0/1 at offset. Useful for user active/inactive day, feature flag.

**Geospatial**: lat/long, radius query. Built on sorted set with geohash.

**Bloom filter, CountMin, TopK** (via modules): probabilistic structures.

Each data structure maps to C code optimized. No generic container — specific code for each type.

### 3.3. Persistence: RDB và AOF

Redis in-memory, but can persist.

**RDB (Redis Database)**: point-in-time snapshot. Serialize entire dataset to file.

```
SAVE — block Redis, snapshot synchronously. Never in production.
BGSAVE — fork child process, child does snapshot. Parent continue serve.
```

Fork uses copy-on-write: child initially share parent's memory. Parent modify → page copied. Snapshot reflect state at fork time.

Cost: fork pause (~tens ms). During snapshot, parent memory may double (if heavy write → many CoW).

Config: `save 900 1` (save every 15min if 1+ change), `save 300 10`, `save 60 10000`.

**AOF (Append-Only File)**: log every write command.

```
APPEND SET key value\n to AOF file
```

Replay AOF on start rebuild data.

`appendfsync`:
- `always`: fsync after each command. Slowest, most durable.
- `everysec` (default): fsync every second. Lose up to 1s on crash.
- `no`: let OS fsync. Fastest, least durable.

AOF grow large. **AOF rewrite**: periodically compact — scan current state, write minimal commands to represent it. Fork-based, like BGSAVE.

Combo: use both. RDB for fast restore (single file, binary), AOF for durability (replay recent ops). Modern: **AOF mixed** (RDB + AOF changes since snapshot) — best of both.

### 3.4. Replication

Master-replica: master serve write, replica(s) serve read (optionally).

Sync protocol:
1. Replica `PSYNC` to master.
2. Master check if replica's replication offset known. If yes, **partial sync** — send only WAL since offset.
3. If no, **full sync** — BGSAVE RDB, send to replica, replica load.
4. After sync, master stream new command to replica realtime.

Replication async by default. `WAIT N timeout` command — block until N replica ack (semi-sync).

Redis 7+ improve failover: **diskless replication** — master stream RDB to replica without disk write.

### 3.5. Sentinel — HA

**Redis Sentinel**: separate process monitor master-replica.

Sentinel:
- Monitor master health (ping).
- Detect failure — multiple Sentinel agree (quorum).
- Elect new master from replica.
- Reconfigure other replica to follow new master.
- Notify client (via pub-sub on Sentinel).

Client must support Sentinel protocol (ask Sentinel for current master).

3+ Sentinel node for quorum.

### 3.6. Cluster — horizontal scale

**Redis Cluster** (3.0+): sharded. 16384 **hash slot**. Each key map to slot via `CRC16(key) mod 16384`. Slot assigned to node.

Rebalance: move slot between node. Redis Cluster resync data live.

Limitation vs cassandra-like:
- Multi-key command must all keys in same slot. Use **hash tag** `{tag}` — only `tag` hashed: `user:{1000}:profile` and `user:{1000}:session` same slot.
- No cross-shard transaction.
- Replication factor fixed (master + replica).

Most Redis deploy: single-master + 1-2 replica, Sentinel for failover. Cluster only when data > single-node RAM.

### 3.7. Memory management

**maxmemory**: limit. When reach, eviction policy decide what remove:
- `noeviction`: reject write. Default.
- `allkeys-lru`: evict LRU across all keys.
- `allkeys-lfu`: LFU (frequency-based).
- `volatile-lru`: LRU only keys with TTL set.
- `volatile-ttl`: evict shortest TTL first.

Use case:
- Pure cache → `allkeys-lru`.
- Critical data + some cache → `volatile-lru` + TTL on cache keys.

**Memory overhead**: Redis struct ~50-100 bytes overhead per key. Millions small keys → significant overhead. Batch into hash: `HSET user:1 name X email Y age Z` better than 3 separate keys.

### 3.8. Pub/Sub

Simple publisher-subscriber:
```
PUBLISH channel message
SUBSCRIBE channel
PSUBSCRIBE pattern*
```

Not persistent — subscriber miss message if offline. Fire-and-forget.

For durable pub-sub, use Redis Streams.

## 4. Trade-off và quyết định thiết kế

### 4.1. Single-threaded khi nào không đủ

Single core = 1M ops/sec. Not enough for extreme workload.

Options:
- **I/O threading** (Redis 6+): socket read/write multithreaded. Command still serial.
- **Cluster**: shard across node. More op aggregate.
- **Read replica**: scale read via replica. Stale data OK.

Anti-pattern: large `KEYS *` or `SMEMBERS` on huge set — O(N) in single thread block all other client. Use `SCAN` iteratively.

### 4.2. Persistence vs performance

Full durability (AOF always fsync) = 10× slower. Most production use `everysec` — compromise.

If Redis pure cache (ok to lose): no persistence (`save ""`). Pure speed.

If source of truth: AOF always + replica + frequent RDB backup.

### 4.3. In-memory limit

Max data = RAM. Current machine up to 1TB RAM. For larger, shard or different tool.

Cost: RAM expensive vs disk. 1TB SSD ~$100, 1TB RAM ~$5000. Redis economics for subset of data.

Redis on Flash (commercial) extend to SSD. Open-source alternative: **Dragonfly** (Redis-compatible with SSD tiering).

### 4.4. Data model fit

Redis good for:
- Cache (anything).
- Session store.
- Counter, leaderboard, real-time stat.
- Queue (light-weight).
- Pub-sub (ephemeral).
- Rate limiting.
- Geospatial lookup.

Bad for:
- Large historical data (grow beyond RAM).
- Complex query (SQL-style join, aggregation).
- Full-text search (use Elasticsearch).
- Analytics (use ClickHouse).

### 4.5. Atomic multi-key operation

Redis command atomic (single-thread). For multi-command atomic:

**MULTI/EXEC**: block of command executed sequentially, no interleave. Not true transaction — no rollback on error within block.

```
MULTI
SET a 1
SET b 2
EXEC
```

**Lua script**: atomic execution of script in server. Loaded once (`SCRIPT LOAD`), invoke by hash (`EVALSHA`).

```lua
-- atomic compare-and-set
if redis.call('GET', KEYS[1]) == ARGV[1] then
    redis.call('SET', KEYS[1], ARGV[2])
    return 1
end
return 0
```

Lua script is preferred for complex atomic operation.

## 5. Entry point: use case

### Session store
```
SET session:abc123 "{user_id:42,...}" EX 3600
GET session:abc123
DEL session:abc123
```

TTL expire auto. Replica for HA.

### Rate limiting
```lua
-- fixed window counter
local current = redis.call('INCR', KEYS[1])
if current == 1 then
    redis.call('EXPIRE', KEYS[1], ARGV[1])  -- window seconds
end
if current > tonumber(ARGV[2]) then
    return 0  -- rate limited
end
return 1
```

Sliding window logarithm more accurate but complex.

### Leaderboard
```
ZADD leaderboard 1500 "user1"
ZADD leaderboard 2000 "user2"
ZADD leaderboard 1800 "user3"

ZREVRANGE leaderboard 0 9 WITHSCORES  -- top 10
ZREVRANK leaderboard user1             -- position (0-indexed from top)
```

Sorted set O(log N) for update, O(log N + K) for range.

### Cache with DB fallback
```python
def get_user(id):
    cached = redis.get(f"user:{id}")
    if cached:
        return json.loads(cached)
    user = db.query("SELECT ... FROM users WHERE id=%s", id)
    redis.setex(f"user:{id}", 300, json.dumps(user))
    return user
```

Cache-aside pattern. Read-through. TTL cap staleness.

## 6. Kết nối với các phần khác

Khi đọc **Redis Data Structures** (chương 29), detail implementation: skip list, hash with chaining, string encoding.

Khi đọc **Postgres** (chương 26-27), complement. Postgres = source of truth, Redis = cache. Typical architecture.

Khi đọc **Kafka** (chương 21), Redis Streams vs Kafka: Redis Streams simple, single node, low-throughput. Kafka distributed, high-throughput. Choose based on scale.

Khi đọc **I/O and syscalls** (chương 4), Redis single-thread event loop is epoll pattern. Simple, fast, scale-limited by 1 core.

Khi đọc **Docker/K8s** (chương 31, 33), Redis common sidecar or stateful-set. Persistent volume for AOF, ConfigMap for config.

---

Redis là một trong những phần mềm có characteristic "just work". Cài đặt 5 phút, operate đơn giản, API clean. 15 năm production use xác nhận design decision: single-thread, in-memory, data structure đa dạng.

Common antipattern:
- Treat Redis như "faster SQL". Không phải. Data model khác.
- Large `KEYS *` — block Redis. Use `SCAN`.
- Non-TTL keys accumulate. Set TTL or use eviction.
- Use Redis cluster when single-node suffice. Complexity not justify.
- Treat Redis as durable. It can be, but carefully config + replica.

Redis là memorable engineering: single developer vision, elegant primitives, performance from first principle. Salvatore's blog posts về design Redis is must-read. "**We all should write simple software**" is his recurring theme — minh chứng qua Redis itself.
