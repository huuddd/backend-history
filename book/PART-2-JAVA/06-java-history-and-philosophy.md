# 06 — Java: Lịch sử và Triết lý

## 1. Bối cảnh lịch sử: một ngôn ngữ cho máy TV

Năm 1990, tại Sun Microsystems, một nhóm kỹ sư do James Gosling dẫn đầu được giao một dự án không liên quan đến server: xây dựng phần mềm cho thế hệ set-top box và thiết bị điện tử tiêu dùng mới. Dự án có tên nội bộ là **Green Project**. Mục tiêu: một ngôn ngữ có thể chạy trên nhiều loại chip (ARM, MIPS, SPARC — không biết trước cái nào sẽ thắng trong embedded market), với memory nhỏ (vài MB), và đủ an toàn để chạy code từ nguồn không tin cậy (vì set-top box sẽ tải code từ cable network).

Gosling ban đầu cố mở rộng C++ cho nhu cầu này. Anh thất bại. C++ có quá nhiều undefined behavior, memory management thủ công không chịu được cho embedded (leak giết thiết bị), và không có cách nào làm bytecode portable giữa các chip.

Năm 1991, Gosling bắt đầu viết ngôn ngữ mới từ đầu, đặt tên **Oak** (theo cây sồi ngoài cửa sổ văn phòng). Triết lý: **Write Once, Run Anywhere**. Compile thành bytecode trung lập (không target chip cụ thể), có một virtual machine nhỏ interpret bytecode trên mỗi chip. Garbage collection thay cho manual memory management. No pointer arithmetic để tránh memory corruption. Strong typing, runtime check cho array bound để tránh buffer overflow.

Đến năm 1993-1994, Green Project chưa tìm được khách hàng thương mại — thị trường set-top box chưa chín. Nhưng World Wide Web đang bùng nổ. Sun pivot Oak sang target "Java applet" — code chạy trong browser. Đổi tên thành **Java** (vì Oak đã có trademark). Năm 1995, Netscape Navigator 2.0 tích hợp Java runtime. Đột nhiên, bất kỳ ai viết code Java có thể deploy đến hàng triệu browser. Java bùng nổ.

Ironically, vision gốc (applet trong browser) chết sau 10 năm — Flash thắng, rồi HTML5 giết cả hai. Nhưng Java survived vì lý do không ai đoán được: **server-side**. Enterprise cần một ngôn ngữ type-safe, GC-managed, portable, với thư viện phong phú. Java thỏa mãn cả bốn. Đến năm 2000, J2EE (Java 2 Enterprise Edition) thống trị enterprise server. Đến 2010, Java là ngôn ngữ #1 thế giới theo nhiều metric.

Bài học: không thể dự đoán công nghệ sẽ thắng ở đâu. Java target TV, end up ở server. HTTP target document sharing, end up làm platform của mọi thứ. **Công nghệ bền vì flexible, không vì được design đúng cho use case.**

## 2. Vấn đề cốt lõi: cái chết của C++ trên server

Đầu thập kỷ 1990, server enterprise chạy chủ yếu C++. Các công ty nhận ra vấn đề:

**Memory bug chiếm 60-70% production incident.** Dangling pointer, double-free, buffer overflow, memory leak. Không phải do kỹ sư kém — mà do C++ cho phép quá nhiều thứ mà compiler không thể verify. Một hệ thống 5 triệu dòng C++ sẽ luôn có vài bug memory latent, và chúng sẽ xuất hiện vào lúc tồi tệ nhất.

**Portability kém.** Mỗi OS có quirk riêng về thread API, socket API, file path. Code phát triển trên Solaris không chạy trên AIX mà không #ifdef hàng trăm dòng. Cross-platform build hệ thống (autotools, CMake sau này) là ngành công nghiệp riêng.

**Build time thảm hại.** Template metaprogramming mạnh nhưng compile time tính bằng giờ cho dự án lớn. Change một header = recompile toàn bộ. Kỹ sư C++ đi uống cà phê mỗi lần rebuild.

Java phản ứng với cả ba:
- **GC** loại bỏ memory bug theo thiết kế. Không có dangling pointer vì không có pointer. Không có double-free vì không có manual free. Memory leak vẫn có thể (giữ reference không dùng), nhưng loại đó detect được.
- **JVM** làm portability là default. Compile một lần ra bytecode, chạy mọi nơi có JVM. Thread API, socket API, file API — JVM abstract OS.
- **Compilation model đơn giản hơn.** Không template preprocessor phức tạp; compile file đơn lẻ, link thời runtime qua classloader. Build time hợp lý cho codebase lớn.

Trade-off: Java chậm hơn C++ ở throughput thuần (GC overhead, runtime type check, JIT warm-up). Nhưng với server workload, chậm hơn 20% không phải vấn đề — bug ít hơn 10× là vấn đề lớn. Industry chọn trade-off này, và lịch sử đã xác nhận.

## 3. Cơ chế: triết lý "Write Once, Run Anywhere"

### 3.1. Bytecode và JVM

C++ compiler target machine code cụ thể: x86-64, ARM, v.v. Không thể chạy binary x86 trên ARM. Java compiler target **JVM bytecode** — một ISA ảo, không map trực tiếp lên chip nào.

Bytecode là stack-based (khác với register-based của chip thật). Ví dụ `a + b`:
```
iload_1        // push a lên operand stack
iload_2        // push b lên stack
iadd           // pop hai, push result
istore_3       // pop, store vào biến local 3
```

Đơn giản, dễ interpret. Nhưng chậm — mỗi instruction cần fetch, decode, dispatch. Interpret Java chạy chậm hơn C++ native 10-100×. Đây là lý do không ai thực sự **interpret** Java bytecode trong production.

### 3.2. JIT — từ interpret sang native

Sun thêm **JIT (Just-In-Time) compiler** vào JVM. Ý tưởng: interpret bytecode ban đầu để khởi động nhanh; khi phát hiện method "hot" (chạy nhiều), compile nó thành native machine code, lưu trong memory. Lần gọi sau dùng native code — nhanh bằng C++ (thậm chí có lúc nhanh hơn, vì JIT có runtime profile để optimize).

HotSpot JVM (từ 1999) là JIT implementation của Sun — đặt tên theo "compile the hot spots". HotSpot có hai tier:
- **C1 (Client)**: compile nhanh, optimization đơn giản. Dùng cho method mới chạy nhiều nhưng chưa rất hot. Target latency.
- **C2 (Server)**: compile chậm, optimization nặng (inlining, escape analysis, loop unrolling, vectorization). Dùng cho method rất hot. Target throughput.

Kết quả: Java service **ấm dần** theo thời gian. Lúc mới start, interpret, chậm. Sau vài phút traffic, C1 compile hot method. Sau vài chục phút, C2 compile những hot hơn. Throughput ổn định sau ~5-30 phút. Đây là lý do Java có "warm-up problem" — đo performance ngay sau start cho số xấu.

Giải pháp hiện đại: **GraalVM AOT (Ahead-of-Time)** compile toàn bộ app thành native binary trước. Start nhanh như Go (100ms), throughput gần JIT. Đánh đổi: binary size lớn, một số feature Java dynamic (reflection, dynamic proxy) cần config. Spring Native, Quarkus đều dựa trên GraalVM AOT.

### 3.3. Vấn đề thực tế của "Run Anywhere"

Slogan "Write Once, Run Anywhere" nổi tiếng đã bị chế thành "Write Once, Debug Everywhere". Platform-specific bug vẫn tồn tại vì nhiều lý do subtle:

- **Floating point**: Java ban đầu cố enforce IEEE 754 strict trên mọi platform — nhưng một số chip cũ không tuân thủ hoàn toàn, kết quả khác trên Windows vs Solaris vs Mac trong 0.00001%. `strictfp` keyword được thêm để ép strict. Sau 20 năm, Java 17 default là strict, `strictfp` deprecated.
- **Thread scheduling**: OS scheduler khác nhau. Một test chạy đúng trên Linux có thể race condition trên Windows do scheduler khác.
- **File path**: `\` vs `/`. `File.separator` là band-aid; bug vẫn xảy ra khi hardcode path.
- **Encoding**: default encoding khác giữa OS. Reading file không specify encoding → Windows UTF-8, Linux UTF-8, nhưng Windows legacy là CP1252. Bug classic. Java 18+ default UTF-8 everywhere — sau 25 năm mới fix.

Bài học: **abstraction luôn leaky**. JVM che giấu OS 95% thời gian; 5% còn lại, bạn phải biết OS bên dưới.

## 4. Các quyết định thiết kế và trade-off

### 4.1. No pointer arithmetic

C cho `p++` duyệt array qua pointer, fast. Nhưng cũng cho `p = (int*)0xDEADBEEF` — ghi vào memory ngẫu nhiên. Nguồn vô tận của bug.

Java: reference thay pointer. Không arithmetic. Không cast tùy tiện từ int sang reference. Array access qua index với runtime bound check (throw `ArrayIndexOutOfBoundsException` thay vì corrupt memory). Cost: bound check tốn ít cycle, nhưng JIT thường eliminate check khi prove được index trong range.

Đánh đổi: một số pattern C hiệu quả (ring buffer kiểu pointer, struct packing) khó viết. Nhưng 99% code không cần. Với 1% còn lại, có `sun.misc.Unsafe` (internal API, nay hạn chế) hoặc `Foreign Memory API` (Java 22+).

### 4.2. Garbage collection

Không manual `free()`. Không `delete`. Programmer không release object; GC phát hiện unreachable object và thu hồi.

Ưu:
- Memory safety by construction. Không dangling pointer (reference luôn valid đến khi được collect).
- Productivity — ít code quản lý memory.

Nhược:
- GC pause (stop-the-world) — latency unpredictable.
- Memory overhead 1.5-2× so với C/C++ (cho heap metadata, generational split, compaction space).
- Mất fine control — không thể "free này ngay" để giảm peak memory.

Các GC algorithm tiến hóa 25 năm (xem chương 7) để giảm pause. ZGC (Java 15+) đạt <1ms pause với TB heap — gần như thay thế lý do cần ngôn ngữ non-GC cho latency-sensitive workload.

### 4.3. Checked exception — quyết định gây tranh cãi nhất

Java unique trong việc có **checked exception**: compiler force declare hoặc catch exception. Ví dụ:
```java
public void readFile() throws IOException { ... }
```

Caller phải hoặc try/catch IOException, hoặc declare throws.

Ý định ban đầu: **buộc programmer nghĩ về failure mode**. Trên lý thuyết đẹp.

Thực tế: lạm dụng. Library designer declare checked exception cho mọi thứ, caller không biết xử lý sao, end up:
```java
try { ... } catch (Exception e) { throw new RuntimeException(e); }
```

Boilerplate khắp nơi. Kotlin, Scala bỏ checked exception hoàn toàn. Java cộng đồng thảo luận remove nhiều lần nhưng backwards compatibility ngăn.

Bài học: **force correctness không work nếu escape hatch quá dễ**. Programmer sẽ tìm cách lách, kết quả là code tệ hơn không có check.

### 4.4. Backwards compatibility cực đoan

Code Java 1.0 (1996) vẫn compile và chạy trên Java 21 (2023) trong hầu hết trường hợp. Sun (và Oracle sau này) commitment cao: deprecated không bao giờ remove.

Ưu: enterprise adoption. Ngân hàng có thể chạy code 20 năm tuổi. Library viết 15 năm trước vẫn dùng được.

Nhược: **language bloat**. `Vector`, `Hashtable` vẫn tồn tại dù `ArrayList`, `HashMap` tốt hơn. `Date` API ban đầu xấu đến mức phải đẻ `java.time` (Java 8) nhưng `Date` vẫn ở đó. Kỹ sư mới phải học cả hai.

Kết quả: Java 21 có 3 cách tạo datetime (Date, Calendar, java.time), 3 cách làm concurrency (Thread, ExecutorService, Virtual Thread), 2 module system (classpath, Jigsaw). Chọn đúng cần kinh nghiệm.

## 5. Entry point: các version mốc

**Java 1.0 (1996)**: ngôn ngữ ban đầu, applet, AWT. Thế giới của `HashTable` synchronized. Performance thảm họa.

**Java 1.2 (1998, "Java 2")**: Collections framework, JIT default on. Performance tăng 10×.

**Java 5 (2004)**: bước nhảy lớn. Generics (type-erased, debatable), annotation, autoboxing, enum, enhanced-for. Concurrency utilities (`java.util.concurrent`) — Doug Lea's `AtomicInteger`, `ConcurrentHashMap`, `ExecutorService`. Nền móng cho concurrent Java hiện đại.

**Java 7 (2011)**: try-with-resources (auto-close), diamond operator, `invokedynamic` instruction (enabler cho lambda, JRuby, Groovy).

**Java 8 (2014)**: cách mạng. Lambda expression, Stream API, `Optional`, `java.time`. Cả Java functional đến mức phần lớn codebase modern chỉ viết kiểu Java 8+. Vẫn là LTS phổ biến nhất trong enterprise (2024).

**Java 9 (2017)**: module system (Project Jigsaw). Chia JDK thành modules (`java.base`, `java.logging`, v.v.). Ý định tốt — encapsulation mạnh hơn, start nhanh hơn. Adoption chậm — phần lớn dự án vẫn dùng classpath.

**Java 11 (2018)**: LTS. HTTP Client chuẩn (thay Apache HttpClient cho nhu cầu cơ bản). Remove Java EE modules (CORBA, JAXB, v.v. — phải add lại nếu cần). `var` local type inference.

**Java 17 (2021)**: LTS. Sealed class (hierarchies kín, enabler cho pattern matching), pattern matching preview, ZGC production-ready. Records (Java 14, ổn định 16) — `record Point(int x, int y) {}` gần Kotlin data class.

**Java 21 (2023)**: LTS. **Virtual threads** (Project Loom) — sự thay đổi lớn nhất của Java concurrency model từ 2004. Pattern matching cho switch. Record pattern. Sequenced collection.

Nhịp độ release hiện: 6 tháng/release, LTS mỗi 2 năm. Oracle đẩy cộng đồng lên version mới nhanh — khác hẳn giai đoạn 2010s khi một release mất 3-5 năm.

## 6. Project Loom và Virtual Threads — triết lý đã đổi

Project Loom (bắt đầu 2018, ổn định Java 21) là dự án gây tranh cãi nhất của Java thập kỷ.

**Vấn đề**: Java thread = OS thread. Mỗi OS thread có stack ~512KB (tune được, nhưng không dưới 128KB an toàn). 10,000 thread = 5GB RAM chỉ cho stack. Plus context switch overhead ở quy mô lớn. Đây là lý do servlet model (1 thread/request) không scale được quá vài ngàn concurrent request.

Giải pháp thập kỷ 2010: **reactive programming**. Spring WebFlux, RxJava, Reactor, CompletableFuture chain. Non-blocking, ít thread. Nhưng code phức tạp — callback hell, debug khó, stack trace mất ngữ nghĩa, backpressure là concept khó.

Loom nói: **điều đó không cần thiết**. Ta có thể multiplex nhiều virtual thread trên ít OS thread, runtime quản lý. Programmer viết blocking code thông thường. Khi virtual thread block (on I/O, lock, Thread.sleep), JVM unmount nó khỏi OS thread — stack frame được cất vào heap. OS thread free để chạy virtual thread khác. Khi I/O complete, virtual thread được remount vào OS thread có sẵn và tiếp tục.

Kết quả: **servlet model suddenly scalable**. Một server với 100 OS thread có thể phục vụ 1 triệu concurrent request, mỗi request là một virtual thread block bình thường trên DB call, HTTP call. Không reactive, không callback, không CompletableFuture chain. Code trông như năm 2005, hiệu quả như năm 2025.

Implication lớn: **reactive programming có thể không cần thiết nữa** cho 90% use case. Spring 6 đã thêm support cho blocking-style với virtual thread. Thời đại của WebFlux có thể đang qua (dù vẫn hữu ích cho streaming, backpressure-sensitive workload).

Ironic: Java mất 15 năm để implement cái Go đã có từ 2009 (goroutine). Triết lý OOP của Java đã khiến concurrency là "thread = object" — nặng. Go chọn "goroutine = coroutine" — nhẹ. Java cuối cùng thừa nhận Go đã đúng và copy.

Bài học: không có ngôn ngữ nào "tốt nhất mãi mãi". Mỗi ngôn ngữ đều có điểm mù. Java mù về lightweight concurrency 15 năm; Go mù về type safety sâu (generics mới có 2022); Python mù về performance mãi mãi. Chọn đúng ngôn ngữ là biết điểm mù của từng cái.

## 6.5. Kết nối với các phần khác

Khi đọc **JVM Internals** (chương 7), bạn sẽ thấy HotSpot, classloader, JIT là cách JVM biến triết lý "Write Once, Run Anywhere" thành hiện thực.

Khi đọc **Java Memory Model** (chương 8), bạn sẽ hiểu happens-before, volatile, synchronized — những công cụ phải có vì Java cho phép shared mutable state, khác với functional language.

Khi đọc **Spring Boot** (chương 11), bạn sẽ thấy toàn bộ ecosystem được xây trên Java triết lý: IoC, DI, annotation-driven, convention over configuration. Spring là hiện thân lớn nhất của Java philosophy.

Khi đọc **Go History** (chương 14), so sánh thú vị: Go đẻ ra để **khắc phục đau khổ của Java/C++ tại Google**. Startup nhanh, binary tĩnh, concurrency model đơn giản, type system tối giản. Go là phản đề của Java ở nhiều mặt — và đó là điểm.

---

Java ba mươi năm là câu chuyện dài về sự adaptation. Ngôn ngữ sinh cho TV, thành ngôn ngữ của enterprise server. Ngôn ngữ với philosophy "verbose là tốt", học functional từ Scala và Kotlin. Ngôn ngữ với "thread = object heavy", học lightweight concurrency từ Go. Mỗi lần thị trường đẩy, Java thích nghi — chậm, cautious, backwards-compatible. Đây là cả điểm mạnh (adoption) và điểm yếu (bloat).

Nếu bạn viết code backend năm 2025, Java 21 với Spring Boot là chọn lựa conservative và hợp lý. Không phải vì đẹp nhất — vì **ổn định nhất, ecosystem rộng nhất, tuyển dụng dễ nhất**. Những thứ này quan trọng hơn sự hoàn hảo về ngôn ngữ. Đó là bài học Java dạy cho toàn ngành.
