# 35 — CDN Fundamentals

## 1. Bối cảnh lịch sử: Akamai và giải quyết "slash-dot effect"

Năm 1998, Tim Berners-Lee và Tom Leighton (toán học MIT) thảo luận một vấn đề: website nổi tiếng sập khi traffic spike. Nếu CNN.com có server ở Virginia, user ở Hong Kong mỗi request bay 15,000km. Latency 200ms, plus bottleneck đi qua single origin.

Leighton và student Danny Lewin đề xuất **giải pháp toán học**: đặt copy nội dung ở hàng trăm location gần user, route request đến nearest copy. Hash consistent để distribute content efficiently.

Năm 1998, họ founded **Akamai** (Hawaiian for "clever"). Tháng 4/1999, Akamai launch. Khách hàng đầu tiên: Yahoo, Apple, CNN. Năm 2000, Akamai saved ESPN website từ sập khi World Cup traffic spike. Success cemented.

Năm 2000s: Akamai dominant. Competition emerge: CloudFront (2008, Amazon), Fastly (2011), Cloudflare (2009) — scale different business models.

Năm 2010s: **Cloudflare** disrupt với freemium model. Free tier for small site. Pro tier for business. Value = DDoS protection + CDN + security. Currently 20%+ of internet traffic.

Năm 2024: CDN là **essential** cho mọi serious website. Performance (latency), reliability (DDoS protection), cost (reduce origin bandwidth). Multiple provider compete price/feature.

## 2. Vấn đề cốt lõi: physics của network

**Tốc độ ánh sáng** là giới hạn cứng. Fiber 200,000 km/s. Cross-continent RTT = 100-300ms.

User experience:
- p50 latency < 200ms feel fast.
- p99 latency < 1s acceptable.
- > 3s load time → 40% user abandon.

Origin server (ví dụ us-east-1) → user in Asia = 150-200ms RTT. Cold cache. After connection: slow start. Every additional resource (CSS, JS, image) another RTT.

CDN solution: **POP (Point of Presence)** gần user. Lần đầu request: POP fetch từ origin, cache. Lần sau: POP serve directly.

Cloudflare có 300+ POP khắp thế giới. User in Hà Nội hit POP HKG/SIN, RTT 10-30ms. Origin unburdened.

Beyond latency: bandwidth cost. Serving 1TB/day from AWS origin ~$90/day bandwidth. From CDN, often included in CDN fee. Actual cost: CDN absorb transit cost via volume discount.

## 3. Cơ chế: làm sao route đến POP gần

### 3.1. Anycast routing

**Anycast**: cùng IP address advertise từ nhiều location. BGP (Border Gateway Protocol) route packet đến "nearest" one (by BGP metric, not necessarily geographic).

Example: Cloudflare 1.1.1.1 DNS resolver. Same IP at 300+ POP. User packet reach nearest POP via internet routing.

Pro: automatic, fast.
Con: not always truly shortest physical path. BGP routing politics.

### 3.2. GeoDNS

DNS return different answer based on client IP:

```
User in US → cdn.example.com → 192.0.2.1 (US POP)
User in EU → cdn.example.com → 192.0.2.10 (EU POP)
User in Asia → cdn.example.com → 192.0.2.20 (Asia POP)
```

DNS resolver subscribe ECS (EDNS Client Subnet) — pass client IP prefix. DNS server lookup geography, return regional answer.

Pro: more control.
Con: DNS cache. Answer TTL 60s-5min. Mobile client cross region during session stale.

### 3.3. HTTP redirect

Origin redirect:
```
GET /video.mp4
→ 302 Location: https://us-edge.cdn.com/video.mp4
```

Manual. Used for media streaming.

### 3.4. Real deployment

Most CDN combine:
- Anycast for edge ingress (fastest).
- Internal routing to nearest healthy POP.
- GeoDNS for specific feature (GSLB).

## 4. Cache strategies

### 4.1. Cache key

What identify a cached object?
- URL (default).
- URL + Query string.
- URL + specific header (Accept-Language, User-Agent).

Tune carefully. Include User-Agent → key explosion, low hit rate.

### 4.2. TTL

**Edge TTL**: how long CDN cache.

Set via response header:
```
Cache-Control: max-age=3600         # 1 hour
Cache-Control: public, max-age=86400, s-maxage=2592000  # client 1 day, CDN 30 days
```

`s-maxage`: shared cache (CDN) specific TTL, may differ from client.

Immutable asset (hash in filename `/app-abc123.js`): TTL 1 year.
Static (image, PDF): TTL 30 days.
Dynamic (API response): TTL 0-5 minutes.
Personalized: no cache (`Cache-Control: private`).

### 4.3. Cache invalidation

**Purge**: remove from CDN cache on demand.
- URL purge: `POST /purge?url=...`.
- Tag purge (Cloudflare, Fastly): `Cache-Tag: product-123` header; later purge by tag.
- Wildcard: `/images/*`.

Cost: purge API rate-limit, propagation time (seconds to minutes across POPs).

**Surrogate keys**: group object under key. Purge key → invalidate all.

E-commerce pattern: product detail page tag with `product-123`. Update product → purge `product-123` tag → all page with that product invalidate.

### 4.4. Stale-while-revalidate

```
Cache-Control: max-age=60, stale-while-revalidate=600
```

Serve stale (up to 10min past expiry) while fetch fresh asynchronously. UX stay fast; backend catch up eventually.

Ideal for non-critical dynamic content.

### 4.5. Cache hierarchy

- **Browser cache** (user): fastest.
- **CDN edge**: second fastest.
- **CDN mid-tier / shield**: optional intermediate cache between edge and origin.
- **Origin**.

Shield reduce origin hit. Multiple edge POP all miss → hit shield → if miss → origin. Shield cache = one extra layer.

## 5. CDN beyond cache

Modern CDN add feature:

### 5.1. DDoS protection

L3/L4: absorb volumetric flood (SYN flood, UDP flood). CDN's network capacity terabits, small attack insignificant.

L7: sophisticated (slow POST, cache-bust flood). WAF rule, rate limit, bot detection.

Cloudflare advertise "unmetered DDoS protection" — no cost extra.

### 5.2. WAF (Web Application Firewall)

Rules block attack pattern:
- SQL injection, XSS.
- OWASP Top 10.
- Custom rule (block IP, country, path pattern).

Cloudflare WAF ruleset updated daily by security team.

### 5.3. Bot management

Distinguish real user from bot (scraper, credential stuffing).

- JS challenge: run JS to pass.
- CAPTCHA: final test.
- Fingerprinting: TLS fingerprint, header pattern.
- ML: classify behavior.

### 5.4. SSL/TLS

CDN terminate TLS at edge. Client ↔ edge encrypted. Edge ↔ origin often plaintext (inside CDN private network) or re-encrypt.

Free TLS: Let's Encrypt or CDN-managed. Cloudflare's "Universal SSL" auto.

### 5.5. Image optimization

Serve modern format (WebP, AVIF) to supporting browser. Resize on fly based on query param (`?w=400`). Reduce bytes, improve LCP.

### 5.6. Edge computing

**Cloudflare Workers**, **AWS Lambda@Edge**, **Fastly Compute@Edge**: execute code at edge.

JavaScript (Workers) or WebAssembly run in sandbox < 50ms of user. Use case:
- A/B test logic (no origin roundtrip).
- Personalization (auth, config).
- Dynamic routing.
- API aggregation (call multiple origin, combine).

Cold start minimize via **isolate** model (V8 isolate, not container).

### 5.7. Streaming media

Video-specific: HLS, DASH streaming protocol. CDN serve segment files. Adaptive bitrate. Live streaming via push-to-edge.

### 5.8. Analytics

Real-time per-request data: requests, bandwidth, cache hit rate, geography, threat block count.

Useful for monitoring and business insight.

## 6. Trade-off và caveat

### 6.1. Cache vs freshness

Too aggressive cache (long TTL) → stale data. User see old price, old article.

Too short TTL → low hit rate → expensive + slow.

Sweet spot per content type. Invalidation strategy critical for dynamic content.

### 6.2. Personalized content

Hard to cache. `/dashboard` differs per user.

Solutions:
- Edge compute personalize (user token → fetch minimal data → personalize cached template).
- Partial caching: cache layout, personalize via JS XHR.
- Don't cache: origin serve, optimize origin.

### 6.3. Dynamic content (API)

GraphQL, REST API harder:
- Vary per user, per parameter.
- Write (mutation) invalidate.

Modern CDN improve API caching: Cloudflare's cached API, Fastly's VCL flexibility, AWS API Gateway cache.

Trade-off: complexity of invalidation vs cache benefit.

### 6.4. Cost

CDN cost:
- Per GB transferred.
- Per request (some provider).
- Feature cost (WAF, bot, edge compute).

For high-traffic site, CDN cheaper than origin bandwidth. For low traffic, free tier (Cloudflare) often free forever.

### 6.5. Vendor lock-in

CDN API differ. Switching provider require:
- Change DNS.
- Reconfigure cache rule.
- Test edge compute migration.

Keep config portable where possible. Avoid heavy dependence on provider-specific feature.

### 6.6. Cache poisoning

Attacker inject malicious content into cache. Serve to all subsequent user.

Protection: validate cache key, normalize header, cache only safe method (GET).

Famous bug: "Unkeyed input" vulnerability — when cache key doesn't include headers that influence response, mismatched caching occurs.

## 7. Entry point: deploy static site with CDN

Static site (HTML/CSS/JS) → object storage → CDN.

```
Origin: myapp.s3.amazonaws.com
CDN: CloudFront distribution → origin
DNS: www.example.com → d123.cloudfront.net
```

Config:
- Cache-Control on S3 object (set via metadata).
- `index.html`: max-age=0 (always fresh).
- Asset with hash: max-age=31536000 (1 year).
- CloudFront cache policy: respect origin Cache-Control.
- CloudFront function: redirect / to /index.html.

Deploy:
1. Build site → `dist/`.
2. Upload to S3 with metadata.
3. Invalidate CloudFront for changed files (or use new hashed filename).
4. DNS already point to CloudFront.

User experience:
- First visitor in region: CDN miss → origin fetch 100-200ms + CDN store.
- Subsequent visitor: CDN hit → 20-50ms.
- Global: cache populated across POP as users hit.

## 8. Kết nối với các phần khác

Khi đọc **Networking** (chương 5), CDN exploit geography to reduce RTT. TCP handshake + slow start = why caching close to user matter.

Khi đọc **Object Storage** (chương 30), S3 common origin for static asset + CDN. CloudFront + S3 classical pattern.

Khi đọc **Nginx** (chương 34), CDN = global Nginx in sense. Edge POP similar in function (reverse proxy + cache). CDN add distribution + anycast + DDoS.

Khi đọc **Observability** (chương 38), CDN log sample common. Full log expensive. Sample 1-10% OK for analytics.

Khi đọc **The Whole Picture** (chương 39), CDN is first hop after DNS. Many request never leave CDN — served entirely from edge. Origin see only cache miss.

---

CDN is "boring infrastructure" now. Table stake. Not deploying CDN for public web app in 2024 is error.

Performance budget of modern web site: Time-to-First-Byte under 200ms, Largest Contentful Paint under 2.5s (Google Core Web Vitals). Without CDN, cross-continent user never hit these.

Cost: Cloudflare free tier covers most small-medium site. $20/mo Pro tier add feature. Enterprise $5K+/mo for advanced WAF, SLA. Fastly, CloudFront compete.

Future: edge compute growing. Logic previously on origin moving to edge. Workers, D1 (edge SQLite), R2 (S3-compatible) — Cloudflare complete developer platform at edge. AWS similar: Lambda@Edge, Global Accelerator.

Reasoning framework for "deploy this where":
- Static asset → CDN edge.
- User data → regional origin close to user.
- Global state → central (with CDN for read).
- Compute light → edge.
- Compute heavy → origin or specialized region.

CDN is final piece. Distributed system that brings data to user, not user to data. 25 năm after Akamai, the principle remain: physics can't be changed, but network topology can. CDN is engineering win against physics.
