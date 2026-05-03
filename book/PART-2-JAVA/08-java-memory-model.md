# 08 — Java Memory Model

## 1. Bối cảnh lịch sử: một lời hứa bị phá vỡ

Năm 1995, Java 1.0 có "memory model" — một đoạn văn trong spec, mơ hồ, đầy ambiguity. Đến năm 2000, một nhóm researchers (Bill Pugh, Doug Lea, Jeremy Manson, và những người khác) chứng minh rằng memory model ban đầu **bị hỏng về mặt toán học**: có pattern code trong đó JIT optimization hợp lệ theo spec tạo ra hành vi mà programmer không thể dự đoán hoặc tránh. Double-checked locking — pattern được tutorial khuyên dùng cho singleton — **không hoạt động** dưới memory model cũ. Volatile không đảm bảo visibility như tưởng tượng. Final field có thể được thấy dưới giá trị partial-constructed.

JSR-133 (Java Specification Request 133), từ 2001-2004, viết lại Java Memory Model. Java 5 (2004) là phiên bản đầu tiên có **JMM đúng**. Đây là lần duy nhất trong lịch sử Java một phần của ngôn ngữ được redesign vì "cái cũ sai, không fix được". Nó chỉ ra rằng: **concurrent programming không thể "just work" trên mô hình intuitive**; nó cần formal model, và formal model là thứ khó kỹ sư bình thường đọc.

Tại sao quan trọng cho engineer không làm JVM? Vì mọi framework concurrent Java — `ConcurrentHashMap`, `AtomicInteger`, `CompletableFuture`, virtual thread — đều build trên đúng JMM. Nếu bạn viết concurrent code Java và không hiểu happens-before, bạn đang đi trên lưới mìn với bản đồ sai.

## 2. Vấn đề cốt lõi: CPU và compiler đều nói dối

Code bạn viết không phải code chạy. Có nhiều lớp "nói dối" ở giữa:

**Compiler reorder**: `a = 1; b = 2;` có thể được JIT rearrange thành `b = 2; a = 1;` nếu compiler prove hai statement độc lập. Trong single-thread, vô hại. Multi-thread: nếu thread khác quan sát `b == 2`, không đảm bảo thấy `a == 1`.

**CPU reorder**: CPU hiện đại out-of-order execute. Một store instruction có thể "delay" — ghi vào store buffer thay vì cache ngay. Load có thể "ahead" — prefetch dữ liệu từ cache trước instruction khác. Kết quả: thứ tự **global memory** (cái mà core khác thấy) không giống thứ tự **program order**.

**Cache coherence không tức thời**: core 0 write vào variable X → vào L1 cache của core 0. Core 1 đọc X → có thể lấy từ L1 của core 1 (giá trị cũ) trước khi cache coherence protocol (MESI) invalidate. Delay này là nanosecond, nhưng đủ để race condition xảy ra.

JMM không che giấu những thứ này; nó **định nghĩa khi nào chúng bị bắt buộc phải đúng**. Không có synchronize primitive, không có guarantee. Có synchronize, guarantee được áp dụng — nhưng bằng cost thực (memory barrier instruction, cache flush).

## 3. Cơ chế hoạt động

### 3.1. Happens-Before — khái niệm trung tâm

JMM không nói "variable được viết khi nào sẽ được đọc khi nào". Nó nói: **nếu action A happens-before action B, thì mọi thứ A viết, B đều thấy.** Nếu không có happens-before giữa A và B, không có đảm bảo — B có thể thấy hoặc không thấy write của A, tùy JIT, CPU, mood.

Các rule tạo happens-before:

**Program order**: trong cùng một thread, statement trước happens-before statement sau. Trong single-thread, mọi thứ logical.

**Monitor lock**: `unlock(m)` của thread A happens-before `lock(m)` của thread B với cùng monitor m. Nghĩa là: khi bạn enter synchronized block, bạn thấy mọi write mà thread trước đã làm trước khi exit cùng block.

**Volatile**: write vào volatile field happens-before subsequent read của field đó. Volatile là "lightweight synchronize" cho single-variable visibility.

**Thread start**: `Thread.start()` trong parent happens-before mọi action trong child thread. Setup biến trước start, child sẽ thấy.

**Thread join**: mọi action trong thread T happens-before `T.join()` return. Read kết quả của worker thread sau join là an toàn.

**Final field**: write vào final field trong constructor happens-before sau khi constructor return, cho mọi thread thấy object qua reference. Đây là guarantee cho immutable object thread-safe.

**Transitivity**: A HB B, B HB C → A HB C.

Happens-before là **partial order** (không phải total). Không phải mọi cặp action đều có quan hệ HB; những cặp không có thể thấy nhau "không đồng bộ".

### 3.2. Volatile: ít hơn bạn nghĩ, nhiều hơn bạn tưởng

```java
volatile boolean running = true;

// Thread 1
while (running) { doWork(); }

// Thread 2
running = false;
```

Không volatile: Thread 1 có thể loop mãi. JIT có thể hoisting `running` vào register (vì trong scope của function, nó không thay đổi → optimization hợp lệ trong single-thread model). Thread 2 set field, nhưng register không update → loop infinite.

Volatile: JIT không hoisting, mỗi iteration read từ memory. Plus: write và read có **memory barrier** ngăn reorder — CPU guarantee.

Nhưng volatile **không atomic** cho compound operation:

```java
volatile int counter = 0;
counter++;  // THREE operations: read, add, write
```

Thread A và B cùng `counter++`: cả hai đọc 5, cả hai tăng thành 6, cả hai ghi 6. Mất một tăng. Volatile không help.

Giải pháp: `AtomicInteger.incrementAndGet()` — dùng CAS (Compare-And-Swap) hardware instruction, atomic.

Rule: dùng volatile khi **một thread write, nhiều thread read** với **single variable read/write**. Cho anything khác, dùng `synchronized` hoặc `Atomic*`.

### 3.3. Synchronized: implementation details

```java
synchronized(obj) {
    // critical section
}
```

Bytecode compile thành `MONITORENTER obj` ... `MONITOREXIT obj`. Mỗi object có thể làm monitor. Object header (16 byte trên 64-bit) có 2 bit "lock state":

- **00 (biased)**: object bias về một thread (thread ID trong header). Lock/unlock là no-op. Deprecated Java 15.
- **01 (unlocked/lightweight)**: header chứa hash code (nếu đã compute) hoặc unlocked.
- **10 (monitor inflated)**: header point đến ObjectMonitor struct ở native. ObjectMonitor chứa wait queue, owner thread, recursion count.

Lock progression:
1. Lần đầu lock: biased locking (deprecated) hoặc lightweight lock với CAS. Nếu single-thread hoặc no contention, CAS succeeds immediately.
2. Nếu CAS fail (contention), inflate to monitor. Spin một số vòng chờ (adaptive spin — tune theo history).
3. Nếu vẫn contention, park thread (call OS futex), thread sleep cho đến khi owner exit.

Cost:
- No contention: ~20-50ns per lock/unlock (CAS + memory barrier).
- Mild contention: spin vài trăm ns.
- Heavy contention: park/unpark, context switch, microseconds.

Đây là lý do lock contention là silent killer. Bạn không thấy spike CPU; bạn thấy requests queue lên, p99 latency tăng, throughput plateaued.

### 3.4. AtomicInteger và CAS

```java
AtomicInteger c = new AtomicInteger(0);
c.incrementAndGet();
```

Compile thành:
```
LOCK XADD dword ptr [c.value], 1
```

`LOCK` prefix trên x86 ép atomicity + memory barrier. Một instruction. ~10-30ns.

Compare-And-Swap (CAS):
```
CMPXCHG [addr], newVal
```

Atomic so sánh `[addr]` với `expected` (in EAX), nếu equal, ghi `newVal`. Trả success/fail. Đây là primitive cho mọi lock-free data structure.

Loop CAS pattern:
```java
int current, next;
do {
    current = atomic.get();
    next = compute(current);
} while (!atomic.compareAndSet(current, next));
```

Nếu nhiều thread cùng compete, một thắng (CAS succeeds), khác retry. Scale tốt hơn lock khi contention thấp-trung bình; tệ khi rất cao (livelock-ish, retry nhiều).

### 3.5. Double-checked locking (DCL) — pattern nổi tiếng bị broken và fixed

Bản nguyên sơ (BROKEN trong Java pre-5 memory model):

```java
class Singleton {
    private static Singleton instance;
    public static Singleton get() {
        if (instance == null) {            // Check 1 (unlocked)
            synchronized (Singleton.class) {
                if (instance == null) {    // Check 2 (locked)
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

Ý tưởng: tránh synchronize mỗi call (expensive), chỉ lock khi tạo lần đầu.

Lỗi: `new Singleton()` là 3 operation ở bytecode level:
1. Allocate memory.
2. Init object (run constructor).
3. Assign reference to field `instance`.

JIT và CPU có thể reorder 2 và 3. Thread A: allocate, assign reference (chưa init), thread chưa chạy constructor done. Thread B: Check 1 thấy `instance != null`, return. Dùng object chưa init → NPE hoặc worse.

Fix (Java 5+): `volatile`

```java
private static volatile Singleton instance;
```

Volatile write có happens-before với subsequent volatile read. JMM đảm bảo: nếu reader thấy `instance != null`, reader sẽ thấy mọi write trong constructor. Memory barrier chặn reorder.

Bài học: pattern nhìn "hợp lý" có thể sai ở memory model level. Đây là lý do tại sao:
```java
class Singleton {
    private static final Singleton INSTANCE = new Singleton();
    public static Singleton get() { return INSTANCE; }
}
```
là preferred. Static final init được JVM guarantee thread-safe (class init lock). Đơn giản, không memory model trick.

Hoặc Bill Pugh's "initialization-on-demand holder":
```java
class Singleton {
    private static class Holder {
        static final Singleton INSTANCE = new Singleton();
    }
    public static Singleton get() { return Holder.INSTANCE; }
}
```
Lazy (Holder không load đến khi dùng), thread-safe (class init), không synchronize cost. **Đây là singleton pattern đúng trong Java modern.**

### 3.6. ConcurrentHashMap — JMM áp dụng thực tế

`HashMap` không thread-safe. `Collections.synchronizedMap` thread-safe nhưng chỉ có một lock cho toàn map → terrible contention.

`ConcurrentHashMap`: sharded. Pre-Java 8: 16 "segment", mỗi segment có lock riêng. Java 8+: còn finer — mỗi bucket một CAS, với lock fallback cho collision chain.

Kết quả: `get()` gần như lock-free (volatile read bucket head), `put()` thường CAS, chỉ lock khi cần modify tree (bucket với >8 entry convert từ linked list sang red-black tree). Scale đến dozen thread với minimal contention.

Implementation này là masterpiece concurrent programming. Đọc source `ConcurrentHashMap.java` OpenJDK là education lớn về lock-free design.

## 4. Trade-off và quyết định thiết kế

### 4.1. Cost của memory barrier

Memory barrier ngăn reorder nhưng tốn. Trên x86 (strongly ordered), barrier rẻ — vài cycle. Trên ARM (weakly ordered), đắt hơn — cache flush, stall.

Java không khác biệt architecture ở source level, nhưng JIT emit barrier phù hợp. Volatile write trên ARM emit `DMB ISH` (memory barrier); trên x86 có thể chỉ `MFENCE` hoặc lock prefix.

Implication: code concurrent benchmark trên x86 cho ra số tốt hơn ARM. Migration từ x86 sang Graviton (ARM) có thể thay đổi performance profile concurrent code — đôi khi tốt hơn (ARM cache coherence tốt hơn ở core count cao), đôi khi tệ hơn (barrier expensive).

### 4.2. Lock-free — không phải luôn tốt hơn

Lock-free data structure dùng CAS thay lock. Ưu: không block thread, không priority inversion, không deadlock. Nhược:
- Code phức tạp, dễ bug (ABA problem: CAS thấy value giống nhưng thực ra đã thay đổi và trở lại).
- Retry overhead khi contention cao.
- Memory reclamation khó (không lock khi ai đang đọc? Dùng hazard pointer, epoch-based — tất cả phức tạp).

Lock-free tốt cho: counter, simple queue với ít thread. Tệ cho: complex data structure với nhiều update path (tree rebalance lock-free là PhD topic).

Doug Lea (tác giả `java.util.concurrent`) đã nói: "Lock-free is not the silver bullet; it's a specialized tool."

### 4.3. Virtual thread và synchronized — tension

Virtual thread (Loom) unmount khi block. Nhưng `synchronized` monitor hiện tại **không support unmount** — virtual thread giữ synchronized sẽ "pin" to carrier thread. Nếu nhiều virtual thread pin, hết carrier, throughput giảm.

Workaround: dùng `ReentrantLock` thay `synchronized`. ReentrantLock là Java-code level, không native monitor, Loom biết cách park.

Java 23+ đang work to make synchronized Loom-friendly (remove monitor pinning). Trong khi chờ, legacy code với synchronized trong hot path có thể cần refactor để tận dụng virtual thread.

## 5. Entry point: race condition thực tế

Code:
```java
class Counter {
    private int count = 0;
    public int increment() { return ++count; }
}

Counter c = new Counter();
// 2 thread
new Thread(() -> { for (int i=0; i<1M; i++) c.increment(); }).start();
new Thread(() -> { for (int i=0; i<1M; i++) c.increment(); }).start();
```

Expected: count = 2,000,000. Actual: số nhỏ hơn, thường 1,200,000 - 1,700,000. Mất ~15-40% increment.

Tại sao: `++count` là 3 bytecode — `iload`, `iconst_1`, `iadd`, `istore`. Interleave:
- T1: load count=5.
- T2: load count=5.
- T1: add → 6, store 6.
- T2: add → 6, store 6.
- Thực hiện 2 ++, kết quả chỉ +1.

Fix:
- `synchronized(this)` quanh increment → hoàn toàn đúng, nhưng contention.
- `AtomicInteger.incrementAndGet()` → CAS, nhanh hơn lock khi thread count thấp.
- `LongAdder` (Java 8) → striped counter, scale tốt với thread count cao (mỗi thread tăng slot riêng, tổng khi read). Tốt cho metric counter.

Benchmark tương đối (increment 10M lần, 4 thread):
- synchronized: ~500ms.
- AtomicInteger: ~100ms.
- LongAdder: ~30ms.

Chọn đúng primitive cho pattern — là optimization có giá trị bậc nhất khi concurrent.

## 6. Kết nối với các phần khác

Khi đọc **Java Concurrency** (chương 9), bạn sẽ dùng mọi thứ ở đây — `ExecutorService` submit task, `CompletableFuture` chain — tất cả dựa trên JMM primitive bên dưới.

Khi đọc **Go Memory Model** (chương 16), so sánh: Go cũng có memory model tương tự (happens-before, channel send/receive establishes HB). Nhưng Go khuyến khích "share memory by communicating" — dùng channel, tránh shared state. Java lịch sử ngược lại (shared state + lock), chỉ gần đây mới chuyển sang structured concurrency.

Khi đọc **PostgreSQL MVCC** (chương 27), bạn sẽ thấy database cũng có "memory model" riêng — isolation level định nghĩa transaction nào thấy transaction nào. Concept khác scale nhưng ý tưởng giống: formal definition of visibility.

Khi đọc **Kafka Consumer** (chương 23), bạn sẽ dùng lock-free queue, atomic long cho offset tracking — cùng JMM primitive, cùng trade-off.

---

Java Memory Model là phần khó nhất của Java. Phần lớn developer code 10 năm mà không hiểu volatile, không đọc JSR-133 ("tôi dùng `synchronized` là xong"), và thường thì không sao — framework làm hầu hết heavy lifting. Nhưng khi bạn xây framework, viết library concurrent, hoặc debug race condition intermittent in production — bạn cần JMM. Không có shortcut.

Tin tốt: bạn không cần nhớ hết. Bạn cần nhớ một nguyên tắc: **không có happens-before, không có visibility guarantee.** Mỗi lần thấy shared mutable state, hỏi: "thread B có happens-before edge từ write của thread A đến read của mình không?" Nếu không, có bug — chưa xảy ra vì CPU/JIT chưa tạo điều kiện, nhưng sẽ xảy ra vào ngày bạn scale lên đủ thread hoặc move sang CPU weakly ordered.

Concurrent code Java đúng thì đẹp — nhỏ, fast, scalable. Concurrent code Java sai thì chậm không hiểu, crash không lặp được, bug không fix được. JMM là ranh giới.
