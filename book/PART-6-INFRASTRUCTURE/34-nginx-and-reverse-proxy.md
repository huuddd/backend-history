# 34 — Nginx và Reverse Proxy

## 1. Bối cảnh lịch sử: Igor Sysoev và C10K

Năm 2002, Igor Sysoev — kỹ sư Nga tại Rambler (search engine lớn của Nga) — viết **Nginx** ("engine-x"). Vấn đề: Apache HTTP server, standard thời đó, dùng thread-per-request. 10,000 concurrent connection = 10,000 thread = vài GB RAM. Không scale cho website lớn.

Sysoev inspiration: **event-driven, single-threaded architecture**. Một worker process, event loop với `epoll` (hoặc `kqueue` trên BSD), handle hàng nghìn connection đồng thời với kB RAM cho mỗi connection.

Released 2004 open-source. Adoption quick among performance-conscious site. Năm 2011, Nginx Inc. form. Năm 2019, F5 Networks acquire.

Năm 2024: Nginx powers ~33% active website, #1 or #2 (sau Apache recently Cloudflare). Most cloud load balancer, CDN, API gateway underneath use Nginx or its derivative (OpenResty, Envoy inspired by).

Caddy (2015, Go) và **Envoy** (2017, C++, Lyft) are modern alternative. Envoy specifically designed for microservice mesh (Istio, Linkerd). Caddy focus simplicity (automatic HTTPS).

Nginx still dominant for traditional reverse proxy, web server, static file serving.

## 2. Vấn đề cốt lõi: tại sao cần reverse proxy

Direct client → app server:
- App expose to internet — security surface.
- SSL termination in app = every app handle TLS = duplicated.
- Load balance = client-side (DNS round-robin limited).
- Static file served by app — slow, resource waste.
- No caching layer.
- Rate limit per app.
- Certificate renewal each app.

**Reverse proxy** sit in front:
- Single ingress point — firewall simpler.
- TLS terminate at proxy. App speak HTTP internally.
- Load balance across app instance.
- Cache static + dynamic response.
- Rate limit, WAF, DDoS mitigation.
- Centralized certificate.
- Log aggregation.

Separation: app focus business logic. Proxy handle edge concern.

## 3. Nginx architecture

### 3.1. Master-worker process model

Nginx run:
- **Master process**: read config, manage worker, handle signal.
- **Worker processes** (= CPU count): handle client.

Master don't handle request. Spawn, monitor worker. Receive signal (`reload`, `stop`), propagate to worker.

Each worker single-threaded event loop. Handle thousands concurrent connection. Workers independent — no shared state (mostly). Nginx exception: shared memory zone for rate limit counter, SSL cache.

### 3.2. Event loop

Worker main loop:
```
for (;;) {
    // epoll_wait: block until event
    epoll_wait(epfd, events, n, timeout);
    
    for (event in events) {
        if (event is accept): accept connection, add to epoll
        if (event is read): read request, parse, start handling
        if (event is write): write response
        if (event is timer): handle timeout
    }
}
```

Non-blocking everywhere. If worker gets stuck (e.g., disk read blocking), other connection starve. Nginx careful: use async IO, thread pool for heavy disk ops (optional feature), AIO for static file serve.

### 3.3. Configuration file

Nginx config declarative, hierarchical:

```nginx
worker_processes auto;                    # = CPU count
worker_connections 10240;                  # per worker

events {
    use epoll;
    multi_accept on;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    sendfile on;                          # zero-copy static
    keepalive_timeout 65;
    gzip on;

    upstream backend {
        least_conn;                       # algorithm
        server app1:8080 max_fails=3 fail_timeout=30s;
        server app2:8080 max_fails=3 fail_timeout=30s;
        server app3:8080 backup;          # only if others fail
        keepalive 32;                     # pool of idle conn
    }

    server {
        listen 443 ssl http2;
        server_name api.example.com;

        ssl_certificate /etc/nginx/ssl/cert.pem;
        ssl_certificate_key /etc/nginx/ssl/key.pem;
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers HIGH:!aNULL:!MD5;

        location / {
            proxy_pass http://backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;

            proxy_http_version 1.1;
            proxy_set_header Connection "";     # enable keepalive to backend

            proxy_connect_timeout 5s;
            proxy_send_timeout 30s;
            proxy_read_timeout 30s;
        }

        location /static {
            alias /var/www/static;
            expires 30d;
            add_header Cache-Control "public, immutable";
        }
    }
}
```

Reload config: `nginx -s reload` — master fork new worker with new config, gracefully drain old worker connection, old die. **Zero-downtime config change** classic Nginx feature.

### 3.4. Request phases

Nginx process request through phases:

```
SERVER_REWRITE → FIND_CONFIG → REWRITE → POST_REWRITE → 
PREACCESS (rate limit) → ACCESS (auth, IP allow) → 
POST_ACCESS → PRECONTENT → CONTENT (proxy_pass, static file) → 
LOG
```

Each phase can have module handler. Custom module (ngx_http_lua, OpenResty) hook into phase.

### 3.5. Upstream — load balance

Algorithm:
- **round_robin** (default): sequential.
- **least_conn**: to server with fewest connection.
- **ip_hash**: hash client IP. Sticky per client.
- **hash $uri consistent**: consistent hashing. Cache-friendly.
- **random**: random.

Health check: `max_fails=3 fail_timeout=30s` — 3 fail in window mark down 30s.

Active health check (commercial Nginx Plus or `nginx-plus` OSS alternative): explicit periodic check endpoint.

### 3.6. Caching

Proxy cache:
```nginx
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=my_cache:10m
                 max_size=1g inactive=60m use_temp_path=off;

server {
    location / {
        proxy_cache my_cache;
        proxy_cache_valid 200 302 10m;
        proxy_cache_valid 404 1m;
        proxy_cache_key "$scheme$host$request_uri";
        proxy_cache_use_stale error timeout updating;
        proxy_cache_lock on;                # dedupe origin request
        proxy_cache_background_update on;   # serve stale, update async
        add_header X-Cache-Status $upstream_cache_status;

        proxy_pass http://backend;
    }
}
```

Result:
- Hit: serve from disk. No origin request.
- Miss: fetch origin, serve, cache.
- Expired: background update, serve stale (good UX).

For high-traffic site, cache hit rate > 90% reduce origin load massive.

### 3.7. Rate limit

```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

server {
    location /api {
        limit_req zone=api burst=20 nodelay;
        proxy_pass http://backend;
    }
}
```

Token bucket: 10 req/sec sustained, burst 20. Exceed → 503.

`$binary_remote_addr` key (4 byte for IPv4). 10m zone store state for ~160K IP.

Sophisticated: per-user (API key), per-endpoint.

### 3.8. SSL/TLS termination

Nginx handle TLS:
```nginx
ssl_session_cache shared:SSL:10m;       # ~40K session
ssl_session_timeout 10m;
ssl_session_tickets off;
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:...';
ssl_prefer_server_ciphers on;

ssl_stapling on;
ssl_stapling_verify on;
```

TLS session resumption reduce handshake cost. OCSP stapling improve cert check.

Let's Encrypt integrate via certbot: automate cert renewal.

### 3.9. HTTP/2 và HTTP/3

```nginx
listen 443 ssl http2;    # HTTP/2 over TLS
listen 443 quic reuseport;
listen 443 ssl;
```

HTTP/2: multiplex stream over 1 TCP. Header compression. Supported standard.

HTTP/3 (QUIC): UDP. No TCP head-of-line blocking. Nginx 1.25+ support.

## 4. Nginx as Ingress Controller (Kubernetes)

Nginx Ingress Controller:
- Watch K8s Ingress, Service, Endpoint.
- Generate Nginx config dynamically.
- Reload Nginx on change.

Every Ingress rule → location in Nginx config → proxy_pass to Service's Pod.

Variant: `ingress-nginx` (K8s official) và `nginx-ingress` (F5/Nginx Inc.). Different templates.

Alternative ingress: Traefik, HAProxy, Envoy-based (Contour, Emissary), Istio gateway.

## 5. Performance tuning

### 5.1. Worker count

`worker_processes auto` set = CPU count. Each worker pin to CPU ideally (`worker_cpu_affinity auto`).

For I/O-heavy (proxy): CPU count fine.
For CPU-heavy (SSL): 1.5-2× CPU if many small request.

### 5.2. Connections

`worker_connections 10240` per worker. Max concurrent = `worker_processes × worker_connections`.

Each connection use some RAM (~2-10KB). 100K connection ~1GB RAM — modest.

Ulimit: `ulimit -n 65536` — each worker need fd budget.

### 5.3. Keepalive

Client keepalive: reuse connection for multiple request. `keepalive_timeout 65` — hold 65s idle.

Upstream keepalive: `keepalive 32` in upstream block. Nginx maintain pool of idle connection to backend. Reduce handshake.

Without upstream keepalive, Nginx open new TCP per request to backend. Latency + ephemeral port exhaustion.

### 5.4. Buffer size

Request buffer, proxy buffer configurable. Tune for payload size.

Avoid disk buffering: if proxy_buffer_size too small, Nginx buffer to disk. Latency spike.

### 5.5. Sendfile and aio

Static file: `sendfile on` enable zero-copy (same as Kafka chương 22).

AIO: asynchronous I/O (Linux native aio or thread pool). For very large file or high concurrency, offload disk I/O.

## 6. Reverse proxy patterns

### 6.1. Fan-out pattern

Route path to different backend:
```nginx
location /api/users     { proxy_pass http://users-service; }
location /api/orders    { proxy_pass http://orders-service; }
location /api/products  { proxy_pass http://products-service; }
```

Simple microservice gateway.

### 6.2. Canary deployment

Route small % traffic to new version:
```nginx
upstream backend_v1 { server app-v1:8080; }
upstream backend_v2 { server app-v2:8080; }

split_clients $remote_addr $backend {
    10%     backend_v2;
    *       backend_v1;
}

location / {
    proxy_pass http://$backend;
}
```

10% to v2, 90% to v1. Monitor error rate, gradually shift.

### 6.3. A/B testing

Same as canary mechanism, different intent. Measure conversion per version.

### 6.4. Request enrichment

```nginx
location / {
    proxy_set_header X-Request-ID $request_id;
    proxy_set_header X-Client-Country $geo_country;   # via geoip2 module
    proxy_pass http://backend;
}
```

Add correlation ID, client info. Backend log include.

### 6.5. Response transformation

```nginx
location / {
    proxy_pass http://backend;
    sub_filter '</body>' '<script src="/analytics.js"></script></body>';
    sub_filter_once on;
}
```

Inject script without app changes.

## 7. Common issues

### 7.1. 502 Bad Gateway

Nginx can't reach backend. Reasons:
- Backend down.
- DNS resolve fail.
- Network issue.
- Backend connection refused (port not listen).
- Backend killed mid-request.

Log: `connect() failed (111: Connection refused)`.

Investigate: curl from Nginx host to backend. Check backend logs.

### 7.2. 504 Gateway Timeout

Backend too slow. `proxy_read_timeout` exceeded.

Fix: increase timeout (short-term), fix slow backend (long-term).

### 7.3. Too many open files

`Too many open files` error. Ulimit exceeded.

Fix: `ulimit -n 65536`. Kubernetes: `securityContext.sysctls` or init container.

### 7.4. Worker process dies

Core dump. Likely third-party module bug, config corruption, OOM.

Check `/var/log/nginx/error.log`. `dmesg` for OOM kill.

### 7.5. Uneven load distribution

`round_robin` not truly even because keepalive skew. `least_conn` better for heterogeneous backend.

## 8. Entry point: minimal production config

```nginx
worker_processes auto;
worker_rlimit_nofile 65536;
events {
    worker_connections 10240;
    use epoll;
    multi_accept on;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    server_tokens off;

    log_format json escape=json
        '{'
        '"time":"$time_iso8601",'
        '"remote_addr":"$remote_addr",'
        '"method":"$request_method",'
        '"path":"$request_uri",'
        '"status":$status,'
        '"bytes":$body_bytes_sent,'
        '"duration":$request_time,'
        '"upstream_time":"$upstream_response_time",'
        '"user_agent":"$http_user_agent"'
        '}';
    access_log /var/log/nginx/access.log json;

    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    client_max_body_size 10m;

    gzip on;
    gzip_types text/css application/javascript application/json;

    # Rate limit
    limit_req_zone $binary_remote_addr zone=api:10m rate=100r/s;

    # Upstream
    upstream app {
        least_conn;
        server app-1:8080 max_fails=3 fail_timeout=30s;
        server app-2:8080 max_fails=3 fail_timeout=30s;
        keepalive 64;
    }

    # HTTP redirect to HTTPS
    server {
        listen 80;
        return 301 https://$host$request_uri;
    }

    # HTTPS
    server {
        listen 443 ssl http2;
        server_name api.example.com;

        ssl_certificate /etc/nginx/ssl/cert.pem;
        ssl_certificate_key /etc/nginx/ssl/key.pem;
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_session_cache shared:SSL:20m;

        location / {
            limit_req zone=api burst=200 nodelay;
            proxy_pass http://app;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header X-Request-ID $request_id;
            proxy_connect_timeout 5s;
            proxy_read_timeout 30s;
        }

        location /healthz {
            access_log off;
            return 200 "OK\n";
        }
    }
}
```

## 9. Kết nối với các phần khác

Khi đọc **Networking** (chương 5), Nginx implement L4 (TCP forward) and L7 (HTTP parse). Socket buffer, keepalive, nagle — all at play.

Khi đọc **I/O and syscalls** (chương 4), Nginx is exemplar of epoll event loop. Single thread handle 10K connection.

Khi đọc **Kubernetes** (chương 33), Nginx Ingress Controller common.

Khi đọc **CDN** (chương 35), CDN is geographically distributed Nginx at scale.

Khi đọc **Observability** (chương 38), Nginx access log JSON ingested into ELK/Loki. Useful for tail latency, error rate, top endpoint.

---

Nginx 20 năm làm một thứ tốt: reverse proxy event-driven, hiệu quả, stable. Configuration syntax đặc biệt (không phải JSON/YAML), nhưng learn once use forever.

Trong cloud-native era, alternative tồn tại: Envoy (programmable, service mesh), HAProxy (L7 advanced), Traefik (K8s native). Mỗi cái có strength.

Nginx remain chọn mặc định cho:
- Simple-to-medium reverse proxy.
- Static file serving.
- SSL termination.
- Traditional load balancer.

For microservice mesh với complex routing, mTLS, circuit breaker built-in — Envoy. Nginx lose here.

Đọc Igor Sysoev's original writing về Nginx design (nginx.org and mailing list archive) = education về event-driven systems engineering. Nginx minh họa principle: **simple idea + careful implementation = longevity**. Lesson applicable far beyond web server.
