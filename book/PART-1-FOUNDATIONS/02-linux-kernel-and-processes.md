# 02 — Linux Kernel và Processes

## 1. Bối cảnh lịch sử: một sinh viên Phần Lan và một cuộc cãi nhau

Tháng 8 năm 1991, một sinh viên 21 tuổi tên Linus Torvalds đăng một message nổi tiếng lên comp.os.minix:

> I'm doing a (free) operating system (just a hobby, won't be big and professional like gnu) for 386(486) AT clones... I'd like to know what features most people would want.

Anh ta không định thay đổi thế giới. Anh ta chỉ muốn một OS chạy trên chiếc PC 80386 mới mua, vì Minix — OS giáo dục của Andrew Tanenbaum mà anh đang học — không tận dụng được đầy đủ phần cứng x86. Ba tháng sau, Linux 0.01 xuất hiện: ~10,000 dòng C, chạy được một shell và một compiler. Không ai ngờ rằng ba mươi năm sau, cùng codebase ấy, đã phình thành ~30 triệu dòng, sẽ chạy 97% máy chủ internet, 85% smartphone (qua Android), toàn bộ top 500 siêu máy tính, và gần như mọi thứ bạn gọi là "cloud".

Nhưng để hiểu tại sao Linux thắng, phải hiểu cuộc cãi nhau nổi tiếng năm 1992 giữa Torvalds và Tanenbaum. Tanenbaum — người viết sách giáo khoa OS mà Torvalds học — đăng một bài chỉ trích Linux với tiêu đề "LINUX is obsolete". Lý do: Linux là **monolithic kernel** — tất cả driver, filesystem, network stack chạy trong cùng một không gian địa chỉ, cùng privilege level. Tanenbaum cho rằng đây là thiết kế lỗi thời; **microkernel** — nơi mọi service chạy như user-space process, kernel chỉ làm IPC — mới là tương lai. Minix là microkernel. Mach (nền tảng của macOS sau này) là microkernel. Tanenbaum, với tư cách học giả, đứng về phía lý thuyết "đúng".

Torvalds trả lời bằng một dòng được trích dẫn hàng nghìn lần: "True, linux is monolithic, and I agree that microkernels are nicer... From a theoretical (and aesthetic) standpoint linux loses. If the GNU kernel had been ready last spring, I'd not have bothered to even start my project." Nhưng thực tế, anh nói, microkernel chậm hơn nhiều vì mỗi syscall qua IPC là một context switch, và trên phần cứng 1992, điều đó không chịu nổi.

Ba mươi năm sau, verdict của thị trường đã rõ: Linux monolithic thắng. Không phải vì Tanenbaum sai về mặt lý thuyết — microkernel thực sự "đẹp" hơn về isolation và reliability. Mà vì **lý thuyết đẹp không luôn thắng khi thực tế tính bằng microsecond**. Bài học này lặp lại trong cả lịch sử phần mềm: betamax vs VHS, Smalltalk vs Java, CORBA vs REST. Kỹ thuật tốt không đồng nghĩa với chiến thắng; **kỹ thuật tốt + timing đúng + pragmatism** mới thắng.

## 2. Vấn đề cốt lõi: OS tồn tại để làm gì

Một câu hỏi nghe ngớ ngẩn, nhưng rất ít kỹ sư trả lời được một cách mạch lạc: tại sao cần hệ điều hành? Tại sao không chạy code thẳng trên phần cứng?

Câu trả lời ngắn: vì **nhiều chương trình muốn dùng cùng phần cứng**, và **không chương trình nào nên được tin tưởng**. Nếu không có OS, mỗi chương trình phải tự viết driver cho đĩa cứng, tự quản lý RAM, tự điều phối CPU. Một bug ở chương trình A có thể overwrite vùng RAM của chương trình B. Một chương trình malicious có thể đọc toàn bộ đĩa. Đây chính xác là mô hình của MS-DOS thập kỷ 80, và nó không scale được.

Hệ điều hành giải quyết ba vấn đề cốt lõi, và mọi thứ khác chỉ là hệ quả:

**Vấn đề #1 — Abstraction của phần cứng**: mỗi ổ đĩa, mỗi card mạng, mỗi GPU có protocol riêng. Không ai muốn viết lại driver cho mỗi model. OS cung cấp một lớp trừu tượng (file, socket, device) để application gọi cùng API bất kể phần cứng gì bên dưới.

**Vấn đề #2 — Multiplexing tài nguyên**: một CPU nhưng nhiều chương trình muốn chạy. OS điều phối bằng scheduler — cho mỗi process một slice thời gian, rồi context switch sang process khác, tạo ảo giác rằng mọi process chạy đồng thời.

**Vấn đề #3 — Isolation và bảo mật**: chương trình A không được đọc RAM của chương trình B, không được format đĩa cứng của user, không được spawn 10,000 process làm treo máy. OS bắt buộc các quy tắc này qua phần cứng (MMU cho memory isolation) và qua privilege levels (user mode vs kernel mode).

Khi bạn hiểu ba vấn đề này, bạn sẽ thấy mọi khái niệm OS — từ virtual memory đến file descriptor đến signal — đều là công cụ để giải quyết một hoặc nhiều trong số đó.

## 3. Cơ chế hoạt động bên trong

### 3.1. Process và Thread: cùng một thứ, khác flag

Trong nhiều cuốn sách OS, process và thread được mô tả như hai thực thể khác nhau. Trong Linux, đây là một lời nói dối có chủ đích cho người mới. **Linux kernel không phân biệt process và thread**. Cả hai đều là một `task_struct` — một struct C khổng lồ trong `include/linux/sched.h` với vài trăm trường. Sự khác biệt nằm ở **cái gì được shared** giữa các task_struct.

Khi bạn gọi `fork()`, kernel tạo một task_struct mới với memory space riêng (page table mới), file descriptor table riêng, signal handler riêng. Khi bạn gọi `pthread_create()` trong C (hoặc `new Thread()` trong Java), thư viện libc không gọi API nào đặc biệt — nó gọi chính xác cùng syscall `clone()`, nhưng với các flag:

```
CLONE_VM      — share virtual memory (cùng page table)
CLONE_FS      — share filesystem info (cwd, root)
CLONE_FILES   — share file descriptor table
CLONE_SIGHAND — share signal handlers
CLONE_THREAD  — cùng thread group
```

Với tất cả flag này, cái bạn tạo ra **trông giống thread** từ perspective userspace: cùng memory, cùng file descriptors, cùng process ID. Nhưng từ perspective kernel, nó vẫn là một task_struct — schedule giống hệt, account CPU giống hệt.

Tại sao điều này quan trọng? Vì nó giải thích nhiều quirk. Tại sao trên Linux, `ps -eLf` hiển thị cả thread lẫn process cùng format? Vì đối với kernel chúng giống nhau. Tại sao JVM có thể tạo 10,000 thread nhưng performance không giảm tuyến tính? Vì mỗi thread đó là một task_struct — kernel phải maintain và schedule từng cái. Tại sao Go goroutine rẻ hơn Java thread? Vì goroutine **không** tạo task_struct — runtime của Go tự schedule lên trên M task_struct có sẵn (M:N scheduling).

### 3.2. Process lifecycle: từ fork đến exit

Khi bạn gõ `./my-program` vào shell, một chuỗi sự kiện chính xác diễn ra. Hiểu chuỗi này là khác biệt giữa một người debug được "tại sao program khởi động chậm" và một người chỉ biết "nó chậm".

Shell (ví dụ bash) gọi `fork()`. Kernel duplicate task_struct của bash thành task_struct mới — **nhưng không copy ngay memory**. Thay vào đó, mọi page được đánh dấu **copy-on-write (CoW)**: shared và read-only. Đây là một trong những tối ưu quan trọng nhất của Unix: nếu child process gọi `exec()` ngay sau fork (trường hợp phổ biến nhất), không một byte memory nào thực sự bị copy. fork() vì thế gần như miễn phí — bạn có thể đo thấy nó mất ~50μs trên máy hiện đại.

Child process gọi `execve("./my-program", argv, envp)`. Đây là điểm kernel vứt bỏ hoàn toàn memory space cũ (của bash) và load binary mới. Quá trình execve rất phức tạp ở chi tiết, nhưng ở mức cao:

1. Kernel đọc ELF header để biết đây là ELF binary, kiến trúc gì (x86-64, ARM, v.v.), entry point ở đâu.
2. Kernel map các section của binary vào memory: `.text` (code) read-only và executable, `.rodata` (hằng số) read-only, `.data` và `.bss` read-write. Map này là **lazy** — không đọc file ngay, chỉ thiết lập page table để khi CPU truy cập, page fault sẽ load page từ đĩa.
3. Nếu binary là dynamically linked (hầu hết đều vậy), kernel load `ld-linux.so` — dynamic linker — và chuyển control cho nó. Dynamic linker sẽ đọc list shared libraries cần, map chúng vào memory, resolve symbols.
4. Dynamic linker jump vào `_start` — entry point thực sự của binary. `_start` là assembly nhỏ do crt (C runtime) cung cấp, setup stack và gọi `__libc_start_main`.
5. `__libc_start_main` init C runtime (thiết lập stdin/stdout/stderr, parse env, v.v.), rồi gọi `main(argc, argv)` của bạn.

Từ `execve()` đến `main()` có thể mất vài ms, thậm chí vài chục ms nếu binary lớn và có nhiều shared library. Đây là lý do **cold start latency** của một container Java có thể là 5-10 giây trong khi Go ~100ms: không phải do Java "chậm", mà do JVM phải load hàng nghìn class, init nhiều subsystem, JIT warm-up trước khi application thực sự chạy.

Khi program kết thúc, nó gọi `exit(status)`. Kernel đánh dấu process là **zombie** — task_struct vẫn tồn tại nhưng không chạy nữa; nó giữ exit status chờ parent đọc. Parent gọi `wait()` hoặc `waitpid()` để đọc status; lúc đó kernel mới giải phóng task_struct. Nếu parent quên `wait()`, zombie tồn tại mãi — và nếu parent chết trước khi wait, zombie được "reparent" cho init (PID 1), process này có nghĩa vụ reap zombie. Đây là lý do tại sao trong container Docker, bạn cần một init process đúng nghĩa (như tini hoặc dumb-init) — nếu không, zombie process sẽ tích tụ khi signal không được propagate đúng.

### 3.3. Context switch: cái giá của multitasking

Khi scheduler quyết định switch từ task A sang task B, phần cứng phải làm nhiều việc. Save tất cả register của A vào kernel stack của A. Switch page table (nếu B ở process khác) — điều này flush TLB (Translation Lookaside Buffer), cache của MMU ánh xạ virtual→physical address. Load register của B từ kernel stack của B. Resume execution.

Chi phí: trên CPU x86-64 hiện đại, ~1-10 microsecond per context switch. Nghe không nhiều, nhưng:

- Nếu có 10,000 thread và mỗi thread chỉ làm việc 1ms rồi block, bạn đang dành 10% CPU cho context switching.
- Nếu switch giữa process khác nhau (thay vì thread cùng process), TLB flush khiến lần truy cập memory đầu tiên sau switch đắt hơn — "cold cache penalty". Điều này không hiển thị trong số 1-10μs trực tiếp, nhưng làm tổng throughput giảm.

Đây là lý do tại sao các server high-performance cố giảm context switch: dùng thread pool cố định (không tạo/hủy thread), dùng async I/O (không block thread), pin thread vào CPU cụ thể (tránh switch giữa core gây cache invalidation). Netty, Nginx, Redis đều áp dụng những nguyên tắc này.

### 3.4. File descriptor: mọi thứ là file, và đây là lý do

Một trong những quyết định thiết kế đẹp nhất của Unix là **"everything is a file"**. Network socket, pipe, disk file, `/dev/null`, timerfd, eventfd, signalfd, thậm chí cả một số khía cạnh của process — tất cả đều có thể được represent bằng file descriptor (fd), một integer small (0, 1, 2, 3, ...). Cùng `read()`, `write()`, `close()` hoạt động trên tất cả.

Tại sao đây là quyết định đẹp? Vì nó tạo ra **một API duy nhất** cho mọi I/O. Bạn viết một function `copy(src_fd, dst_fd)` — nó hoạt động cho "copy file sang file", "copy stdin sang file", "copy socket sang file", "copy file sang stdout". Cùng code. Không trường hợp đặc biệt. Điều này mạnh hơn hầu hết các OS khác — Windows có file handle, socket handle, pipe handle, mỗi loại với API riêng; làm cho chuyển đổi giữa chúng khó hơn nhiều.

Cơ chế bên dưới: mỗi process có một **file descriptor table** (array indexed by fd), mỗi entry point đến **file description** trong kernel (struct `file`), và file description point đến inode/socket/pipe/etc. File description chứa offset hiện tại, flag (O_NONBLOCK, O_APPEND, v.v.), và callback table — chính xác loại I/O hoạt động gì khi bạn gọi `read()` trên fd này.

Khi bạn `fork()`, file descriptor table của child là **copy** của parent — nhưng point đến cùng file description. Đây là lý do shell redirection hoạt động: bash fork, child làm `dup2()` để redirect fd 1 (stdout) đến fd của file output, rồi exec program. Program không biết gì về redirection; nó chỉ `write(1, ...)` và data đi vào file thay vì terminal.

### 3.5. Signals: cơ chế giao tiếp thô sơ và tinh tế

Signal là cách nguyên thủy nhất (và cũ nhất) để gửi tín hiệu không đồng bộ cho process. Khi bạn nhấn Ctrl+C, kernel gửi SIGINT cho foreground process. Khi bạn `kill -9 pid`, kernel gửi SIGKILL. Khi một process truy cập memory không hợp lệ, kernel gửi SIGSEGV.

Có hai signal mà bạn cần hiểu sự khác biệt: **SIGKILL (9) và SIGTERM (15)**. SIGTERM là "graceful" — process có thể cài signal handler để cleanup (flush buffer, close connection, save state) trước khi exit. SIGKILL là "ngay lập tức" — **process không thể catch, không thể ignore, không thể handle**. Kernel giết process không thương tiếc. Đây là thiết kế có chủ đích: phải tồn tại một cách để system admin đảm bảo giết được process, bất kể process muốn gì. Nếu SIGKILL có thể catch, một malicious process có thể từ chối chết.

Điều này có hệ quả thực tế quan trọng trong Kubernetes. Khi K8s quyết định terminate pod, nó gửi SIGTERM trước, chờ `terminationGracePeriodSeconds` (mặc định 30s), sau đó gửi SIGKILL. Nếu application của bạn không handle SIGTERM để graceful shutdown, data đang xử lý có thể mất. Nếu shutdown mất hơn 30s, SIGKILL đến, data mất dứt khoát. Đây là lý do graceful shutdown không phải là "nice to have" — nó là requirement ở production.

SIGSEGV đáng chú ý vì một lý do khác: nó minh họa tại sao C/C++ cần signal trong khi Java không. Trong C, không có exception. Khi code truy cập pointer null, không có cơ chế nào ở ngôn ngữ để báo "bug". Kernel detect invalid memory access (via MMU page fault không resolve được), và cách duy nhất để báo với process là signal. Process có thể install handler cho SIGSEGV để log stack trace trước khi chết. Trong Java, JVM tự cài SIGSEGV handler — khi nó nhận được, nó convert thành `NullPointerException` và throw. Đây là lý do NPE trong Java có cost: mỗi NPE thực chất là một SIGSEGV được kernel deliver đến JVM.

## 4. Các quyết định thiết kế và trade-off

### 4.1. Monolithic vs Microkernel, revisited

Tranh cãi Torvalds-Tanenbaum không phải về "cái nào đúng", mà về **bạn đang tối ưu cho gì**. Microkernel tối ưu cho **isolation và reliability**: nếu network driver crash trong Mach, chỉ network service restart, kernel vẫn sống. Trong Linux, network driver crash thường kéo cả kernel panic. Đánh đổi: microkernel chậm hơn vì mỗi driver call là IPC, còn Linux kernel call là function call trực tiếp trong cùng không gian địa chỉ.

Cuộc sống có nuance. Linux đã mượn ý tưởng microkernel ở nhiều nơi: FUSE (filesystem in userspace) cho phép implement filesystem trong user process; uio cho phép driver một phần ở userspace; eBPF cho phép "inject" code vào kernel mà không phải kernel module. Các cải tiến này cho thấy: chọn monolithic không có nghĩa từ bỏ mọi lợi ích của microkernel. Thực tế, mọi hệ thống trưởng thành hội tụ về một middle ground.

### 4.2. Preemptive vs Cooperative scheduling

Linux scheduler là **preemptive**: kernel có thể cướp CPU từ một task bất cứ lúc nào (khi timer interrupt, khi task priority cao hơn ready, v.v.). Điều này đảm bảo fairness — một task bị stuck in infinite loop không thể block toàn bộ máy.

Trái ngược, **cooperative scheduling** (như một số runtime Lua, như Windows 3.1 cũ) chỉ switch khi task tự yield. Code đơn giản hơn (không lo race condition giữa các switch), nhưng một task misbehaving có thể hang toàn bộ hệ thống.

Goroutine của Go là **cooperatively scheduled trong Go runtime, nhưng preemptively scheduled bởi OS**. Đây là thiết kế lai: Go runtime chạy goroutine cho đến khi goroutine call vào function có "preemption point" (syscall, function call sau một số lượng instruction nhất định, hoặc select), lúc đó runtime có thể yield. Từ góc độ kernel, Go process là vài OS thread, được OS schedule preemptively. Lợi ích: goroutine có thể rẻ (cooperative trong userspace, không qua kernel), nhưng vẫn fair (kernel preempt OS thread khi cần).

### 4.3. Tại sao kernel được viết bằng C, không phải C++?

Một câu hỏi cổ điển, và câu trả lời của Torvalds nổi tiếng thô lỗ: C++ là một "horrible language" cho kernel vì exception, RTTI, template làm code không predictable ở cấp độ binary. Kernel cần biết chính xác code biên dịch thành cái gì — mỗi cache miss quan trọng, mỗi instruction đếm được. C++ abstraction đẹp nhưng phức tạp; không ai muốn debug kernel OOPS với một stack trace 20 layer template expansion.

Điều thú vị: vào năm 2022, Linux thêm hỗ trợ **Rust** cho một số phần (chủ yếu driver). Lần đầu tiên sau 30 năm, một ngôn ngữ khác được chấp nhận vào kernel. Lý do: Rust có memory safety ở compile time (không cần GC) — đúng thứ kernel cần cho driver code, nơi phần lớn bug là memory safety bug. Trade-off vẫn còn (Rust learning curve, maintenance burden), nhưng quyết định này phản ánh một điều: **ngay cả một codebase 30 năm cũng không cố định**; khi ngôn ngữ tốt hơn xuất hiện và giải quyết vấn đề cụ thể của domain, pragmatism thắng thuần túy.

## 5. Entry point và luồng chạy thực tế: từ bật máy đến shell

Khi bạn bật máy chạy Linux, một chuỗi sự kiện rất dài diễn ra trước khi bạn thấy shell prompt. Hiểu chuỗi này giúp bạn debug boot issue, tune boot time, và hiểu sâu hơn về "machine" mà bạn đang lập trình lên.

CPU khởi động ở **real mode** (16-bit, x86 legacy), jump vào BIOS/UEFI ROM. UEFI (hiện đại) hoặc BIOS (legacy) init phần cứng cơ bản — RAM, PCI, USB controller — rồi chọn boot device. Nó load **bootloader** từ boot sector: GRUB là phổ biến nhất trên Linux. GRUB lại phức tạp — nó có thể đọc filesystem (ext4, btrfs, NTFS) và hiển thị menu cho user chọn kernel. Khi user chọn, GRUB load **kernel image** (`vmlinuz`) và **initramfs** (`initrd.img`) vào RAM, rồi jump vào entry point của kernel.

Kernel bắt đầu trong real mode (hoặc 32-bit trong EFI), nhanh chóng switch sang **long mode** (64-bit), setup page table, enable MMU, init các subsystem cốt lõi: memory allocator, scheduler, timer, interrupt handler. Sau đó, kernel mount **initramfs** — một root filesystem tạm in-memory chứa các driver cần để mount root filesystem thật. Đây là lý do initramfs tồn tại: nếu root filesystem của bạn nằm trên RAID/LVM/encrypted volume, kernel cần driver cho RAID/LVM/crypto trước khi mount được nó — và driver đó phải đến từ đâu đó; initramfs là "đâu đó".

Một khi root filesystem được mount, kernel exec **init process** — PID 1. Trên hầu hết hệ thống Linux hiện đại, đó là **systemd**. systemd đọc `/etc/systemd/system/` và `/usr/lib/systemd/system/` để biết service nào cần start, theo thứ tự nào, với dependency nào. Nó parallelize start càng nhiều càng tốt — đây là lý do Linux hiện đại boot trong 2-10 giây trong khi các hệ thống 15 năm trước (SysV init, sequential) tốn 1-2 phút.

systemd start các service: network manager (setup network), ssh daemon, cron, getty (login prompt), và — nếu là desktop — display manager. Getty mở `/dev/tty1`, fork/exec `login`, login prompt bạn user/password, xác thực qua PAM, rồi exec `/bin/bash` (shell của bạn). Bạn thấy prompt. Quá trình từ lúc bật máy đến lúc này: hàng nghìn syscall, hàng trăm process created, hàng chục service initialized — mọi thứ phải đúng, nếu một mắt xích sai, bạn sẽ thấy `kernel panic` hoặc `emergency shell`.

## 6. Kết nối với các phần khác

Chương này không phải để bạn trở thành kernel hacker. Là để khi bạn đọc các chương sau, bạn biết "layer bên dưới" đang làm gì.

Khi đọc chương **Memory Model**, bạn sẽ hiểu rằng stack/heap là khái niệm của process memory space — thứ kernel cấp qua MMU và page table. Không có kernel, không có khái niệm memory isolation; mọi program share cùng RAM.

Khi đọc chương **I/O và syscalls**, bạn sẽ hiểu tại sao epoll và io_uring tồn tại — chúng là evolution của cách kernel expose I/O readiness cho userspace. File descriptor là interface, epoll là cơ chế batch notification, io_uring là batch submission cùng lúc.

Khi đọc **Java Concurrency** và **Go Runtime**, bạn sẽ thấy virtual thread của Java 21 và goroutine của Go đều là phản ứng với cùng một vấn đề: OS thread (task_struct) đắt, không thể tạo 100,000 mà không gây pressure lên kernel. Giải pháp: M:N scheduling — nhiều task ngôn ngữ multiplexed lên ít OS thread. Nhưng để làm điều này, runtime phải "tham gia" vào I/O — khi một Go goroutine gọi `net.Read()`, runtime convert thành epoll_wait nonblocking thay vì block OS thread. Kernel không biết về goroutine; goroutine là abstraction hoàn toàn trong userspace.

Khi đọc **Docker và Containers**, bạn sẽ thấy container không phải là máy ảo. Nó chỉ là process với namespace riêng (pid, net, mnt, uts, ipc) và cgroup riêng — vẫn là task_struct, vẫn share kernel với host. Đây là lý do container start trong mili giây trong khi VM start trong giây: container chỉ là `clone()` với một số flag thêm. Docker không "chạy" container theo nghĩa nào đó huyền bí; Docker chỉ setup namespace và cgroup, rồi exec process.

Khi đọc **Kubernetes**, bạn sẽ thấy pod lifecycle (Pending → Running → Terminated) gần như map 1:1 với process lifecycle. Pod nhận SIGTERM qua mechanism container runtime (containerd hoặc CRI-O) chuyển tiếp từ kubelet — cuối cùng là một `kill -TERM` lên PID 1 của container.

---

Kernel là layer mà bạn không thấy nhưng luôn ở đó. Mỗi syscall là một cuộc gặp với nó. Mỗi lần bạn `open()` một file, `accept()` một connection, `mmap()` một vùng memory, bạn đang đi qua cầu giữa userspace và kernelspace — và cầu ấy không phải miễn phí. Một kỹ sư giỏi không phải người tránh kernel; là người biết chính xác khi nào mình đang đi qua cầu, và cầu đó tốn gì.

Ba mươi năm trước, Torvalds viết những dòng đầu tiên như hobby. Ngày nay, nếu bạn triển khai code lên bất kỳ cloud provider nào, code của bạn đang chạy trên Linux. Kernel ấy là nền móng im lặng mà toàn bộ thế giới phần mềm hiện đại đứng lên.
