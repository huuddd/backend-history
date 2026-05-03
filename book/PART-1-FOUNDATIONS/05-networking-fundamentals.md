# 05 — Networking Fundamentals

## 1. Bối cảnh lịch sử: từ ARPANET đến QUIC

Năm 1969, ARPANET nối bốn máy tính ở bốn trường đại học Mỹ. Thông điệp đầu tiên gửi đi là chữ "LO" — lẽ ra là "LOGIN" nhưng hệ thống crash sau hai ký tự. Đây không phải giai thoại hài hước; đây là bài học đầu tiên của networking: **mạng không đáng tin cậy, và mọi protocol phải chấp nhận điều đó**.

Những năm 1970-1980, hai người — Vint Cerf và Bob Kahn — thiết kế TCP/IP. Ý tưởng cốt lõi: tách layer. IP lo routing packet giữa các máy, không đảm bảo gì (unreliable, out-of-order, có thể duplicate). TCP chạy trên IP, thêm reliability (retransmit), ordering (sequence number), flow control (window). Kiến trúc lớp (layered architecture) là phát minh kỹ thuật đẹp nhất của networking — mỗi layer giải quyết một vấn đề, các layer không biết gì về nhau ngoài interface.

Bốn mươi năm sau, TCP/IP vẫn là nền tảng. Nhưng mọi decade đều thêm một tầng protocol lên trên: HTTP/1.0 (1996), HTTP/1.1 (1997), HTTP/2 (2015), HTTP/3 (2022). Mỗi lần là phản ứng với bottleneck mới. HTTP/1.1 giải quyết overhead của một-request-một-connection bằng keep-alive. HTTP/2 giải quyết head-of-line blocking ở application layer bằng multiplexing streams. HTTP/3 nhận ra TCP bản thân nó là vấn đề — head-of-line blocking ở transport layer — và thay TCP bằng QUIC trên UDP.

Điều thú vị: tiến hóa network protocol ngày càng **đi lên stack** và dần bypass OS. Lý do: TCP socket API ổn định từ 1983, nằm sâu trong kernel, sửa không được mà không break tương thích. Vì thế đổi mới phải bypass. QUIC chạy ở userspace — toàn bộ transport layer trong application binary. eBPF cho phép inject code vào kernel network path. DPDK bypass kernel hoàn toàn. **Ba mươi năm sau, kernel network stack trở thành di sản, không phải tương lai.**

## 2. Vấn đề cốt lõi: làm sao nói chuyện qua unreliable wire

Physics đặt ra ba ràng buộc không vượt qua:

**Packet loss**: trên Ethernet dây, loss rate ~0.001%. Trên Wi-Fi, ~1-5%. Trên 3G/4G, ~1-10%. Packet mất vì CRC error, vì buffer overflow ở router, vì radio interference. Protocol phải detect và retransmit, nhưng không biết khi nào loss xảy ra — chỉ biết khi acknowledgment không đến trong timeout.

**Out-of-order**: IP không đảm bảo thứ tự. Packet qua route khác nhau, đến đích khác thứ tự gửi. Protocol phải reorder.

**Variable latency**: latency không hằng số; nó là phân phối với đuôi dài. Cùng hai máy có thể có RTT 1ms bình thường, 100ms khi congestion, 1000ms khi route đổi. Timeout chết nếu chọn cố định — chọn quá ngắn false-positive loss, chọn quá dài detect loss chậm.

TCP là một cỗ máy phức tạp được tinh chỉnh 40 năm để đối phó với ba thực tế này. Mọi feature — sequence number, ACK, retransmission timer, congestion control, flow control — đều là một công cụ cho một thực tế cụ thể.

## 3. Cơ chế hoạt động

### 3.1. TCP là gì thực sự

TCP không phải "connection giữa hai máy". Không có dây được căng giữa chúng. TCP là một **state machine trong kernel của hai đầu** đồng ý về một số biến chung: sequence number, window size, connection state. Nếu hai state đồng bộ, connection "tồn tại". Nếu một bên crash, state bên kia thành mồ côi — bên kia vẫn nghĩ connection mở cho đến khi next packet gặp `RST` hoặc timeout.

TCP state machine:
```
CLOSED → LISTEN (server bind+listen)
LISTEN → SYN_RCVD (nhận SYN)
SYN_RCVD → ESTABLISHED (nhận ACK)

CLOSED → SYN_SENT (client connect)
SYN_SENT → ESTABLISHED (nhận SYN-ACK, gửi ACK)

ESTABLISHED → FIN_WAIT_1 → FIN_WAIT_2 → TIME_WAIT → CLOSED (close chủ động)
ESTABLISHED → CLOSE_WAIT → LAST_ACK → CLOSED (close thụ động)
```

TIME_WAIT là state khét tiếng nhất. Sau khi close, bên chủ động giữ state 2×MSL (Maximum Segment Lifetime, thường 60s trên Linux — vậy TIME_WAIT 120s). Lý do: packet cũ của connection này có thể còn lang thang trong network; nếu port được reuse ngay, packet cũ có thể bị ngộ nhận là packet của connection mới. 2×MSL là thời gian đảm bảo mọi packet cũ đã được route drop (IP có TTL, bị giảm mỗi hop, đến 0 bị drop).

Hậu quả thực tế của TIME_WAIT: khi server tạo nhiều connection ngắn đi ra ngoài (ví dụ gọi microservice), **ephemeral port exhaustion**. Linux có ~28,000 ephemeral port (32768-60999). Mỗi outgoing connection chiếm một port. Nếu tạo 500 connection/giây và mỗi cái TIME_WAIT 120s → 60,000 connection trong TIME_WAIT → hết port → `EADDRNOTAVAIL`. Triệu chứng: service healthy, nhưng connection mới failure. Fix: connection pool (tái dùng connection), `SO_REUSEADDR`, hoặc `tcp_tw_reuse` sysctl.

### 3.2. 3-way handshake — tại sao 3 bước

```
Client: SYN  (seq=x)             → Server    [SYN_SENT]
Client:                          ← Server SYN-ACK (seq=y, ack=x+1)  [SYN_RCVD]
Client: ACK  (ack=y+1)           → Server    [ESTABLISHED trên cả hai]
```

Tại sao 3 chứ không phải 2? Câu hỏi kinh điển.

Hai bước đầu đã đồng bộ sequence number client→server. Nhưng server chưa biết client có nhận được SYN-ACK của mình không — mạng có thể drop nó. Nếu server giả định đã nhận và send data, mà client thực tế chưa nhận → client không biết về connection này, reject data. Hoặc: SYN trễ từ lần kết nối cũ đến server, server nếu chỉ 2-way sẽ establish connection với một zombie client. Bước 3 (ACK của client) xác nhận với server rằng client thực sự đang ở đây và đã nhận SYN-ACK.

Cơ bản, 3-way handshake đảm bảo **cả hai bên đều có bằng chứng bên kia đang online và có sequence number chung**. Không có bước 3, một bên có bằng chứng, bên kia không.

### 3.3. SYN flood và backlog queue

Kernel server maintain hai queue cho pending connection:
- **SYN queue** (incomplete, `tcp_max_syn_backlog`): connection đã nhận SYN, chưa nhận ACK cuối.
- **Accept queue** (complete, listen backlog truyền vào `listen(fd, backlog)`): connection đã ESTABLISHED, chờ `accept()` của application.

**SYN flood attack**: attacker gửi SYN với source IP giả. Server gửi SYN-ACK về IP giả đó, không nhận được ACK. Connection stuck trong SYN queue. Nếu attacker gửi nhanh, SYN queue đầy → reject SYN mới → legitimate client không connect được.

Defense: **SYN cookies**. Khi SYN queue đầy, server không lưu state. Thay vào đó, mã hóa một phần state vào sequence number của SYN-ACK (dùng secret key + hash của 4-tuple). Client ACK về với sequence number này. Server decode, xác minh → establish. Không cần queue. Trade-off: một số TCP option (như SACK, window scaling) bị mất vì không có state để lưu chúng.

### 3.4. Flow control vs Congestion control

Hai khái niệm khác nhau mà rất nhiều kỹ sư nhầm lẫn.

**Flow control** bảo vệ receiver khỏi sender nhanh hơn mình xử lý. Mỗi ACK include một **advertised window** — số byte còn chỗ trong receive buffer. Sender không gửi vượt quá window. Nếu application đọc chậm, buffer đầy, window=0 → sender dừng (zero-window probe định kỳ để check).

**Congestion control** bảo vệ **network** khỏi sender quá nhanh. Network có capacity; nhiều sender cùng đè sẽ gây packet loss toàn cục (congestion collapse, nổi tiếng từ 1986). Sender maintain **congestion window (cwnd)** — giới hạn packet "in flight" dựa trên tín hiệu từ network.

Thuật toán cơ bản (Reno/NewReno): **slow start** — cwnd khởi đầu vài packet, tăng gấp đôi mỗi RTT. Khi packet loss detect (duplicate ACK hoặc timeout) → giảm cwnd (halving với Reno). Congestion avoidance phase: tăng linear (+1 packet/RTT) đến khi gặp loss nữa. Kết quả: biểu đồ "sawtooth" của cwnd over time.

**CUBIC** (Linux default từ 2006): tăng theo hàm cubic thay vì linear, phục hồi nhanh hơn sau loss ở high-bandwidth link. Design cho "long fat pipe" — data center, transcontinental.

**BBR** (Google, 2016): đo bandwidth và RTT thực tế thay vì dùng loss làm tín hiệu. Lập luận: loss không còn là tín hiệu tốt cho congestion — buffer bloat ở router giấu congestion rất lâu trước khi loss. BBR model pipe dựa trên RTT tối thiểu và max bandwidth, gửi đúng rate. Kết quả thực tế: 5-20× throughput trên link có high packet loss (như video streaming qua 4G). YouTube chuyển sang BBR năm 2016 và tăng QoE đáng kể.

### 3.5. TCP vs UDP — không phải "reliable vs unreliable"

UDP không "unreliable"; UDP là **không có state**. Không handshake, không retransmit, không ordering, không congestion control. UDP chỉ thêm port number và checksum lên IP. Đúng nghĩa "best effort".

Tại sao ai vẫn dùng UDP? Vì **không phải workload nào cũng cần TCP**. Game real-time: packet cũ không có giá trị, retransmit chỉ làm tăng latency. Streaming video: bỏ frame tốt hơn pause. DNS query: đơn giản, request/response, timeout ở app level.

Và quan trọng nhất: **application có thể tự implement reliability phù hợp hơn**. QUIC là bằng chứng — chạy trên UDP, implement reliability + multiplexing + encryption ở userspace, kết quả tốt hơn TCP cho web traffic. Lý do TCP kém đi: nó nằm trong kernel, API cố định, mọi cải tiến phải tương thích. QUIC là userspace library, mỗi browser có thể update protocol mỗi release.

### 3.6. HTTP/1.1, HTTP/2, HTTP/3: cuộc chiến với head-of-line blocking

**HTTP/1.1** (1997): một request một connection, trừ khi keep-alive. Pipelining (gửi nhiều request không chờ response) đã thử nhưng broken trong thực tế vì nhiều proxy không implement đúng. Kết quả: browser mở 6 connection song song per domain → domain sharding antipattern.

Vấn đề: HoL blocking ở application layer. Một request chậm block các request sau trên cùng connection.

**HTTP/2** (2015, từ SPDY của Google): multiplex nhiều stream trên một TCP connection. Mỗi stream có ID, frame có header ghi stream ID, receiver reassemble. Header compression (HPACK) giảm overhead. Server push (ít dùng, deprecated thực tế).

Nhưng HTTP/2 vẫn chạm giới hạn TCP: **TCP HoL blocking**. Nếu một packet TCP bị loss, **toàn bộ stream phải chờ** retransmit — dù stream khác hoàn toàn không liên quan. Vì TCP là byte stream in-order; nó không biết về stream boundaries của HTTP/2.

**HTTP/3** (2022, dùng QUIC): chuyển xuống UDP. Mỗi QUIC stream có reliability riêng. Loss ở stream A không ảnh hưởng stream B. Thêm: 0-RTT handshake (resume connection không cần round-trip), connection migration (đổi network — từ Wi-Fi sang 4G — giữ connection).

Tại sao UDP chứ không phải fix TCP? **Middlebox ossification**. Firewall, NAT, load balancer trên internet đã implement TCP hiểu sâu — một số chặn TCP option lạ, rewrite header, v.v. Đẩy một TCP feature mới qua internet mất 10+ năm (TCP Fast Open đề xuất 2011, vẫn chưa phổ biến). UDP thì middlebox đơn giản — chỉ forward. QUIC bypass toàn bộ legacy bằng cách ở trong UDP payload, không middlebox nào đụng được.

### 3.7. Socket buffer: nơi ẩn giấu của backpressure

Mỗi socket có send buffer và receive buffer trong kernel. Default size tuneable (`net.core.rmem_default`, `net.core.wmem_default`), thường 128KB-4MB.

**Send buffer**: application `write()` data vào buffer; kernel chịu trách nhiệm gửi. Nếu buffer đầy (vì receiver xử lý chậm hoặc network tắc), `write()` block (nếu blocking socket) hoặc trả `EAGAIN` (nếu non-blocking). Đây là **backpressure** tự nhiên — application bị chậm khi mạng/receiver chậm.

**Receive buffer**: kernel nhận data từ NIC, đặt vào buffer; application `read()` từ buffer. Nếu application không đọc, buffer đầy → TCP advertised window về 0 → sender dừng → backpressure lan ngược.

Buffer size ảnh hưởng throughput: **bandwidth-delay product (BDP)**. Nếu link 10Gbps với RTT 100ms, BDP = 125MB — nghĩa là để lấp link, cần window 125MB. Nếu buffer nhỏ hơn, throughput tối đa = buffer/RTT. Linux mặc định 4MB là nhỏ cho high-BDP; cần `setsockopt(SO_SNDBUF, SO_RCVBUF)` hoặc tune sysctl cho workload streaming lớn.

### 3.8. Nagle và TCP_NODELAY

Nagle's algorithm (1984): nếu có data chưa-ACK in flight, gom small write lại thay vì gửi ngay. Giảm overhead của header TCP+IP (40 byte) cho write nhỏ (như 1 byte của telnet).

Nhưng Nagle gây latency: một write nhỏ phải chờ ACK của write trước, có thể thêm 40-200ms. Với interactive protocol (SSH, database query-response, RPC), đây là disaster.

**TCP_NODELAY** socket option disable Nagle. Mọi server hiện đại đều set nó: Redis, Kafka, Nginx upstream, gRPC. Rule: nếu bạn gửi request-response kích thước nhỏ và care latency, bật NODELAY. Nếu streaming bulk data, để default.

Một kẻ thù chung của NODELAY: **delayed ACK** (receiver delay ACK ~40-200ms để piggyback với data trả về). Nếu cả hai bên bật delay — sender Nagle + receiver delayed ACK — latency có thể nhảy vọt bất ngờ. Fix: bật NODELAY ở cả hai đầu.

## 4. Các quyết định thiết kế và trade-off

### 4.1. Connection pool: tại sao không tạo connection mới mỗi request

Chi phí thiết lập TCP connection:
- 1 RTT cho handshake.
- Slow start: cwnd nhỏ ban đầu, throughput thấp cho vài RTT đầu.
- TLS handshake (nếu HTTPS): thêm 1-2 RTT.

Nếu RTT = 50ms và mỗi request tạo connection mới, bạn thêm 100-150ms latency chỉ cho setup. Hơn nữa, TIME_WAIT bên client tiêu port.

Connection pool: giữ pool connection đã established, tái dùng. HikariCP (Java), pgx pool (Go), Nginx upstream keepalive — tất cả phản ứng với chi phí này.

Đánh đổi: connection không dùng cũng tốn resource (buffer, fd). Max pool size phải tune — quá nhỏ gây contention, quá lớn đè server.

### 4.2. Keep-alive timeout: cân bằng giữa tiết kiệm và lãng phí

HTTP keep-alive: giữ connection mở sau response, tái dùng cho request tiếp theo. Nhưng bao lâu? Quá ngắn — mỗi vài request lại tạo connection mới. Quá dài — server giữ connection idle, tốn fd, client idle cũng giữ port.

Default phổ biến: 60-120 giây ở server, 5-15 giây ở load balancer. Không có answer đúng; phải đo traffic pattern và tune. Đặc biệt quan trọng cho mobile app: giữ connection dài → battery drain vì radio wake. Ngắn → nhiều reconnection over 4G tốn thời gian.

### 4.3. Idempotency và retry: lớp protocol trên TCP không đủ

TCP đảm bảo byte in-order, nhưng không đảm bảo application semantics. Một HTTP POST có thể hoàn tất ở server nhưng response lost → client retry → double POST. TCP không thể giải quyết này — cần application-level idempotency (idempotency key, unique request ID).

Điều này thường bị nhầm: "TCP reliable thì app không cần retry". Sai. TCP reliable ở transport layer; **application semantics cần reliability riêng**. Stripe, AWS, mọi API hiện đại đều có idempotency token cho POST — đây là phản ứng với gap giữa TCP reliability và application reliability.

## 5. Entry point: một HTTPS request từ browser

Bạn gõ `https://api.example.com/users`. Chuỗi diễn ra:

1. **DNS**: browser resolve `api.example.com`. Hỏi OS resolver (ví dụ systemd-resolved), OS hỏi recursive resolver (Cloudflare 1.1.1.1, Google 8.8.8.8), resolver walk DNS hierarchy (root → `.com` → `example.com` NS), trả về A record. Cost: 10-200ms cold, 0ms cache hit.

2. **TCP handshake**: browser `connect()` đến IP:443. 3-way handshake = 1 RTT ≈ 20-100ms.

3. **TLS handshake**: TLS 1.3 (2018): 1 RTT cho ClientHello+KeyShare → ServerHello+Certificate+Finished → ClientFinished. Thêm 1 RTT. (TLS 1.2 cần 2 RTT.) Với TLS 1.3 resume hoặc 0-RTT, có thể 0 RTT — gửi data ngay trong ClientHello.

4. **HTTP request**: browser gửi `GET /users HTTP/2`. Nếu HTTP/2, đây là HEADERS frame + optional DATA frame. Nếu HTTP/1.1, text-based.

5. **Server process**: request xuyên qua TCP stack kernel → epoll báo event → Netty/framework read → parse → application handler → DB query → response.

6. **Response về**: server write → kernel send buffer → TCP segment → IP packet → NIC → qua internet → browser NIC → kernel → application.

7. **Render**: browser parse response, decode nếu gzip, trigger tiếp tục JS/CSS/image nếu HTML.

Tổng latency: 100-500ms cho một request qua internet, trong đó bulk là RTT (network physics), một phần là TLS handshake, và một phần nhỏ là server process. Tối ưu latency không phải là "code nhanh hơn" — là **giảm số RTT** (HTTP/2 keep-alive, HTTP/3 0-RTT, CDN gần user).

## 6. Kết nối với các phần khác

Khi đọc **Kafka Internals** (chương 22), bạn sẽ thấy Kafka producer và broker là long-lived TCP connection. Producer batch messages để amortize overhead. Broker dùng `sendfile` zero-copy để không băm qua userspace. Mọi decision về throughput Kafka đều xuất phát từ TCP economics.

Khi đọc **Redis** (chương 29), Redis protocol (RESP) là text-based trên TCP, đơn giản đến mức client có thể viết trong 100 dòng code. Pipeline nhiều command trong một TCP write — amortize RTT. Đây là lý do Redis 10x nhanh hơn khi pipelined: không phải Redis xử lý nhanh hơn, mà tiết kiệm RTT.

Khi đọc **Nginx** (chương 34), Nginx là L7 reverse proxy — terminate TLS, parse HTTP, route dựa trên host/path/header, forward đến upstream. Mỗi tầng này thêm latency nhưng thêm feature. `proxy_pass` với `upstream` block là nơi connection pooling với backend xảy ra.

Khi đọc **Kubernetes networking** (chương 33), service discovery qua DNS với short TTL. Mỗi pod có IP riêng trong cluster CIDR. Service là virtual IP + iptables rule hoặc IPVS chunk. Mọi pod-to-pod call là một TCP connection; hiểu TCP ephemeral port và conntrack là điều kiện để debug "connection refused" ở scale.

Khi đọc **CDN** (chương 35), CDN là kiến trúc tối ưu physics của network: đặt content gần user để giảm RTT. Anycast routing cho edge node gần nhất. Cache TTL, cache invalidation, origin pull. Tất cả là engineering để bypass thực tế rằng không có gì vượt tốc độ ánh sáng.

---

Networking là layer mà mọi hệ thống phân tán phải đi qua, và layer duy nhất mà physics đặt ra giới hạn cứng. Bạn không code nhanh hơn được 150ms RTT đến Singapore. Bạn chỉ có thể **không gọi qua Singapore** (cache, CDN, regional replication), hoặc **gọi ít lần hơn** (batch, multiplex), hoặc **gọi song song** (pipelining, concurrent request).

Mọi khi ai đó phàn nàn "API chậm", 90% thời gian câu trả lời nằm ở đây, không phải ở database. Một query 1ms + 200ms round-trip = 201ms từ góc nhìn user. Database không phải tội đồ. Network là. Hiểu network là hiểu một phần lớn của "tại sao hệ thống của tôi chậm".
