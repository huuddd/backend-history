# 07 — JVM Internals

## 1. Bối cảnh lịch sử: một VM cho mọi nhu cầu

Năm 1999, Sun mua lại công ty **LongView Technologies** — nhóm đã phát triển **HotSpot VM**. Trước đó, JVM của Sun dùng pure interpret + basic JIT. HotSpot đưa ý tưởng mới: **adaptive optimization** — không compile hết mọi method, chỉ compile "hot spot" (method chạy nhiều), dựa trên profile runtime. Với method nguội, interpret là đủ — tiết kiệm memory cho native code và compile time.

HotSpot trở thành JVM chính của Sun (và sau đó Oracle). Đến nay, "JVM" trong đa số context nghĩa là HotSpot. Các JVM khác tồn tại — **Eclipse OpenJ9** (từ IBM, tối ưu cho container, memory nhỏ), **GraalVM** (Oracle Labs, với Graal JIT thay C2 và native-image AOT), **Azul Zing/Prime** (commercial, với C4 GC pause <10ms trước khi ZGC xuất hiện) — nhưng HotSpot là default.

HotSpot không phải "VM chạy bytecode". Nó là một **runtime system** phức tạp: classloader, JIT, garbage collector, monitor (lock), JNI, debugging interface, profiling agent. Mỗi subsystem là một dự án con, mỗi cái có lịch sử tiến hóa riêng. Hiểu HotSpot là hiểu 30 năm engineering về performance runtime.

## 2. Vấn đề cốt lõi: JVM giải quyết gì

JVM phải:
1. **Abstract hardware**: bytecode là portable; JVM translate sang machine code cụ thể. Từ x86-64 desktop đến ARM Cortex-M micro.
2. **Quản lý memory**: heap allocation, GC, layout của object — tất cả JVM chịu trách nhiệm.
3. **Enforce safety**: verify bytecode trước khi chạy (type-safe, không overflow stack, không access memory không được phép). JVM là một security boundary.
4. **Provide concurrency primitives**: synchronized, volatile, Thread, monitor — map xuống OS primitive (mutex, condition variable) một cách portable.
5. **Dynamic linking**: class load on demand, resolve symbolic reference lúc runtime. Không như C với static linker.

Mỗi điểm trên đều không trivial. Verifier của JVM là một formal proof system nhỏ. GC là nghiên cứu 50 năm. JIT compiler là compiler full-fledged trong binary. **JVM là hệ điều hành mini trong process của bạn.**

## 3. Cơ chế hoạt động bên trong

### 3.1. Kiến trúc JVM

```
┌───────────────────────────────────────────┐
│                 JVM Process                │
├──────────────┬────────────────────────────┤
│ ClassLoader  │ Runtime Data Areas          │
│ Subsystem    │ ├─ Heap (shared)            │
│              │ ├─ Metaspace (class meta)   │
│              │ ├─ JVM Stack (per thread)   │
│              │ ├─ PC Register (per thread) │
│              │ └─ Native Stack (per thread)│
├──────────────┴────────────────────────────┤
│ Execution Engine                           │
│ ├─ Interpreter                             │
│ ├─ JIT Compiler (C1 + C2)                  │
│ └─ Garbage Collector                       │
├───────────────────────────────────────────┤
│ JNI (Java Native Interface)                │
└───────────────────────────────────────────┘
```

Mỗi area có vai trò cụ thể, và mỗi area là nguồn của một lớp bug và performance issue đặc trưng.

### 3.2. Class loading — từ `.class` đến memory

Khi JVM cần dùng class `com.example.Foo` lần đầu, nó thực hiện 3 giai đoạn:

**Loading**: classloader tìm file `com/example/Foo.class` trên classpath (jar hoặc directory), đọc binary, parse thành internal data structure (constant pool, method table, field table). Lưu trong **Metaspace** (từ Java 8; trước đó là PermGen với lỗi OOM PermGen nổi tiếng).

**Linking**: ba bước con.
- *Verification*: bytecode hợp lệ? Stack không overflow? Type consistency? Đây là security pillar của Java — bytecode từ untrusted source không thể crash JVM hay vượt quyền.
- *Preparation*: allocate static field, gán default value (0, null, false). Chưa chạy `<clinit>`.
- *Resolution*: thay symbolic reference (ví dụ "class Bar" trong constant pool) bằng direct reference (pointer vào Metaspace của Bar). Có thể lazy.

**Initialization**: chạy static initializer block và static field initialization. Đây là lúc `static final int X = 42;` được ghi, `static { ... }` được execute. Theo JLS, `<clinit>` được đảm bảo chạy đúng một lần, thread-safe — JVM dùng lock để bảo vệ.

### 3.3. ClassLoader hierarchy

JVM không có một classloader. Có nhiều, sắp xếp theo **parent-delegation model**:

```
Bootstrap ClassLoader (native C++, load java.base, java.lang.*)
  ↑
Platform ClassLoader (load JDK modules)
  ↑
Application ClassLoader (load app classpath)
  ↑
Custom ClassLoader (Tomcat WebappClassLoader, Spring, OSGi bundle, v.v.)
```

Khi load class, classloader **delegate lên parent trước**. Nếu parent không tìm thấy, tự tìm. Lý do: đảm bảo class core (như `java.lang.String`) luôn load bởi bootstrap, không bị override bởi custom classloader — ngăn malicious code thay `String`.

**ClassLoader hell**: cùng class name, cùng bytecode, nhưng load bởi hai classloader khác nhau → JVM coi đây là **hai type khác nhau**. `instanceof` fail, `ClassCastException` trong khi code nhìn như đúng.

Ví dụ thực: Tomcat cho mỗi webapp một `WebappClassLoader` riêng. Hai webapp cùng dùng `commons-logging.jar` → hai class `Logger` khác nhau trong JVM. Nếu một bean shared giữa hai webapp (ví dụ qua JNDI), `ClassCastException` xuất hiện. OSGi amplify vấn đề với hundreds classloader.

Giải pháp Java 9+: **Module system (Jigsaw)** — explicit về module dependency và visibility. Adoption chậm vì ecosystem library không migrate hết.

### 3.4. JIT Compilation — chi tiết

HotSpot bắt đầu mọi method bằng **interpreter** (template interpreter — pre-generated asm code cho mỗi bytecode, chạy relatively fast cho interpreter). Interpreter increment counter mỗi lần method được invoke, mỗi lần loop back-branch.

Khi counter vượt ngưỡng:
- **Tier 1**: nhẹ, compile nhanh — trước C1, giờ thường skip.
- **Tier 3 (C1 with profiling)**: C1 compile, nhưng kèm profile instrumentation — đếm branch taken, type at call site, null check hit.
- **Tier 4 (C2)**: full optimization. Dùng profile từ tier 3.

C1 vs C2:
- **C1**: ~10ms compile, 3× nhanh hơn interpret. Dùng cho code path khởi động.
- **C2**: ~100ms compile, 10-100× nhanh hơn interpret. Dùng cho hot path lâu dài.

C2 optimization nổi bật:
- **Inlining**: copy body of small callee vào caller. Giảm call overhead, mở cửa cho optimization tiếp theo (constant fold, dead code elimination).
- **Escape analysis**: object không "thoát" method (không return, không store vào field) → allocate trên stack, không heap → không GC. Một phần lý do Java không quá chậm dù tạo nhiều object.
- **Loop unrolling**: lặp vài iteration inline. Tốn binary size, giảm loop overhead.
- **Vectorization (SIMD)**: batch operation qua AVX2/AVX-512 instruction. Tự phát hiện loop pattern phù hợp.
- **Lock elision**: nếu lock không thật sự cần (không share), remove.
- **Null check elimination**: nếu prove reference không null, skip check.

**Deoptimization**: C2 optimization có thể dựa trên assumption (ví dụ "class Foo không có subclass" → inline method). Nếu assumption sai (class mới load), JVM "deopt" — throw away native code, revert về interpreter, recompile. Đây là lý do Java runtime "speculative optimization" — aggressive, fall back khi sai.

Trade-off: profile-guided optimization mạnh nhưng không **predictable**. Benchmark cùng code có thể ra kết quả khác giữa các lần run vì JIT compile path khác nhau. Cần `-XX:-TieredCompilation -XX:+PrintCompilation` để debug. JMH (Java Microbenchmark Harness) tồn tại để kiểm soát — warm-up phase, blackhole, fork — vì microbenchmark Java không tin được nếu không care.

### 3.5. JVM startup sequence

Khi bạn `java -jar app.jar`:

1. OS exec JVM binary (`java` executable, khoảng 10MB, viết C++).
2. JVM parse arguments (-Xmx, -XX flag). Parse manifest của jar để tìm Main-Class.
3. Init HotSpot: allocate heap (reserve, chưa commit), init GC, init JIT subsystem.
4. Create main thread.
5. Bootstrap classloader load `java.base` module — `Object`, `String`, `Class`, exception class, v.v. Rất nhiều class core load lúc startup — ngay cả empty `public static void main() {}` cũng load vài trăm class.
6. System property init (user.dir, java.version, line.separator, v.v.).
7. Load main class.
8. Run `<clinit>` của main class chain (static initialization).
9. Call `main(String[] args)`.
10. Khi `main()` return và không non-daemon thread nào sống, JVM shutdown: run shutdown hook, run finalizer (deprecated), exit.

Tổng thời gian từ `exec()` đến `main()` body: 100-500ms cho app nhỏ, 1-5 giây cho Spring Boot (load thousands class). Đây là "cold start problem" của Java — là killer cho serverless (Lambda) vì mỗi request có thể trigger cold start.

Mitigation:
- **Class Data Sharing (CDS)**: dump class metadata vào file; JVM mmap thay vì parse lại. `-Xshare:dump`. Tiết kiệm ~50% startup.
- **AppCDS**: CDS nhưng cho class của app, không chỉ JDK. Java 10+.
- **GraalVM native-image**: AOT compile, không JIT, không warm-up. Start 10-100ms. Đánh đổi: không hỗ trợ full dynamic features.

### 3.6. Heap sizing: -Xms và -Xmx

`-Xms`: initial heap. JVM reserve (và thường commit) ngay lúc start.
`-Xmx`: max heap. JVM có thể expand lên tới đây.

Nếu `-Xms < -Xmx`: JVM start với heap nhỏ, expand khi cần. Expansion là cost (phải coordinate với GC). **Production rule: set `-Xms = -Xmx`** — tránh expansion pause, tránh surprise OOM khi expansion fail vì OS không có RAM.

Container: nếu `-Xmx` > memory limit của container, OOMKiller của kernel giết process khi heap + metaspace + native > limit. Java 10+ có `-XX:+UseContainerSupport` (default on) đọc cgroup limit và cap default heap. Nhưng safer là set explicit.

**Rule of thumb cho container**: `-Xmx` = 70-80% memory limit. Còn lại cho Metaspace (~128MB), native (thread stack, JNI, direct buffer), OS overhead. Nếu dùng Netty/Kafka client với direct buffer, cần thêm cho off-heap.

### 3.7. GC algorithm — 25 năm tiến hóa

**Serial GC** (early JVM, giờ chỉ cho embedded): một thread, full stop-the-world. Đơn giản, heap nhỏ (<100MB). Không dùng production hiện đại.

**Parallel GC** (default Java 8): multiple thread cho young gen collection và old gen collection. Full STW nhưng phân công thread — giảm pause linear với core count. Target throughput, không target latency. Pause có thể 100ms-vài giây trên heap lớn.

**CMS (Concurrent Mark Sweep)**: khởi đầu của GC concurrent. Mark và sweep song song với app thread, chỉ STW trong init-mark và remark. Pause ngắn hơn Parallel. Vấn đề: fragmentation (không compact), và concurrent mode failure fallback về full STW. Deprecated Java 9, remove Java 14.

**G1 GC (Garbage First)** (default Java 9+): chia heap thành **region** (1-32MB). Young gen và old gen không contiguous — là set of region. Mỗi GC cycle, G1 chọn region có rác nhiều nhất (garbage first) collect. Incremental compaction. Predictable pause target (`-XX:MaxGCPauseMillis=200`) — G1 schedule để đạt target này. Default cho heap 4GB-100GB.

**ZGC** (Java 11 experimental, 15 production, 21 generational): target pause **<1ms**, bất kể heap size (TB scale). Cơ chế:
- **Colored pointer**: 64-bit pointer dùng 4 bit metadata (mark state), 44 bit address. MMU chỉ dùng 44 bit thực.
- **Load barrier**: mỗi read object, check mark bit. Nếu need relocation, do inline.
- **Concurrent everything**: mark, relocate, remap — tất cả concurrent với app.

Đánh đổi ZGC: CPU overhead cao hơn (load barrier trên mọi read), heap footprint lớn hơn (colored pointer), không tối ưu throughput bằng G1. Dùng khi latency là king.

**Shenandoah** (Red Hat, OpenJDK từ 12): gần như ZGC về design và target — concurrent compaction, <10ms pause. Đến từ team khác nên competing. Trong production: không khác biệt đáng kể, cả hai đều xuất sắc cho low-latency.

**Epsilon** (Java 11): "no-op GC". Allocate đến khi hết heap, rồi OOM. Dùng cho: benchmark (GC không nhiễu), short-lived batch job (run và die, không GC cần), testing memory allocation rate.

Chọn GC nào:
- Throughput batch → Parallel.
- Balanced (web service) → G1 default.
- Low latency (trading, real-time) → ZGC.
- Memory-constrained container → Serial hoặc Parallel (ít overhead).
- Test allocation → Epsilon.

## 4. Quyết định thiết kế

### 4.1. Metaspace thay PermGen

Trước Java 8: class metadata trong **PermGen** — phần của heap với size cố định (`-XX:MaxPermSize`). Chạy web app với class loading/unloading nhiều (hot redeploy trong Tomcat) → PermGen fragment, eventually `OutOfMemoryError: PermGen space`. Rất phổ biến, vô cùng khó chịu.

Java 8: PermGen đi, **Metaspace** đến. Metaspace ở **native memory** (ngoài heap), grow dynamic theo nhu cầu. Default unlimited (đến max native), nhưng có thể cap với `-XX:MaxMetaspaceSize`. Ý tưởng: thay vì OOM heap, dùng native memory vốn dồi dào.

Đánh đổi: nếu có bug class leak (classloader không GC), Metaspace grow unbound, eventually ăn hết native memory máy. Fix: set `MaxMetaspaceSize` trong container.

### 4.2. Compressed OOPs

Trên 64-bit JVM, reference mặc định 64 bit → heap object có field reference tốn gấp đôi so với 32-bit JVM. Overhead đáng kể cho heap nhiều object nhỏ.

**Compressed OOPs** (Java 6+): nếu heap ≤32GB, reference dùng 32 bit, scale ×8 để access (object align 8 byte). Giảm memory footprint ~20-30% cho typical app. Default on khi `-Xmx ≤ 32G`.

Điểm lạ: tăng heap từ 31GB lên 33GB có thể **tăng memory footprint** (vì tắt compressed OOPs) và giảm throughput (vì reference lớn hơn, cache miss nhiều hơn). Best practice: hoặc ≤30GB, hoặc ≥40GB — tránh vùng giữa.

### 4.3. Biased locking — đã chết vì virtual thread

Trước Java 15: **biased locking** optimize single-thread synchronize case. Lần đầu thread lock object, "bias" object về thread đó — subsequent lock là no-op trừ khi thread khác contend.

Tiết kiệm vài nanosecond cho single-thread case. Nhưng trong modern Java (concurrent util, ConcurrentHashMap), biased locking ít payoff. Complexity trong JVM codebase lớn.

Java 15 deprecated, Java 21 disabled by default. Và virtual thread không tương thích với biased locking — nên Loom là lý do cuối để kill.

## 5. Entry point: "Hello World" thực sự

Code:
```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello");
    }
}
```

Khi `java Hello`:

1. OS exec `java` binary.
2. JVM start, load `java.base` (~2000 class trong jimage), verify, prepare.
3. `java.lang.System.<clinit>` chạy: setup `System.out` = PrintStream wrap FileDescriptor.out.
4. Find `Hello.class` trên classpath.
5. Load + verify + link Hello.
6. Resolve `main` signature.
7. Run `Hello.<clinit>` (không có ở đây, nhưng JVM vẫn check).
8. Invoke `main(String[])` qua reflection-like mechanism (thực ra JIT-assembly stub).
9. `main` execute bytecode:
   - `getstatic System.out` → push PrintStream reference.
   - `ldc "Hello"` → push String reference (được intern từ constant pool).
   - `invokevirtual PrintStream.println(String)` → call.
10. `println` eventually call `FileOutputStream.write` → JNI → OS `write(1, "Hello\n", 6)`.
11. `main` return. Main thread complete. Không non-daemon thread → JVM shutdown.
12. Run shutdown hook (none here). GC finalize (finalizers deprecated but still). Exit.

Total time: ~50-100ms trên laptop. 99% là JVM startup; 1% là "Hello" thực sự.

## 6. Kết nối với các phần khác

Khi đọc **Java Memory Model** (chương 8), bạn sẽ thấy happens-before được implement bằng memory barrier trong JIT output, monitor dùng lock object header (mark word). Không có nothing là "free" — mỗi synchronize tạo instruction thực trên CPU.

Khi đọc **Java Concurrency** (chương 9), bạn sẽ thấy `ExecutorService`, `ThreadPoolExecutor` được build trên thread primitive của JVM. Virtual thread là Continuation trong JVM — frame lưu heap, mount/unmount.

Khi đọc **Spring Boot Internals** (chương 11), auto-configuration dựa trên classpath scan — cơ chế classloader làm nền. `@ConditionalOnClass` check class presence qua reflection.

Khi đọc **Kafka Streams** (chương 24), bạn sẽ thấy JVM GC tuning là bắt buộc cho stream processor state lớn — G1 với region size đúng, heap big enough, đôi khi ZGC cho low-latency streaming.

---

JVM là kiệt tác kỹ thuật mà phần lớn Java developer chưa bao giờ nhìn vào. Code bạn viết chạy trên tầng trừu tượng rất cao — nhưng khi production gặp full GC 30 giây, hoặc "ClassCastException: Foo cannot be cast to Foo", hoặc "OutOfMemoryError: Metaspace" — bạn phải xuống layer. JVM không phải ma thuật; nó là C++ code bạn có thể đọc, là thuật toán GC bạn có thể hiểu, là JIT compiler bạn có thể tune. Mỗi bug production là cơ hội đi sâu thêm một tầng. Sau vài năm, những câu "tại sao heap không giảm sau GC" hay "tại sao JIT không inline method này" không còn mystery — chúng là những câu hỏi với câu trả lời cụ thể, trong log `-XX:+PrintGCDetails` và `-XX:+PrintCompilation`, đang chờ bạn đọc.
