# 30 — Object Storage và MinIO

## 1. Bối cảnh lịch sử: S3 thay đổi cách lưu trữ

Năm 2006, AWS release **S3 (Simple Storage Service)**. Idea: lưu trữ "object" (blob + metadata) qua HTTP API. Không file system hierarchy. Không POSIX. Không block device. Chỉ: bucket → object key → bytes.

Simplicity là superpower. S3 scale to exabyte. 99.999999999% durability (11 nines — "eleven nines"). Elastic — pay per GB stored + requests. API stable từ 2006 đến nay.

Năm 2014, **MinIO** xuất hiện: S3-compatible object storage, on-premise. Same API, run trên your hardware. Open-source, Go implementation.

Object storage thay đổi architecture:
- **Before S3**: file server, NFS, SAN, FTP, database blob. Complex, scale limit.
- **After S3**: upload blob → URL. Static site, backup, logs, ML dataset, images. Just S3.

Modern stack: primary data trong DB, blob trong object storage. Database small/hot, S3 large/warm-cold. Cost: RAM ~$5/GB, SSD ~$0.1/GB, S3 standard ~$0.023/GB. Three orders of magnitude.

Ngày nay: S3 là **trung tâm của cloud data lake**. Analytics (Athena query S3), ML (training data trong S3), backup, CDN origin, serverless function code. S3 API là de facto standard — Backblaze B2, Cloudflare R2, Wasabi, MinIO all S3-compatible.

## 2. Vấn đề cốt lõi: file system không scale, database không fit blob

**File system** (ext4, NTFS, NFS):
- Directory hierarchy: ls scale O(N) khi directory big.
- Single server: scale limit by disk size + throughput.
- NFS network issue: stale handle, mount flap, cache problem.
- No built-in redundancy: RAID limited protection.

**Database blob** (BYTEA Postgres, BLOB MySQL):
- Row size bloat: 100MB blob trong row → bad cache utilization.
- Backup slow: pg_dump include blob bytes.
- Query cost high: reading row pull blob even if not needed.

**Object storage**:
- HTTP API: scale via stateless server.
- Key-value (bucket + key): flat namespace, hash-distribute.
- Redundancy built-in: replicate across node/datacenter.
- Pay per GB: no upfront provision.

For any data > 1MB, not frequently accessed as part of query: object storage.

## 3. S3 API và ngữ nghĩa

### 3.1. Core operations

```
PUT /bucket/object-key
  Content-Type: image/png
  (body: binary bytes)

GET /bucket/object-key

DELETE /bucket/object-key

HEAD /bucket/object-key  (metadata only)

LIST /bucket/?prefix=foo/&delimiter=/
```

Object = bytes + metadata (content-type, cache-control, user-defined headers like `x-amz-meta-*`).

### 3.2. Eventual consistency

S3 classic was eventually consistent: PUT then GET might return old or not-found briefly. Changed in 2020: S3 now **strong consistency** — PUT → GET returns new version immediately.

But **list after delete** still eventually consistent in some path. Careful if your app depend on list freshness.

MinIO: strong consistency by design.

### 3.3. Multipart upload

Large object (>100MB): multipart upload.

```
POST /bucket/key?uploads  → upload ID
PUT /bucket/key?partNumber=1&uploadId=...   → ETag part 1
PUT /bucket/key?partNumber=2&uploadId=...   → ETag part 2
...
POST /bucket/key?uploadId=...  (complete with part list)
```

Advantage:
- Parallel upload.
- Resume failed part.
- Objects up to 5TB (single part limit 5GB).

### 3.4. Pre-signed URL

Grant temporary access without leaking credential:
```
GET /bucket/object?X-Amz-Signature=...&X-Amz-Expires=3600
```

Server sign URL with secret, embed expiry and permission. Client use URL directly, no auth header needed.

Pattern:
1. Client request upload URL from app server.
2. App server generate pre-signed PUT URL.
3. Client PUT directly to S3 with URL.
4. No blob through app server → scale.

Frontend upload image directly to S3 via pre-signed URL — common pattern avoid app server bandwidth.

### 3.5. Versioning

Enable versioning on bucket. PUT creates new version, DELETE creates tombstone.

Retrieve old version: `GET ?versionId=...`.

Useful for accidental delete protection, audit.

Cost: each version = separate storage billing.

### 3.6. Lifecycle rule

Automate transition:
```
rule: "move to Infrequent Access after 30 days"
rule: "move to Glacier after 90 days"
rule: "delete after 365 days"
```

Cost optimization: hot data standard storage, cold data glacier (cheaper, slower access).

### 3.7. Server-side encryption

At-rest encryption options:
- SSE-S3: AWS manage key. Transparent.
- SSE-KMS: AWS KMS manage key. Audit logs, per-service key.
- SSE-C: customer provide key. AWS encrypt/decrypt but key ephemeral.

In-transit: TLS (HTTPS) default.

### 3.8. Access control

- **Bucket policy**: JSON. Allow/deny actions per principal, resource.
- **IAM policy**: attach to user/role. Similar syntax.
- **ACL** (legacy): per-object, per-bucket. Avoid for new work.
- **Block public access**: bucket-level flag prevent accidental public expose.

Common mistake: public bucket leak sensitive data. S3 introduce "Block Public Access" default on. Enable.

## 4. MinIO internals

### 4.1. Architecture

MinIO is single binary (~100MB). Run as standalone, distributed cluster, or gateway mode.

**Standalone**: single server, one drive. Dev/testing.

**Distributed**: 4+ server, 4+ drive each. MinIO uses **erasure coding**. Write split to N+M shards: N data + M parity. Tolerate loss of up to M drives.

Typical: 8 drives = 4 data + 4 parity. Lose up to 4 drives (50%), data intact.

### 4.2. Erasure coding vs replication

**Replication**: 3 copies = 3× storage for 99.99% durability.

**Erasure coding** (Reed-Solomon): 4+4 scheme = 2× storage for similar or better durability. 10+4 = 1.4× for lower durability.

Trade-off: EC compute (encode/decode CPU cost). Replication simpler.

S3 probably use EC internally. MinIO EC is explicit config.

### 4.3. Storage layout

```
/data/minio/drive1/
├── bucket1/
│   ├── object1/
│   │   ├── xl.meta        ← metadata (JSON)
│   │   └── part.1         ← data shard
│   └── ...
└── ...
```

Each object directory contains shards. Metadata in `xl.meta` include version, MD5, shard mapping.

Read: MinIO know which shards on which drive, parallel fetch, reconstruct if missing (EC decode).

### 4.4. Deployment modes

**Single node single drive**: no redundancy. Dev only.

**Single node multi-drive**: EC across local drive. Drive fail OK, node fail = data loss.

**Multi-node multi-drive** (distributed): EC across node + drive. Node fail OK. Production.

**Multi-site replication**: async replicate between cluster.

### 4.5. Performance

MinIO claim ~180 GB/s aggregate read on sufficient hardware (32 NVMe nodes).

Single-node: saturate NVMe sequential IO.

Throughput > latency focus. Object storage not for low-latency small read (use Redis). For blob throughput, minimal ops.

## 5. Trade-off và design

### 5.1. Object storage vs block storage vs file storage

**Block storage** (EBS, local disk): raw block device. File system mount on top. Used by DB, VM disk. Low latency, single attachment (or limited).

**File storage** (EFS, NFS, SMB): POSIX file system, multiple client mount. Shared file system.

**Object storage** (S3, MinIO): HTTP API, key-value, massive scale. Immutable-ish.

Choose:
- DB storage → block.
- Shared code, user home directory → file.
- Log, backup, media, analytics data → object.

### 5.2. Consistency model

Strong read-after-write: post-2020 S3 + MinIO. Like DB.

List still weaker in some impl. If app logic "PUT then LIST and expect to see", test.

### 5.3. No random update

Object is atomic unit. Cannot update byte 1000 of 1GB object — must PUT entire object.

Log-style data: avoid update semantic. Design for immutable object. If data change, new object + reference.

Exception: some impl support "append" for specific use case (S3 with multipart, MinIO with specific endpoints).

### 5.4. Delete semantics

Delete is logical (with versioning) or physical (without).

Billing: space freed after delete (except versioning).

Eventual consistency of list for delete: post-delete LIST might still show for seconds.

### 5.5. Naming — prefix and hashing

S3 historically partition by key prefix. High traffic with sequential key (timestamp prefix) → hot shard → throttle.

Modern S3 auto-partition — mostly not issue. But for extreme throughput, **random prefix**: `hash(key).prefix/actual-key`.

## 6. Entry point: image upload service

Client → App server → S3.

**Naive**: client upload to app server, app forward to S3. App bandwidth 2× object size.

**Pattern**: pre-signed URL.

```go
func (s *Server) uploadURL(w http.ResponseWriter, r *http.Request) {
    user := auth(r)
    key := fmt.Sprintf("users/%s/%s.jpg", user.ID, uuid.New())

    // Generate pre-signed URL valid 15 minutes
    url, err := s.s3.PresignedPutObject(r.Context(), "uploads", key,
        15*time.Minute)
    if err != nil {
        http.Error(w, err.Error(), 500)
        return
    }

    json.NewEncoder(w).Encode(map[string]string{
        "upload_url": url.String(),
        "key":        key,
    })
}

func (s *Server) confirmUpload(w http.ResponseWriter, r *http.Request) {
    var req struct{ Key string }
    json.NewDecoder(r.Body).Decode(&req)

    // Verify object exists
    _, err := s.s3.StatObject(r.Context(), "uploads", req.Key, minio.StatObjectOptions{})
    if err != nil {
        http.Error(w, "not uploaded", 400)
        return
    }

    // Save metadata to DB
    s.db.Exec("INSERT INTO uploads(user_id, s3_key, created_at) VALUES($1, $2, $3)",
        user.ID, req.Key, time.Now())
}
```

Flow:
1. Client request upload URL.
2. App return pre-signed URL + key.
3. Client PUT to S3 directly.
4. Client confirm to app.
5. App verify object exist, record in DB.

App server bandwidth zero for object bytes. Scale: 1M upload/day easy.

## 7. Kết nối với các phần khác

Khi đọc **Postgres** (chương 26), blob column antipattern for large file. S3 for blob, DB for metadata + reference.

Khi đọc **Kafka** (chương 21), Kafka not designed for large message. Store blob in S3, Kafka carries URL + metadata.

Khi đọc **Kubernetes** (chương 33), stateful app often need persistent volume (PV). S3 not PV directly. Sidecar `s3fs` mount possible but performance limited. Better: app use S3 SDK directly.

Khi đọc **CDN** (chương 35), S3 often origin. CloudFront + S3 classic pattern. CDN cache S3 content globally.

Khi đọc **Distributed systems** (chương 36), S3 is masterpiece of eventually consistent large-scale system. Read Werner Vogels "10 lessons from 10 years of Amazon" for insight.

---

Object storage là one of trio (DB, cache, object storage) of modern data architecture. Each has role, không replace other.

Rule pragmatic:
- File > 1MB, not hot query → object storage.
- Backup → object storage (lifecycle to cold tier).
- Static asset (image, video, JS, CSS) → object storage + CDN.
- Analytics data lake → object storage (Parquet, Iceberg format).
- Database blob column → move to object storage unless tiny (<100KB).

S3 stable API 18 năm. Infrastructure bets are long-term. Building on S3-compatible API is safe bet — even if AWS go away, MinIO, R2, Backblaze port seamless.

Cost optimization:
- Lifecycle rule essential. Old data → IA → Glacier → delete.
- Compression: gzip, zstd store smaller, transfer faster.
- Right size: huge object trigger multipart overhead; tiny object metadata overhead.
- Request minimize: batch where possible.

Object storage feel "simpler than DB" in API surface, but system behind is one of most sophisticated distributed systems on Earth. Scale to exabyte, 11 nines durability, billions of request per second — this is the apex of 21st century distributed systems engineering. S3 earned its place as default choice for data that doesn't fit neatly in database.
