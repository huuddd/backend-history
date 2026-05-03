# 00 — Preface: Tại sao bản chất quan trọng hơn syntax

## Một câu chuyện có thật

Ba giờ sáng, một hệ thống thương mại điện tử ở Đông Nam Á ngừng nhận đơn. Dashboard đỏ rực. Alert rung như chuông chùa. Trên Slack, một kỹ sư trẻ — vừa mới qua vòng phỏng vấn LeetCode sáu tháng trước — đang copy-paste Stack Overflow vào terminal. Anh ta biết `kubectl get pods`. Anh ta biết `docker logs`. Anh ta biết cú pháp `SELECT * FROM orders WHERE status = 'PENDING'`. Nhưng anh ta không biết tại sao khi `PGPOOL` báo `remaining connection slots are reserved for non-replication superuser connections`, việc restart pod không giải quyết vấn đề. Anh ta không biết rằng mỗi connection Java giữ một backend process phía Postgres, rằng mỗi backend process tốn ~10MB shared buffer, rằng khi `max_connections=100` bị chạm trần, việc phóng thêm pod chỉ làm queue chờ dài thêm ở phía client.

Sáu giờ sáng, một kỹ sư senior đăng nhập. Trong mười phút, bà ấy đọc hai thứ: `pg_stat_activity` và histogram của `pgbouncer_pool_client_active_connections`. Bà ấy thấy một query đang giữ lock 40 phút trên bảng `orders` vì `SELECT ... FOR UPDATE` không có timeout. Bà ấy `pg_cancel_backend(pid)`. Dashboard xanh lại. Bà ấy viết một dòng vào runbook: "Default `statement_timeout=30s` ở connection pool level, không phải ở query level." Và đi ngủ tiếp.

Sự khác biệt giữa hai người không phải IQ. Không phải kinh nghiệm năm tháng. Là **một người học syntax, một người học bản chất.** Người thứ nhất biết `kubectl` làm gì. Người thứ hai biết tại sao `kubectl` tồn tại — rằng nó chỉ là một HTTP client gọi vào `kube-apiserver`, rằng `kube-apiserver` chỉ là một wrapper quanh `etcd`, rằng `etcd` đang dùng Raft để đồng thuận, rằng Raft không thể giải quyết mọi partial failure, và rằng phần lớn những gì một kỹ sư làm trong production là điều phối giữa những hệ thống **không bao giờ có thể biết chắc** về nhau.

Cuốn sách này viết cho kỹ sư thứ nhất, trước khi anh ta trở thành người chịu trách nhiệm cho một hệ thống đang cháy lúc ba giờ sáng.

## Vấn đề của "biết dùng"

Có một sự bất đối xứng kỳ lạ trong công nghiệp phần mềm hiện đại: chưa bao giờ trong lịch sử, việc xây một thứ gì đó "chạy được" lại dễ đến thế. `spring init`, `go mod init`, `npx create-next-app`, `helm install`. Trong mười lăm phút, một người chưa từng viết một dòng code trước đó có thể có một API endpoint, một database, một dashboard Grafana, và một Kubernetes deployment — tất cả đều chạy. Và đây là điều nguy hiểm: sự dễ dàng này tạo ra ảo giác về năng lực.

Ảo giác ấy vỡ vào đúng khoảnh khắc hệ thống rời khỏi happy path. Khi 100 user hoạt động đồng thời, mọi thứ ổn. Khi 100,000 user đồng thời, Postgres bắt đầu timeout. Khi đó, `stack trace` không giải thích gì cả — nó chỉ nói "connection reset by peer". Để biết tại sao "connection reset", bạn phải hiểu rằng TCP là một state machine, rằng kernel của máy Postgres có một `backlog queue` giới hạn 128 mặc định, rằng khi queue đầy, SYN packet bị drop silently, rằng từ phía client điều đó trông giống hệt như "network issue" nhưng thực ra là **application-level backpressure đã leak xuống transport layer.**

Không có một cuốn tutorial nào trên thế giới dạy bạn điều đó. Tutorial dạy bạn cú pháp `app.get("/users", handler)`. Bản chất của TCP backlog nằm ở một nơi hoàn toàn khác — trong man page của `listen(2)`, trong Linux kernel source, trong một bài blog của Cloudflare viết năm 2016. Và bạn chỉ đi tìm nó khi đã một lần bị nó đánh gục.

## Hai loại kiến thức

Có hai loại kiến thức kỹ thuật, và chúng không thể thay thế cho nhau.

Loại thứ nhất là **kiến thức bề mặt**: cú pháp, API, tên hàm, flag command line, tên annotation. Loại này dễ học, dễ quên, và dễ bị thay thế — bởi Google, bởi autocomplete, bởi LLM. Một người làm nghề mười năm chỉ có loại kiến thức này về bản chất không khác một sinh viên mới ra trường, chỉ khác ở số lượng cú pháp đã memorize.

Loại thứ hai là **kiến thức về bản chất**: tại sao một công nghệ tồn tại, nó giải quyết vấn đề gì, nó đánh đổi điều gì, cơ chế nội tại của nó là gì, nó sẽ gãy ở đâu khi vượt giới hạn. Loại này khó học — vì nó đòi hỏi đọc source code, đọc paper gốc, đọc post-mortem của các incident lớn. Nhưng khi đã có, nó không bao giờ lỗi thời. Một người hiểu tại sao Kafka chọn append-only log sẽ hiểu tại sao SQLite chọn WAL, tại sao Postgres chọn MVCC, tại sao blockchain chọn Merkle tree — vì tất cả đều là biến thể của cùng một ý tưởng: **immutable data + ordered log là cách duy nhất để đạt durability và replay-ability cùng lúc.**

Cuốn sách này không dạy syntax. Có hàng triệu trang web dạy điều đó tốt hơn tôi. Cuốn sách này dạy tại sao — và tại sao thường chỉ trở nên rõ ràng khi bạn nhìn vào bối cảnh lịch sử: vấn đề gì đã tồn tại trước khi công nghệ này ra đời, những người tạo ra nó đang cố chạy trốn điều gì, và họ đã hy sinh gì để có được thứ họ có.

## Triết lý của cuốn sách

Mỗi chương trong cuốn sách này được viết theo cùng một khung sáu phần, và khung ấy không phải tự ý. Nó phản ánh cách con người thực sự hiểu một công nghệ — ngược lại với cách tutorial thường dạy.

Phần **Bối cảnh lịch sử** đặt công nghệ vào đúng khoảnh khắc ra đời. Linux không ra đời trong chân không; nó ra đời trong một thế giới nơi Unix bị thương mại hóa đến mức sinh viên không thể đọc source code, và Minix thì quá academic để chạy production. Kafka không ra đời trong chân không; nó ra đời tại LinkedIn năm 2010 khi đội ETL của họ không còn cách nào đồng bộ data giữa Oracle, Hadoop, và search index mà không viết N² integration. Khi bạn hiểu "trước khi có nó thì thế nào", bạn hiểu tại sao mỗi design decision là decision — chứ không phải ngẫu nhiên.

Phần **Vấn đề cốt lõi** khác với "nó dùng để làm gì". Redis không "dùng để cache". Redis tồn tại vì vào năm 2009, Memcached không có persistence, không có data structures ngoài string, và không có replication. Salvatore Sanfilippo cần một thứ có thể làm LIST và SORTED SET in-memory cho LLOOGG, một real-time analytics tool. Redis là phản ứng với một vấn đề cụ thể — không phải một giải pháp tổng quát. Khi bạn hiểu vấn đề cốt lõi, bạn biết **khi nào không nên dùng nó** — và đó thường là kiến thức có giá trị hơn khi nào nên dùng.

Phần **Cơ chế hoạt động bên trong** là nơi tutorial thất bại nặng nhất. Tutorial dừng ở API surface. Cơ chế đi xuống tới thuật toán, data structure, system call, memory layout. Bạn không thể debug một Redis chậm nếu không biết rằng Redis single-threaded, rằng `KEYS *` là O(N) blocking, rằng `SCAN` là alternative non-blocking dùng cursor-based iteration trên hash table internal. Bạn không thể tune JVM GC nếu không biết rằng G1 chia heap thành regions 1-32MB, rằng một "humongous object" là object > nửa region, rằng allocation pattern của bạn có thể khiến humongous allocations pile up và gây full GC không rõ nguyên nhân.

Phần **Trade-off và quyết định thiết kế** là phần quan trọng nhất về mặt kỹ thuật. Mọi công nghệ đều là sự đánh đổi, và ai không thấy trade-off thì chưa hiểu công nghệ. Go chọn GC đơn giản, tập trung vào pause time thấp — đánh đổi throughput. Java chọn GC phức tạp, generational — đánh đổi complexity. MongoDB chọn BSON — đánh đổi space cho schema flexibility. Postgres chọn MVCC — đánh đổi disk space (mỗi UPDATE tạo version mới) cho concurrent reads không block writes. Nếu ai đó nói với bạn "công nghệ X tốt hơn Y", họ hoặc đang bán một thứ, hoặc chưa hiểu cả X lẫn Y.

Phần **Entry point và luồng chạy thực tế** trả lời câu hỏi: "Khi tôi gõ lệnh, chính xác điều gì xảy ra?" Đây là phần hiếm khi được viết ra. Khi bạn gõ `java -jar app.jar`, có một chuỗi sự kiện: `execve()` syscall, kernel map ELF binary, dynamic linker `ld-linux.so` load shared libraries, `_start` → `__libc_start_main` → `main` của JVM (viết bằng C++), HotSpot parse arguments, bootstrap classloader, load `java.lang.Object`... và mất vài trăm millisecond trước khi dòng code Java đầu tiên của bạn được thực thi. Hiểu chuỗi sự kiện này là khác biệt giữa một người biết dùng và một người có thể debug cold start latency.

Phần cuối cùng, **Kết nối với các phần khác**, là nơi bức tranh ghép lại. Không có công nghệ nào tồn tại một mình. Netty không tồn tại nếu không có epoll; Spring WebFlux không tồn tại nếu không có Netty; virtual threads của Java 21 không tồn tại nếu không có Project Loom; Loom không cần thiết nếu đã có coroutine như Go — và Go không có những gì Java có vì Go chọn một con đường khác tại một giao lộ khác. Mọi thứ đều kết nối, và bức tranh ấy chỉ hiện ra khi bạn đã đi đủ xa.

## Ai nên đọc cuốn sách này

Nếu bạn đang đọc tutorial để học Spring Boot, cuốn sách này không dành cho bạn — ít nhất là chưa. Hãy đi học Spring Boot trước, bị nó đánh gục vài lần trong production, sau đó quay lại. Lúc ấy những gì tôi viết mới có ý nghĩa.

Nếu bạn đã dùng Kafka hai năm và vẫn chưa biết `ISR` là gì, hoặc tại sao `unclean.leader.election.enable=false` là default nhưng một số team vẫn bật nó lên — cuốn sách này dành cho bạn.

Nếu bạn đã từng có một đêm không ngủ vì một bug chỉ xảy ra trong production, không reproduce được trong staging, và cuối cùng phát hiện ra nó liên quan đến một dòng trong `sysctl.conf` mà không ai nhớ đã set từ bao giờ — cuốn sách này dành cho bạn.

Nếu bạn muốn đọc một lần, rồi không bao giờ phải Google lại những thứ cơ bản nữa — cuốn sách này dành cho bạn, nhưng với một lời cảnh báo: không tồn tại cách đọc một lần rồi nhớ. Cuốn sách này cần được đọc, bị quên, được thử thực hành, bị đánh gục, rồi đọc lại. Kiến thức về bản chất không vào được não qua đường mắt.

## Roadmap

Phần I — **Foundations** — đặt nền móng: tại sao hệ thống phân tán thất bại (fallacies), Linux kernel, memory model, I/O và syscalls, networking. Không có phần này, mọi thứ phía trên đều là mê tín dị đoan.

Phần II và III — **Java và Go** — hai con đường rẽ nhánh từ cùng một bài toán: ngôn ngữ cho hệ thống server-side hiện đại. Hai triết lý đối lập: Java chọn abstraction và ecosystem; Go chọn simplicity và tooling. Đọc cả hai để hiểu tại sao không có ngôn ngữ nào thắng.

Phần IV — **Messaging** — Kafka và gia đình message queue. Tại sao chúng tồn tại, tại sao append-only log là ý tưởng xuất sắc nhất của thập kỷ 2010, và tại sao "exactly-once" là một khái niệm có ý nghĩa nhưng rất khó định nghĩa chính xác.

Phần V — **Storage** — Postgres, Redis, MinIO. Ba tầng lưu trữ với ba mục đích khác nhau. Tại sao MVCC, tại sao single-threaded Redis nhanh hơn multi-threaded database, tại sao object storage đã ăn mất thị phần file system.

Phần VI — **Infrastructure** — Docker, Kubernetes, Nginx, CDN. Lớp vỏ vận hành mà phần lớn kỹ sư coi là ma thuật. Mở nó ra để thấy bên trong chỉ là namespace, cgroup, iptables, và rất nhiều YAML.

Phần VII — **Synthesis** — ghép lại bức tranh. Tại sao distributed systems khó về bản chất, CAP theorem trong thực tế, observability, và cuối cùng là chương 39 — nơi một request duy nhất được theo dõi qua toàn bộ hệ thống, từ DNS đến database và ngược lại.

## Một lời cam kết với độc giả

Tôi không viết cuốn sách này để bán khóa học. Tôi không viết để tối ưu SEO. Tôi viết vì mỗi lần phải giải thích cho một kỹ sư trẻ "tại sao `kubectl apply` lại chậm thế", tôi lại ước có một nơi để chỉ họ đọc — một nơi không nói dối về complexity, không giả vờ mọi thứ đơn giản, không bán "best practices" mà không giải thích bối cảnh.

Cuốn sách sẽ có chỗ sai. Công nghệ thay đổi nhanh. Một số chi tiết về io_uring sẽ lỗi thời trong hai năm nữa. Nhưng bản chất thì ít thay đổi hơn người ta tưởng: lý do epoll tồn tại năm 2002 cũng là lý do io_uring tồn tại năm 2019 — chỉ là phiên bản mới hơn của cùng một cuộc chiến với syscall overhead. Nếu bạn hiểu bản chất, bạn sẽ tự đọc được phiên bản mới khi nó ra đời. Đó là mục tiêu thực sự của cuốn sách: không dạy bạn cá, mà dạy bạn cách đọc nước.

Bắt đầu từ chương 01 — tại sao hệ thống thất bại. Trước khi xây, phải biết cái gì làm sập. Trước khi dùng công nghệ, phải biết nó chạy trốn khỏi thất bại nào. Mọi cuốn sách kỹ thuật tử tế đều bắt đầu từ thất bại, vì thành công trong hệ thống phân tán chỉ là những thất bại tạm thời chưa xảy ra.
