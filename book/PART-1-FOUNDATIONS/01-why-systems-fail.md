# 01 — Tại sao hệ thống thất bại

## 1. Bối cảnh lịch sử: tám lời nói dối

Năm 1994, tại Sun Microsystems, một nhóm kỹ sư đang cố xây một hệ thống phân tán — thứ mà sau này sẽ trở thành Jini và một phần của J2EE. Họ nhận ra một điều: các đồng nghiệp của họ, những người đã lập trình đơn máy nhiều năm, **liên tục mắc cùng một loại bug**. Không phải bug syntax. Không phải bug logic. Là bug **giả định** — những giả định âm thầm về cách network hoạt động, những giả định mà code đơn máy có thể dung thứ nhưng code phân tán thì không.

Peter Deutsch, một trong những kỹ sư ấy, liệt kê bốn giả định sai. James Gosling — người sẽ tạo ra Java — thêm ba. Cuối cùng danh sách có tám, và chúng trở thành **Fallacies of Distributed Computing** — tám lời nói dối mà mọi lập trình viên mới bước vào thế giới phân tán đều tin, và mỗi lời nói dối đều dẫn đến một lớp bug cụ thể trong production.

Những fallacies này đã ba mươi năm tuổi, và chúng vẫn đúng. Công nghệ thay đổi, ngôn ngữ thay đổi, framework thay đổi; nhưng physics của mạng thì không, và con người thì vẫn là con người. Chương này không phải về cú pháp. Nó về **mô hình tinh thần** — vì một hệ thống phân tán sập không phải do code sai, mà do người viết code đang hình dung sai về thế giới mà code chạy trong đó.

## 2. Vấn đề cốt lõi: tại sao code đơn máy đánh lừa bạn

Khi bạn viết một hàm gọi một hàm khác trong cùng một process, có những giả định mà bạn không bao giờ phải nghĩ tới. Cuộc gọi sẽ đến nơi. Nó sẽ đến nhanh. Nó sẽ không bị sửa đổi giữa đường. Nó sẽ không đến hai lần. Thứ tự các cuộc gọi sẽ được giữ nguyên. Nếu hàm kia crash, bạn sẽ biết ngay lập tức (via exception hoặc SIGSEGV). Nếu hàm kia chậm, stack trace sẽ cho bạn thấy chính xác nó đang ở đâu.

**Không có điều nào trong số đó đúng khi cuộc gọi đi qua mạng.**

Đây là cú sốc nhận thức mà mọi kỹ sư đều trải qua ở một thời điểm nào đó. Code đơn máy được viết trong một **mô hình thế giới khép kín**: CPU của tôi, RAM của tôi, OS của tôi. Code phân tán phải được viết trong một **mô hình thế giới mở** — nơi partial failure là trạng thái mặc định, nơi timeout không có nghĩa là "đã thất bại" mà có nghĩa là "tôi không biết", nơi hai sự kiện có thể xảy ra đồng thời ở hai nơi và không ai có thể nói cái nào xảy ra trước. Nếu bạn viết code phân tán với mô hình của code đơn máy, bạn sẽ không bao giờ thấy bug trong development, staging, hay ngay cả giờ đầu tiên của production. Bug sẽ chỉ xuất hiện vào đúng lúc tồi tệ nhất — một Black Friday, một livestream viral, một quảng cáo Super Bowl — khi lần đầu tiên mạng thực sự bị stress và tất cả những giả định ẩn giấu của bạn đồng loạt thất bại.

## 3. Cơ chế hoạt động: giải phẫu từng fallacy

### 3.1. "Mạng đáng tin cậy"

Mạng không đáng tin cậy. Không phải "thỉnh thoảng không đáng tin cậy". Là **không đáng tin cậy về mặt bản chất**, ở mọi layer, mọi thời điểm. Một packet IP có thể bị drop bởi router vì buffer đầy; bởi switch vì congestion; bởi NIC vì CRC error; bởi kernel vì `net.core.netdev_max_backlog` vượt; bởi application vì queue đầy. TCP che giấu một phần của sự không đáng tin cậy này bằng retransmission và ordering — nhưng TCP chỉ che giấu được ở cấp độ byte stream, không phải ở cấp độ ngữ nghĩa. Một HTTP request có thể hoàn tất thành công ở tầng TCP (server nhận đủ byte), nhưng server crash trước khi process xong — từ phía client, nhìn giống hệt như "network failure". Từ phía server, nó là "đã xử lý một phần". Hai cách nhìn này không bao giờ hoàn toàn thống nhất được.

Hệ quả trực tiếp: **mọi operation qua network phải được thiết kế để có thể retry mà không gây hại**. Đây là nguồn gốc của idempotency — không phải để "đẹp về mặt lý thuyết", mà vì bạn không có lựa chọn nào khác. Nếu operation không idempotent, mỗi lần bạn retry, bạn đang cầu nguyện. Code production không được chạy bằng cầu nguyện.

### 3.2. "Latency bằng không"

Ai đó, ở đâu đó, đã viết `for user in users: sendNotification(user)` trong một vòng lặp đồng bộ. Trong test với 10 user, nó chạy trong 50ms. Trong production với 100,000 user, nó chạy trong 100 phút. Không phải vì code sai. Mà vì người viết nghĩ `sendNotification` tốn "gần như không có thời gian" — như một function call local. Thực tế, mỗi `sendNotification` là một HTTP request với p50 ~20ms, p99 ~200ms, và đôi khi timeout ở 30s. Latency không phải là một con số; nó là một phân phối, và phần đuôi của phân phối ấy là nơi hệ thống của bạn chết.

Ở tầng vật lý, giới hạn là tốc độ ánh sáng. Một round trip từ Hà Nội đến Singapore khoảng 30ms, đến Frankfurt khoảng 160ms, đến São Paulo khoảng 300ms. Không có tối ưu phần mềm nào vượt qua được điều này; chỉ có thể **không đi** — bằng cache, bằng CDN, bằng eventual consistency. Khi bạn thấy một kỹ sư đề xuất thêm một service mới "chỉ gọi thêm một API thôi", điều họ thực sự đang đề xuất là: cộng thêm một round-trip vào p99 latency của mọi request. Nếu service mới nằm ở data center khác, cộng thêm 100ms. Nếu nó nằm ở cloud region khác, cộng thêm 300ms. Latency là tiền tệ mà bạn không in thêm được.

### 3.3. "Băng thông là vô hạn"

Năm 2000, fallacy này trông gần như đúng — ít nhất là bên trong data center. Năm 2024, nó lại sai rõ ràng, nhưng theo một cách khác. Băng thông giữa các node trong cùng rack thường là 10Gbps hoặc 25Gbps; giữa các rack thường là 100Gbps uplink chia sẻ; giữa các data center thường là vài Gbps thuê riêng và đắt đỏ. Khi bạn stream 1 triệu event/giây với mỗi event 1KB, bạn đang chiếm 8Gbps — ăn gần hết băng thông của một máy. Nếu bạn replicate sang 3 node để durability, bạn đang dùng 24Gbps. Nếu bạn cross-region replicate, bạn đang đốt tiền theo đúng nghĩa đen — AWS tính $0.02/GB cho inter-region traffic, nghĩa là 1TB/ngày ≈ $600/tháng chỉ để di chuyển dữ liệu.

Kỹ sư không hiểu fallacy này sẽ viết những dòng như `SELECT * FROM users JOIN orders` từ một service ở us-east-1 đến database ở eu-west-1. Query chạy được. Hóa đơn cuối tháng sẽ là bài học đắt giá.

### 3.4. "Mạng an toàn"

Mỗi packet trên mạng công cộng đều có thể bị nhìn thấy, bị sửa đổi, bị phát lại. Đây là lý do TLS tồn tại — không phải vì "paranoia", mà vì mặc định của TCP là plaintext và không xác thực. Nhưng TLS chỉ giải quyết được một phần: nó bảo vệ dữ liệu trong transit, không bảo vệ khỏi một service bị compromise gọi đến service khác với token hợp lệ. Đây là nguồn gốc của zero-trust architecture, mTLS, service mesh — những thứ mà mười năm trước bị coi là overkill, nay là mặc định ở mọi công ty có compliance nghiêm túc.

Điểm mù phổ biến: developer trong team giả định "internal network là tin cậy". Năm 2020, một breach nổi tiếng của SolarWinds cho thấy điểm mù này có giá bao nhiêu — kẻ tấn công vào được internal network của hàng chục cơ quan chính phủ Mỹ, và từ đó di chuyển tự do vì không có service nào xác thực service khác một cách nghiêm túc. "Internal" không phải là một biên giới bảo mật; nó chỉ là một biên giới networking.

### 3.5. "Topology không đổi"

DNS entry thay đổi. IP đổi. Pod chết và sống lại ở IP khác. Load balancer thêm target, bỏ target. Service A gọi service B qua một hostname, và hostname ấy được resolve ra một IP, và IP ấy tồn tại đúng 5 phút rồi biến mất khi autoscaler quyết định scale down. Nếu code của bạn cache IP này — và rất nhiều HTTP client làm điều đó, vì DNS lookup đắt — code của bạn sẽ gọi vào một IP không còn ai trả lời. Từ phía code, đây trông giống hệt như "network failure". Từ phía hệ thống, đây là "topology change mà bạn không xử lý đúng".

Bài học: mọi connection đều phải có timeout, mọi DNS cache đều phải có TTL ngắn, và mọi retry đều phải re-resolve DNS. "Pin một IP" là antipattern sẽ quay lại cắn bạn vào một buổi chiều thứ Sáu.

### 3.6. "Chỉ có một administrator"

Trong công ty nhỏ, một người control tất cả. Trong công ty lớn, có mười team, mỗi team có runbook riêng, firewall rule riêng, deployment schedule riêng. Bạn gọi một API của team khác, và một ngày nó trả về lỗi — không phải do bug, mà vì họ đã change cấu hình rate limiter mà không báo. Hoặc họ đã rotate API key. Hoặc họ đã deprecate endpoint cũ. Fallacy này dẫn đến versioning, backwards compatibility, API contract testing, và rất nhiều đau khổ tổ chức mà không có framework nào giải quyết được.

Điểm quan trọng: ở quy mô lớn, **không ai có bức tranh toàn cục**. Không tồn tại một người biết tất cả các dependency của hệ thống bạn. Khi một incident xảy ra lúc ba giờ sáng, bạn sẽ phải tự ghép bức tranh từ log, từ metric, từ lời nói mơ hồ của đồng nghiệp vừa thức dậy.

### 3.7. "Chi phí truyền tải bằng không"

Mỗi byte di chuyển đều tốn điện, tốn bandwidth, và nếu nó qua cloud provider, tốn tiền. Kỹ sư viết code như thể gửi 10MB JSON là miễn phí — và trong test thì gần như vậy. Nhưng ở quy mô 1 triệu request/ngày, 10MB × 1M = 10TB/ngày, và đó là trước khi nhân với hệ số replication, backup, cross-AZ. Fallacy này dẫn đến những kiến trúc với JSON phình to, không pagination, không compression, không field selection. Protobuf, MessagePack, GraphQL field selection — tất cả đều tồn tại để chống lại fallacy này.

### 3.8. "Mạng đồng nhất"

Bạn viết code cho data center của bạn — tất cả Linux, tất cả x86, tất cả 10Gbps, tất cả MTU 1500. Code chạy tốt. Rồi một ngày, khách hàng ở Ấn Độ báo chậm. Họ đang dùng 3G với MTU 1400 (vì tunnel), latency biến thiên từ 100ms đến 2000ms, và packet loss 3%. Code không có bug. Code chỉ được thiết kế cho một loại mạng, và thế giới thực có hàng trăm loại mạng, và code của bạn sẽ gặp chúng cả.

Hệ quả: adaptive timeout, exponential backoff, circuit breaker — không phải để "xử lý lỗi", mà để **sống sót trong môi trường không đồng nhất** mà fallacy này đã che giấu khỏi bạn lúc viết code.

## 4. Các quyết định thiết kế và trade-off

Mọi pattern trong hệ thống phân tán hiện đại đều là phản ứng với một hoặc nhiều fallacies này. Hiểu mối quan hệ đó là cách ghi nhớ chúng tốt hơn là học thuộc tên.

**Retry với exponential backoff** là phản ứng với fallacy #1 và #8: mạng không đáng tin và không đồng nhất. Nhưng retry ngây thơ tạo ra một vấn đề mới — **thundering herd**. Khi 1000 client cùng timeout và cùng retry sau 100ms, server vừa hồi phục sẽ lập tức bị đè chết lần nữa. Exponential backoff + jitter — random hóa thời gian retry — là cách giải quyết; đánh đổi là độ trễ phản hồi tăng thêm vài trăm ms.

**Circuit breaker** là phản ứng với fallacy #1 và #2: nếu một dependency fail liên tục, tiếp tục gọi nó chỉ làm tăng latency của bạn. Thay vào đó, "mở mạch" trong một khoảng thời gian, từ chối request ngay lập tức, sau đó "half-open" để thử lại. Đánh đổi: bạn fail nhanh nhưng một số request đáng lẽ thành công cũng bị từ chối — một dạng false negative.

**Idempotency key** là phản ứng với fallacy #1: vì bạn không biết request trước có thành công không, bạn retry, và để retry an toàn, server cần biết "đây là cùng một request như trước". Khách hàng gửi `Idempotency-Key: uuid-v4`; server lưu key trong Redis 24h; nếu key đã thấy, trả kết quả cũ thay vì xử lý lại. Stripe dùng pattern này cho payment API; không có nó, một network blip sẽ tính tiền khách hàng hai lần.

**Tail latency hedging** là phản ứng với fallacy #2: vì latency là phân phối chứ không phải hằng số, Google phát hiện ra rằng gửi request song song đến 2 replica và lấy response đầu tiên có thể giảm p99 xuống đáng kể, với chi phí chỉ ~5% extra traffic. Đánh đổi: thêm complexity và duplicate work; nhưng với dịch vụ mà p99 tail latency là killer, đây là pattern bắt buộc (xem "The Tail at Scale", Dean & Barroso 2013).

**Service mesh với mTLS** là phản ứng với fallacy #4: không tin tưởng internal network. Sidecar proxy (Envoy, Linkerd) intercept mọi connection, áp dụng mTLS, rate limit, observability. Đánh đổi: thêm một hop latency (~1ms), thêm 100MB RAM per pod, thêm một tầng cần debug khi mọi thứ sai.

Nhìn tổng thể, **không có pattern nào miễn phí**. Mỗi pattern là một chiếc áo giáp cho một loại đòn tấn công cụ thể, và mặc quá nhiều áo giáp cũng làm bạn chậm đi. Nghệ thuật của kiến trúc phân tán là biết bỏ qua áo giáp nào — và để biết điều đó, bạn phải biết mình đang sợ đòn gì.

## 5. Entry point: một outage thực sự

Ngày 28 tháng 2 năm 2017, Amazon S3 us-east-1 sập 4 giờ. Đây không phải là một sự cố nhỏ: S3 là nền tảng cho hàng trăm nghìn website, bao gồm phần lớn internet thời đó. Slack, Trello, Quora, Medium — tất cả đều ngừng hoạt động một phần. Ngay cả AWS Status Page cũng không cập nhật được, vì biểu tượng trạng thái lưu trên S3.

Nguyên nhân, theo post-mortem chính thức: một kỹ sư đang debug hệ thống billing, chạy một lệnh để remove một subset nhỏ của server; lệnh có typo; thay vì remove vài server, nó remove tất cả server của **hai subsystem cốt lõi** — index subsystem và placement subsystem. S3 phải restart từ đầu. Vì các subsystem này đã không được restart hoàn chỉnh trong vài năm, quá trình boot tốn nhiều giờ hơn ai ngờ tới — các data structure internal đã phình ra theo scale, và boot path chưa từng được test ở scale đó.

Đây là fallacy nào? Thực ra là mấy cái cùng lúc. Fallacy #6 (một administrator duy nhất) — không ai có bức tranh toàn cục để biết lệnh ấy sẽ có hậu quả gì. Fallacy #5 (topology không đổi) — giả định ngầm rằng index và placement luôn available nên không test boot path. Và một fallacy ngầm thứ chín mà tôi sẽ thêm vào: **"nếu một thứ đã chạy nhiều năm, nó sẽ tiếp tục chạy"**. Sự thật là ngược lại — càng lâu không restart, càng khó restart, vì bạn không biết trạng thái hiện tại của nó có match với code hiện tại không.

Bài học thực tế mà AWS rút ra và áp dụng sau đó: "chaos engineering" — cố tình phá vỡ hệ thống trong production để đảm bảo recovery path hoạt động. Netflix Chaos Monkey, ra đời năm 2011, là ý tưởng cùng loại: **nếu bạn không regular test việc sập, việc sập sẽ test bạn vào đúng lúc tồi tệ nhất**. Chaos Monkey randomly kill instance trong production của Netflix mỗi giờ, buộc team phải viết code có thể chịu được instance kill bất cứ lúc nào. Đó là phản ứng trực tiếp với fallacies — thừa nhận chúng đúng, và build hệ thống tương thích với sự thật ấy.

## 6. Kết nối với các phần khác

Chương này là nền móng của cả cuốn sách, và mọi chương sau đều có thể được đọc như một giải pháp cho một hoặc nhiều fallacy.

Khi đến chương **Kafka**, bạn sẽ thấy append-only log là cách xử lý fallacy #1: không trust in-memory state, không trust RPC; ghi mọi thứ xuống log durable, và consumer tự chọn offset để read lại. Replay là cách thực thi idempotency ở cấp độ hệ thống.

Khi đến chương **Kubernetes**, bạn sẽ thấy control loop là cách xử lý fallacy #5: không assume topology; observe, reconcile, repeat. Service discovery qua DNS với TTL thấp là cách xử lý cùng fallacy ở cấp độ networking.

Khi đến chương **Postgres MVCC**, bạn sẽ thấy multi-version concurrency control là cách xử lý một dạng fallacy khác — giả định rằng "đọc và ghi không thể đồng thời". MVCC không phải là giải pháp phân tán, nhưng ý tưởng "immutable version + ordered log" chính xác là thứ Kafka, Git, blockchain đều mượn.

Khi đến chương **Networking Fundamentals**, bạn sẽ thấy TCP state machine là giải pháp cho fallacy #1 ở cấp độ transport — và QUIC/HTTP3 là giải pháp cho các vấn đề mới khi TCP không còn đủ, đặc biệt trên mạng không đồng nhất (fallacy #8).

Và khi đến chương cuối, **The Whole Picture**, bạn sẽ thấy mọi request đi qua hệ thống hiện đại đều đi qua một chuỗi các giải pháp chồng lên nhau, mỗi giải pháp bảo vệ khỏi một fallacy. Stack công nghệ không phải là lego chơi được; nó là lớp lớp áo giáp đã được build từ máu của các outage trước đây.

---

Nếu có một câu tóm tắt toàn bộ chương này, nó sẽ là: **mạng nói dối, time nói dối, clock nói dối, và memory của máy khác là một tôn giáo.** Hệ thống phân tán không phải là một phần mềm chạy trên nhiều máy; nó là một thỏa thuận tập thể giữa những thực thể không tin được nhau, cố gắng đồng ý về một điều gì đó mà không ai có thể chứng minh. Khi bạn chấp nhận điều đó, bạn bắt đầu viết code đúng cách. Trước khi chấp nhận, bạn chỉ đang viết tutorial.
