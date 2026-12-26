---
title: "Bitset trong lập trình thi đấu"
date: 2026-12-26 20:27:00 +0700
categories: [Competitive Programing, Bitset]
tags: [cp, bitset, stl]
math: true
image:
  path: /assets/img/posts/bitset/bitset.png
  alt: Bitset
  fit: contain
---

Trong lúc làm bài chắc mọi người cũng gặp mấy bài mà trạng thái chỉ có đúng với sai, kiểu `dp[s]` xem tổng `s` có tạo được không hay `visited[x]` xem giá trị `x` đã xuất hiện chưa. Dùng mảng `bool` thì dễ nhưng chậm, còn `std::bitset` có sẵn trong C++ giúp gói cả nghìn bit vào một chỗ và xử lý cùng lúc nên nhanh hơn nhiều. Bài này mình viết lại cách dùng `bitset<>` cùng mấy bài kinh điển hay gặp, mọi người đọc giải trí nhé.

Mấy chỗ có khung bấm được bên dưới là mình nhúng HTML/CSS/JS vào luôn cho trực quan, các bạn nghịch thử cho vui.

## Bitset<> là gì

`std::bitset` là một mảng bit cố định trong thư viện chuẩn C++, khai báo trong header `<bitset>` (dùng `<bits/stdc++.h>` là có luôn). `bitset<N>` có đúng $N$ bit, mỗi bit là 0 hoặc 1, đánh số từ 0 đến $N-1$. Bit 0 là bit thấp nhất, nằm ngoài cùng bên phải khi in ra.

Thay vì mỗi phần tử tốn 1 byte như mảng `bool`, bitset nén lại còn 1 bit nên tiết kiệm khoảng 8 lần bộ nhớ. Quan trọng hơn là các phép toán trên cả bitset được cài đặt theo từng word 32/64 bit của CPU, thành ra một phép AND, OR, dịch hay đếm bit chỉ tốn cỡ $N / 64$ thao tác thay vì $N$.

Nói vậy thôi chứ bitset không làm giảm big-O đâu nha, nó chỉ giảm hằng số khoảng 64 lần. Bài $O(n^2)$ thành $O(n^2 / 64)$ chứ vẫn không thành $O(n)$ được.

Một cách hay dùng là xem bitset như tập hợp các số. Ví dụ tập $S = \{1, 3, 4\}$ viết bằng `bitset<6>` sẽ là `011010` (bit 0 là 0, bit 1 là 1, bit 3 là 1, bit 4 là 1). Khi đó giao hai tập là `&`, hợp là `|`, hiệu đối xứng là `^`, đếm số phần tử là `.count()`, còn `<< k` và `>> k` giống như cộng hoặc trừ $k$ vào mọi phần tử trong tập, mấy phần tử vượt biên sẽ bị rớt.

![Bitset lưu trong các word 64 bit](/assets/img/posts/bitset/bitset-words.svg)

<style>
.bs-demo {
  --bs-blue: #2f7df6;
  --bs-blue-soft: rgba(47, 125, 246, .13);
  --bs-blue-line: rgba(47, 125, 246, .45);
  --bs-orange: #d97706;
  --bs-orange-soft: rgba(245, 158, 11, .16);
  --bs-orange-line: rgba(245, 158, 11, .5);
  --bs-green: #16a34a;
  --bs-green-soft: rgba(34, 197, 94, .15);
  --bs-green-line: rgba(34, 197, 94, .45);
  --bs-red: #dc2626;
  --bs-red-soft: rgba(239, 68, 68, .14);
  --bs-muted: var(--text-muted-color, #777);
  --bs-border: rgba(127, 127, 127, .28);
  --bs-mono: ui-monospace, SFMono-Regular, Menlo, Consolas, "Liberation Mono", monospace;
  --bs-cell: 24px;
  --bs-gap: 3px;
  margin: 1.6rem 0 2rem;
  padding: .95rem 1rem 1rem;
  border: 1px solid var(--bs-border);
  border-radius: 12px;
  background: var(--card-bg, #fff);
  color: var(--text-color, #222);
  box-shadow: 0 8px 24px rgba(15, 23, 42, .06);
}
html[data-mode='dark'] .bs-demo {
  --bs-blue: #62a4ff;
  --bs-blue-soft: rgba(98, 164, 255, .16);
  --bs-blue-line: rgba(98, 164, 255, .5);
  --bs-orange: #fbbf24;
  --bs-orange-soft: rgba(251, 191, 36, .14);
  --bs-orange-line: rgba(251, 191, 36, .5);
  --bs-green: #4ade80;
  --bs-green-soft: rgba(74, 222, 128, .14);
  --bs-green-line: rgba(74, 222, 128, .45);
  --bs-red: #f87171;
  --bs-red-soft: rgba(248, 113, 113, .14);
  box-shadow: 0 8px 24px rgba(0, 0, 0, .25);
}
@media (prefers-color-scheme: dark) {
  html:not([data-mode]) .bs-demo {
    --bs-blue: #62a4ff;
    --bs-blue-soft: rgba(98, 164, 255, .16);
    --bs-blue-line: rgba(98, 164, 255, .5);
    --bs-orange: #fbbf24;
    --bs-orange-soft: rgba(251, 191, 36, .14);
    --bs-orange-line: rgba(251, 191, 36, .5);
    --bs-green: #4ade80;
    --bs-green-soft: rgba(74, 222, 128, .14);
    --bs-green-line: rgba(74, 222, 128, .45);
    --bs-red: #f87171;
    --bs-red-soft: rgba(248, 113, 113, .14);
    box-shadow: 0 8px 24px rgba(0, 0, 0, .25);
  }
}
.bs-head {
  font-weight: 700;
  font-size: .98rem;
  margin-bottom: .35rem;
  display: flex;
  align-items: center;
  gap: .5rem;
}
.bs-head::before {
  content: '';
  width: .55rem;
  height: .55rem;
  border-radius: 2px;
  background: var(--bs-blue);
  display: inline-block;
  flex: 0 0 auto;
}
.bs-desc {
  font-size: .86rem;
  color: var(--bs-muted);
  margin: 0 0 .75rem;
  line-height: 1.55;
}
.bs-tools {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: .5rem;
  margin-top: .8rem;
}
.bs-btn {
  appearance: none;
  border: 1px solid var(--bs-border);
  background: transparent;
  color: var(--text-color, inherit);
  border-radius: 8px;
  padding: .38rem .72rem;
  font-size: .82rem;
  font-weight: 600;
  line-height: 1.3;
  cursor: pointer;
  transition: border-color .2s, color .2s, background-color .2s, transform .12s;
}
.bs-btn:hover {
  border-color: var(--bs-blue);
  color: var(--bs-blue);
}
.bs-btn:active {
  transform: translateY(1px);
}
.bs-btn.primary {
  background: var(--bs-blue);
  border-color: var(--bs-blue);
  color: #fff;
}
.bs-btn.primary:hover {
  color: #fff;
  filter: brightness(1.06);
}
.bs-btn:disabled {
  opacity: .45;
  cursor: default;
  pointer-events: none;
}
.bs-btn:focus-visible,
button.bs-cell:focus-visible,
.bs-input:focus-visible {
  outline: 2px solid var(--bs-blue);
  outline-offset: 2px;
}
.bs-status {
  font-size: .84rem;
  color: var(--bs-muted);
  margin-top: .65rem;
  line-height: 1.55;
  min-height: 1.3rem;
}
.bs-scroll {
  overflow-x: auto;
  overflow-y: hidden;
  padding: 2px 0;
}
.bs-rows {
  display: flex;
  flex-direction: column;
  gap: .3rem;
}
.bs-row {
  display: flex;
  align-items: center;
  gap: .5rem;
  width: max-content;
  min-width: 100%;
}
.bs-label {
  flex: 0 0 86px;
  width: 86px;
  text-align: right;
  font-family: var(--bs-mono);
  font-size: .74rem;
  color: var(--bs-muted);
  white-space: nowrap;
}
.bs-cells {
  display: flex;
  gap: var(--bs-gap);
}
.bs-cell {
  width: var(--bs-cell);
  height: 25px;
  box-sizing: border-box;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 5px;
  font-family: var(--bs-mono);
  font-size: .76rem;
  font-weight: 600;
  background: rgba(127, 127, 127, .11);
  color: var(--bs-muted);
  border: 1px solid transparent;
  transition: background-color .2s, color .2s, border-color .2s;
  user-select: none;
  padding: 0;
  line-height: 1;
  flex: 0 0 auto;
}
.bs-cell.on {
  background: var(--bs-blue-soft);
  color: var(--bs-blue);
  border-color: var(--bs-blue-line);
}
.bs-cell.orange.on {
  background: var(--bs-orange-soft);
  color: var(--bs-orange);
  border-color: var(--bs-orange-line);
}
.bs-cell.green.on {
  background: var(--bs-green-soft);
  color: var(--bs-green);
  border-color: var(--bs-green-line);
}
.bs-cell.gray.on {
  background: rgba(127, 127, 127, .16);
  color: var(--text-color, #333);
  border-color: rgba(127, 127, 127, .35);
}
button.bs-cell {
  appearance: none;
  cursor: pointer;
}
button.bs-cell:hover {
  border-color: var(--bs-blue);
}
.bs-cell.pop {
  animation: bs-pop .28s ease;
}
.bs-val {
  font-family: var(--bs-mono);
  font-size: .74rem;
  color: var(--bs-muted);
  margin-left: .2rem;
  white-space: nowrap;
}
.bs-legend {
  display: flex;
  flex-wrap: wrap;
  gap: .35rem .9rem;
  margin-top: .55rem;
  font-size: .76rem;
  color: var(--bs-muted);
}
.bs-legend span {
  display: inline-flex;
  align-items: center;
  gap: .32rem;
}
.bs-dot {
  width: .62rem;
  height: .62rem;
  border-radius: 50%;
  display: inline-block;
  flex: 0 0 auto;
}
.bs-dot.blue {
  background: var(--bs-blue);
}
.bs-dot.orange {
  background: var(--bs-orange);
}
.bs-dot.green {
  background: var(--bs-green);
}
.bs-chip-row {
  display: flex;
  flex-wrap: wrap;
  gap: .35rem;
  margin-bottom: .65rem;
}
.bs-chip {
  font-family: var(--bs-mono);
  font-size: .76rem;
  padding: .12rem .52rem;
  border-radius: 999px;
  border: 1px solid var(--bs-border);
  color: var(--bs-muted);
  transition: background-color .2s, color .2s, border-color .2s;
}
.bs-chip.done {
  background: var(--bs-green-soft);
  color: var(--bs-green);
  border-color: var(--bs-green-line);
}
.bs-chip.cur {
  background: var(--bs-orange-soft);
  color: var(--bs-orange);
  border-color: var(--bs-orange-line);
}
.bs-field {
  display: inline-flex;
  align-items: center;
  gap: .35rem;
  font-size: .82rem;
  color: var(--bs-muted);
  margin: 0;
}
.bs-input {
  font-family: var(--bs-mono);
  font-size: .84rem;
  padding: .35rem .55rem;
  border-radius: 8px;
  border: 1px solid var(--bs-border);
  background: transparent;
  color: var(--text-color, inherit);
  width: 7.5rem;
  max-width: 100%;
  outline: none;
}
.bs-input:focus {
  border-color: var(--bs-blue);
}
@keyframes bs-pop {
  0% { transform: scale(1); }
  45% { transform: scale(1.18); }
  100% { transform: scale(1); }
}
@keyframes bs-new-cell {
  0% { transform: scale(.4); opacity: 0; }
  100% { transform: scale(1); opacity: 1; }
}
@media (max-width: 575px) {
  .bs-demo {
    --bs-cell: 19px;
    --bs-gap: 2px;
    padding: .8rem .7rem .85rem;
  }
  .bs-label {
    flex-basis: 62px;
    width: 62px;
    font-size: .66rem;
  }
  .bs-cell {
    font-size: .68rem;
    height: 22px;
  }
}
</style>

<div class="bs-demo" id="bs-bitwise">
  <div class="bs-head">Play with bitset&lt;8&gt;</div>
  <p class="bs-desc">Click the bits of A and B to toggle them. Every row below is recomputed on the spot; the number on the right is the decimal value.</p>
  <div class="bs-rows" id="bw-rows"></div>
  <div class="bs-tools">
    <button type="button" class="bs-btn" id="bw-random">Random</button>
    <button type="button" class="bs-btn" id="bw-reset">Reset</button>
  </div>
  <div class="bs-status">~A flips all 8 bits, and bits shifted past bit 7 or below bit 0 are dropped.</div>
</div>
<script>
(function () {
  var root = document.getElementById('bs-bitwise');
  if (!root) return;
  var W = 8;
  var ALL = (1 << W) - 1;
  var a = 45;
  var b = 22;
  var defs = [
    { id: 'a', label: 'A', input: true },
    { id: 'b', label: 'B', input: true },
    { id: 'and', label: 'A & B', color: 'green', f: function (x, y) { return x & y; } },
    { id: 'or', label: 'A | B', f: function (x, y) { return x | y; } },
    { id: 'xor', label: 'A ^ B', color: 'orange', f: function (x, y) { return x ^ y; } },
    { id: 'not', label: '~A', color: 'gray', f: function (x) { return (~x) & ALL; } },
    { id: 'shl', label: 'A << 1', color: 'orange', f: function (x) { return (x << 1) & ALL; } },
    { id: 'shr', label: 'A >> 1', color: 'gray', f: function (x) { return x >> 1; } }
  ];
  var rowsEl = document.getElementById('bw-rows');
  var map = {};
  function paint(entry, v) {
    for (var i = 0; i < W; ++i) {
      var bit = (v >> (W - 1 - i)) & 1;
      entry.cells[i].textContent = bit ? '1' : '0';
      entry.cells[i].classList.toggle('on', !!bit);
    }
    entry.val.textContent = v;
  }
  defs.forEach(function (d) {
    var row = document.createElement('div');
    row.className = 'bs-row';
    var lab = document.createElement('div');
    lab.className = 'bs-label';
    lab.textContent = d.label;
    var cells = document.createElement('div');
    cells.className = 'bs-cells';
    var cellEls = [];
    for (var k = W - 1; k >= 0; --k) {
      var c = document.createElement(d.input ? 'button' : 'span');
      c.className = 'bs-cell' + (!d.input && d.color ? ' ' + d.color : '');
      if (d.input) {
        c.type = 'button';
        c.setAttribute('aria-label', d.label + ' bit ' + k);
        c.addEventListener('click', (function (bit, id) {
          return function (ev) {
            if (id === 'a') a ^= 1 << bit;
            else b ^= 1 << bit;
            updateOutputs();
            var cell = ev.currentTarget;
            cell.classList.remove('pop');
            void cell.offsetWidth;
            cell.classList.add('pop');
          };
        })(k, d.id));
      }
      cells.appendChild(c);
      cellEls.push(c);
    }
    var val = document.createElement('span');
    val.className = 'bs-val';
    row.appendChild(lab);
    row.appendChild(cells);
    row.appendChild(val);
    rowsEl.appendChild(row);
    map[d.id] = { cells: cellEls, val: val };
  });
  function updateOutputs() {
    paint(map.a, a);
    paint(map.b, b);
    defs.forEach(function (d) {
      if (!d.input) paint(map[d.id], d.f(a, b));
    });
  }
  document.getElementById('bw-random').addEventListener('click', function () {
    a = Math.floor(Math.random() * (ALL + 1));
    b = Math.floor(Math.random() * (ALL + 1));
    updateOutputs();
  });
  document.getElementById('bw-reset').addEventListener('click', function () {
    a = 45;
    b = 22;
    updateOutputs();
  });
  updateOutputs();
})();
</script>

## Cách dùng bitset<>

Khai báo thì đơn giản, `bitset<N> b;` với `N` là hằng số biết lúc biên dịch. Mặc định bitset toàn số 0, muốn khởi tạo từ số hay chuỗi bit thì truyền vô constructor. Ví dụ dưới đây in ra kết quả của mấy phép toán cơ bản:

```cpp
#include <bits/stdc++.h>
#define int long long
#define endl "\n"

using namespace std;

void solve() {
    bitset<8> a(45);            // 00101101
    bitset<8> b("00010110");    // 22

    cout << (a & b) << endl;    // 00000100
    cout << (a | b) << endl;    // 00111111
    cout << (a ^ b) << endl;    // 00111011
    cout << (a << 1) << endl;   // 01011010
    cout << (~a) << endl;       // 11010010

    a.set(0);
    a.reset(2);
    a.flip(3);
    cout << a.count() << " " << a.test(1) << endl; // 2 0
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

Ở đây `a = 45 = 00101101`, còn `b = 22 = 00010110`. Năm dòng đầu lần lượt ra `00000100`, `00111111`, `00111011`, `01011010` và `11010010`. Sau khi `reset(2)`, `flip(3)` thì `a` còn `00100001`, nên dòng cuối in ra `2 0`.

Mấy hàm với toán tử hay dùng của `bitset<>`:

- Khởi tạo: `bitset<N> b;` toàn 0, `bitset<N> b(x);` từ số nguyên, `bitset<N> b("1010");` từ chuỗi bit. Ký tự cuối cùng của chuỗi là bit 0, chuỗi ngắn hơn `N` thì mấy bit cao tự động là 0.
- Truy cập bit: `b[i]` với $0 \le i < N$, dùng để đọc hoặc gán như mảng bình thường. Ngoài ra có `b.test(i)` để kiểm tra bit thứ $i$.
- Bật tắt bit: `b.set(i)`, `b.reset(i)`, `b.flip(i)` cho một bit; gọi không tham số `b.set()`, `b.reset()`, `b.flip()` thì làm cho cả bitset.
- Thông tin: `b.count()` đếm số bit 1, `b.size()`, `b.any()`, `b.none()`, `b.all()`.
- Toán tử: `&`, `|`, `^`, `~`, `<<`, `>>`, `&=`, `|=`, `^=`, `<<=`, `>>=`, `==`, `!=`.
- Chuyển đổi: `b.to_string()`, `b.to_ulong()`, `b.to_ullong()`.

Nếu cần duyệt qua các bit 1 thì GCC (libstdc++) có sẵn `_Find_first()` và `_Find_next(i)`, chạy nhanh hơn quét từng bit một:

```cpp
bitset<100> b;
b.set(3);
b.set(10);
b.set(50);

for (int i = b._Find_first(); i < (int)b.size(); i = b._Find_next(i)) {
    cout << i << " ";
}
```

Đoạn trên in ra `3 10 50`. Lưu ý hai hàm này là phần mở rộng của thư viện GCC chứ không phải chuẩn C++, bên Codeforces hay VNOJ đều dùng GCC nên cứ dùng bình thường, còn đem qua MSVC thì không có đâu.

Vài chỗ dễ sai khi dùng `bitset<>`:

- `N` phải là hằng số lúc compile, không đọc `n` từ input rồi khai báo `bitset<n>` được. Nếu mỗi test một `N` khác nhau thì có thể tự viết bitset động bằng `vector<unsigned long long>`, hoặc chịu khó dùng cố định `MAXN` nếu chênh lệch không quá lớn.
- Bitset lớn nên khai báo ở ngoài toàn cục hoặc `static`. Một `bitset<1000000001>` tốn khoảng 125MB, khai báo trong hàm là tràn stack ngay. Các mảng `bitset<N> a[N]` càng phải để toàn cục.
- `~b` đảo toàn bộ `N` bit của bitset chứ không chỉ mấy bit mình đang quan tâm. Với bitset động hoặc mảng `unsigned long long` còn phải nhớ mask mấy bit dư ở word cuối.
- `b.count()` trả về `size_t` không dấu. Lấy hai `count()` trừ nhau thì nhớ ép về `int` hoặc `long long` trước, không là bị underflow đó.
- `std::bitset` không có phép trừ, nhân hay chia. Mấy kỹ thuật như LCS bit-parallel cần trừ hai bitset theo kiểu số nhị phân lớn thì phải tự viết, còn `vector<bool>` tuy cũng nén bit nhưng truy cập chậm vì dùng proxy.

## Ứng dụng 1: Subset sum

Bài toán kinh điển là cho $n$ số nguyên dương, hỏi có bao nhiêu tổng khác nhau tạo được từ một tập con. Cách thường làm là dùng mảng `bool dp[s]`, với mỗi số `x` duyệt `s` từ lớn về nhỏ rồi `dp[s] |= dp[s - x]`, độ phức tạp $O(nS)$ với $S$ là tổng các số.

Nhìn kỹ thì `dp[s] |= dp[s - x]` giống hệt việc dịch cả thanh bit sang trái `x` vị trí rồi OR với chính nó. Dùng `bitset<>` chỉ cần đúng một dòng:

```cpp
dp |= dp << x;
```

Độ phức tạp giảm còn $O(nS / 64)$, code thì ngắn hơn hẳn. Bấm thử cái dưới đây sẽ thấy mấy bit dịch sang phải theo chỉ số tổng:

<div class="bs-demo" id="bs-subset">
  <div class="bs-head">Subset sum: dp |= dp << x</div>
  <p class="bs-desc">Each row shows sums 0 to 12. A lit bit means that sum is reachable. Press the button to add items 3, 4 and 5 one by one: orange bits are the shifted copy, green bits are newly reachable sums.</p>
  <div class="bs-chip-row" id="ss-items"></div>
  <div class="bs-scroll">
    <div class="bs-rows">
      <div class="bs-row" id="ss-old"></div>
      <div class="bs-row" id="ss-shift"></div>
      <div class="bs-row" id="ss-new"></div>
    </div>
  </div>
  <div class="bs-legend">
    <span><i class="bs-dot blue"></i>already reachable</span>
    <span><i class="bs-dot orange"></i>shifted copy</span>
    <span><i class="bs-dot green"></i>newly reachable</span>
  </div>
  <div class="bs-tools">
    <button type="button" class="bs-btn primary" id="ss-next">Add item x = 3</button>
    <button type="button" class="bs-btn" id="ss-reset">Reset</button>
  </div>
  <div class="bs-status" id="ss-status"></div>
</div>
<script>
(function () {
  var root = document.getElementById('bs-subset');
  if (!root) return;
  var ITEMS = [3, 4, 5];
  var MAXS = 12;
  var FULL = (1 << (MAXS + 1)) - 1;
  var idx = 0;
  var dp = 1;
  var rowOld = document.getElementById('ss-old');
  var rowShift = document.getElementById('ss-shift');
  var rowNew = document.getElementById('ss-new');
  var chipsEl = document.getElementById('ss-items');
  var btnNext = document.getElementById('ss-next');
  var btnReset = document.getElementById('ss-reset');
  var statusEl = document.getElementById('ss-status');
  function sumsOf(v) {
    var arr = [];
    for (var s = 0; s <= MAXS; ++s) {
      if ((v >> s) & 1) arr.push(s);
    }
    return arr;
  }
  function renderChips() {
    chipsEl.textContent = '';
    ITEMS.forEach(function (x, i) {
      var chip = document.createElement('span');
      chip.className = 'bs-chip';
      if (i < idx) chip.classList.add('done');
      else if (i === idx) chip.classList.add('cur');
      chip.textContent = 'x = ' + x;
      chipsEl.appendChild(chip);
    });
  }
  function buildRow(rowEl, label, val, cellClass, newBits, shiftBy) {
    rowEl.textContent = '';
    var lab = document.createElement('div');
    lab.className = 'bs-label';
    lab.textContent = label;
    rowEl.appendChild(lab);
    var cells = document.createElement('div');
    cells.className = 'bs-cells';
    if (shiftBy) {
      cells.classList.add('bs-slide');
      cells.style.setProperty('--shift', String(shiftBy));
    }
    for (var s = 0; s <= MAXS; ++s) {
      var c = document.createElement('span');
      var on = (val >> s) & 1;
      c.className = 'bs-cell';
      if (on) {
        c.classList.add('on');
        if (cellClass) c.classList.add(cellClass);
      }
      if (newBits && ((newBits >> s) & 1)) {
        c.classList.add('green', 'bs-new-cell');
      }
      c.textContent = on ? '1' : '0';
      cells.appendChild(c);
    }
    rowEl.appendChild(cells);
  }
  function renderIdle() {
    renderChips();
    buildRow(rowOld, 'dp', dp, null, 0, 0);
    buildRow(rowShift, 'dp << ' + ITEMS[0], 0, null, 0, 0);
    buildRow(rowNew, 'dp | (dp << ' + ITEMS[0] + ')', 0, null, 0, 0);
    statusEl.textContent = 'Current reachable sums: ' + sumsOf(dp).join(', ') + '. Press the button to add item x = ' + ITEMS[0] + '.';
    btnNext.textContent = 'Add item x = ' + ITEMS[0];
    btnNext.disabled = false;
  }
  function step() {
    if (idx >= ITEMS.length) return;
    var x = ITEMS[idx];
    var old = dp;
    var shifted = (old << x) & FULL;
    var next = old | shifted;
    var added = next ^ old;
    dp = next;
    idx++;
    renderChips();
    buildRow(rowOld, 'dp', old, null, 0, 0);
    buildRow(rowShift, 'dp << ' + x, shifted, 'orange', 0, x);
    buildRow(rowNew, 'dp | (dp << ' + x + ')', next, null, added, 0);
    var sums = sumsOf(next);
    if (idx === ITEMS.length) {
      statusEl.textContent = 'Done. Reachable sums: ' + sums.join(', ') + ' (' + sums.length + ' sums).';
      btnNext.textContent = 'All items added';
      btnNext.disabled = true;
    } else {
      statusEl.textContent = 'After adding x = ' + x + ': reachable sums = ' + sums.join(', ') + '.';
      btnNext.textContent = 'Add item x = ' + ITEMS[idx];
    }
  }
  function reset() {
    idx = 0;
    dp = 1;
    renderIdle();
  }
  btnNext.addEventListener('click', step);
  btnReset.addEventListener('click', reset);
  renderIdle();
})();
</script>

### CSES - Money Sums

Đề cho $n \le 100$ đồng xu, mỗi đồng có giá trị không quá $1000$. Cần in ra số tổng khác nhau tạo được và liệt kê các tổng đó theo thứ tự tăng dần. Tổng lớn nhất là $10^5$ nên chỉ cần một `bitset` cỡ $10^5 + 5$. Tổng 0 luôn tạo được từ tập rỗng nhưng đề không tính nên lúc in nhớ trừ đi 1.

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 1e5 + 5;

int n;
bitset<N> dp;

void solve() {
    cin >> n;
    dp[0] = 1;

    int sum = 0;
    rep(i, 1, n) {
        int x;
        cin >> x;
        sum += x;
        dp |= dp << x;
    }

    cout << (int)dp.count() - 1 << endl;
    rep(s, 1, sum) {
        if (dp[s]) cout << s << " ";
    }
    cout << endl;
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

Độ phức tạp: $O(nS / 64)$ với $S = \sum a_i$, bộ nhớ $O(S / 64)$ word.

Nếu mỗi loại đồng xu có số lượng `cnt[v]` thì không nên thêm từng đồng một, nhất là khi `cnt` lớn. Tách `cnt[v]` thành các nhóm $1, 2, 4, \dots$ như binary lifting, mỗi nhóm coi như một vật mới có khối lượng `take * v` rồi vẫn `dp |= dp << ...`. Số vật giảm còn $O(\log cnt)$:

```cpp
for (int v = 1; v <= maxVal; ++v) {
    int c = cnt[v];
    for (int k = 1; c > 0; k <<= 1) {
        int take = min(k, c);
        dp |= dp << (take * v);
        c -= take;
    }
}
```

Một hạn chế của bitset là nó chỉ trả lời được có tạo được tổng đó hay không. Bài nào yêu cầu đếm số cách tạo tổng thì bitset không đếm được, phải quay lại DP thường hoặc dùng thêm NTT.

## Ứng dụng 2: Đồ thị

Bitset rất hợp với ma trận kề. Mỗi hàng của ma trận kề chính là một bitset $N$ bit, trong đó bit $j$ bằng 1 nếu có cạnh từ $i$ tới $j$. Hai thao tác hay xài nhất là giao hai bitset để đếm đỉnh chung, và OR các bitset để lan truyền khả năng đi tới.

### CSES - Reachable Nodes

Đề cho một DAG $n \le 5 \cdot 10^4$ đỉnh, $m \le 10^5$ cạnh. Với mỗi đỉnh $u$, cần in ra số đỉnh mà $u$ đi tới được, tính cả $u$. Gọi `reach[u]` là bitset $N$ bit, bit $v$ bằng 1 nếu $u$ đi tới được $v$. Nếu xử lý các đỉnh theo thứ tự topo ngược thì mọi đỉnh con của $u$ đều đã có `reach` xong, mình chỉ cần gom lại:

```cpp
reach[u][u] = 1;
for (int v : g[u]) reach[u] |= reach[v];
```

Còn đây là code đầy đủ, duyệt topo bằng Kahn rồi làm ngược lại:

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 5e4 + 5;

int n, m;
int indeg[N];
vector<int> g[N], topo;
bitset<N> reach[N];

void solve() {
    cin >> n >> m;
    rep(i, 1, m) {
        int u, v;
        cin >> u >> v;
        g[u].push_back(v);
        ++indeg[v];
    }

    queue<int> q;
    rep(i, 1, n) {
        if (indeg[i] == 0) q.push(i);
    }
    while (q.size()) {
        int u = q.front();
        q.pop();
        topo.push_back(u);
        for (int v : g[u]) {
            if (--indeg[v] == 0) q.push(v);
        }
    }

    for (int i = (int)topo.size() - 1; i >= 0; --i) {
        int u = topo[i];
        reach[u][u] = 1;
        for (int v : g[u]) reach[u] |= reach[v];
    }

    rep(i, 1, n) cout << reach[i].count() << " \n"[i == n];
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

Mảng `reach` có $5 \cdot 10^4$ bitset, mỗi bitset $5 \cdot 10^4$ bit nên tốn khoảng $5 \cdot 10^4 \times 5 \cdot 10^4 / 8 \approx 312.5$ MB, vừa với giới hạn 512 MB của CSES. Nhớ khai báo toàn cục chứ đừng để trong hàm. Nếu bộ nhớ chỉ cho khoảng 256 MB thì có thể chia các đỉnh đích làm hai nửa, mỗi lần chỉ lưu bitset cho một nửa rồi chạy hai lượt, tổng kết quả lại. Độ phức tạp thời gian là $O((n + m) + mN / 64)$.

Bấm thử đồ thị nhỏ dưới đây để xem thứ tự xử lý và các bit được OR dần:

<div class="bs-demo" id="bs-dag">
  <div class="bs-head">Reachable Nodes: reverse topological order</div>
  <p class="bs-desc">A 6-node DAG with topological order 1, 2, 3, 4, 5, 6. Process nodes from 6 back to 1: each node starts with its own bit, then ORs the rows of its outgoing neighbors.</p>
  <div class="bs-dag-layout">
    <div class="bs-dag-graph">
      <svg id="dg-svg" viewBox="0 0 470 220" role="img" aria-label="Small DAG"></svg>
    </div>
    <div class="bs-scroll bs-dag-rows">
      <div class="bs-rows" id="dg-rows"></div>
    </div>
  </div>
  <div class="bs-tools">
    <button type="button" class="bs-btn primary" id="dg-step">Next step</button>
    <button type="button" class="bs-btn" id="dg-auto">Auto run</button>
    <button type="button" class="bs-btn" id="dg-reset">Reset</button>
  </div>
  <div class="bs-status" id="dg-status"></div>
</div>
<style>
#bs-dag .bs-dag-layout {
  display: flex;
  flex-wrap: wrap;
  gap: .9rem;
  align-items: center;
}
#bs-dag .bs-dag-graph {
  flex: 1 1 300px;
  min-width: 250px;
  max-width: 440px;
}
#bs-dag .bs-dag-graph svg {
  width: 100%;
  height: auto;
  display: block;
}
#bs-dag .bs-dag-rows {
  flex: 1 1 240px;
}
#bs-dag .dg-edge {
  stroke: rgba(127, 127, 127, .5);
  stroke-width: 1.8;
  transition: stroke .25s, stroke-width .25s;
}
#bs-dag .dg-edge.lit {
  stroke: var(--bs-orange);
  stroke-width: 2.8;
}
#bs-dag .dg-node circle {
  fill: var(--card-bg, #fff);
  stroke: rgba(127, 127, 127, .55);
  stroke-width: 1.8;
  transition: fill .25s, stroke .25s;
}
#bs-dag .dg-node text {
  font-family: var(--bs-mono);
  font-size: 13px;
  font-weight: 700;
  fill: var(--text-color, #333);
  text-anchor: middle;
  dominant-baseline: central;
  pointer-events: none;
}
#bs-dag .dg-node.done circle {
  fill: var(--bs-blue);
  stroke: var(--bs-blue);
}
#bs-dag .dg-node.done text {
  fill: #fff;
}
#bs-dag .dg-node.active circle {
  fill: var(--bs-orange);
  stroke: var(--bs-orange);
  animation: dg-glow .7s ease;
}
#bs-dag .dg-node.active text {
  fill: #fff;
}
#bs-dag .bs-row.pending {
  opacity: .45;
}
#bs-dag .bs-new-cell {
  animation: bs-new-cell .45s ease both;
}
@keyframes dg-glow {
  0% { stroke-width: 6; }
  100% { stroke-width: 1.8; }
}
</style>
<script>
(function () {
  var root = document.getElementById('bs-dag');
  if (!root) return;
  var NS = 'http://www.w3.org/2000/svg';
  var POS = {
    1: { x: 45, y: 110 },
    2: { x: 140, y: 55 },
    3: { x: 140, y: 165 },
    4: { x: 245, y: 110 },
    5: { x: 330, y: 165 },
    6: { x: 415, y: 110 }
  };
  var NODES = [1, 2, 3, 4, 5, 6];
  var EDGES = [[1, 2], [1, 3], [2, 4], [3, 4], [3, 5], [4, 6], [5, 6]];
  var ADJ = {};
  var ORDER = [6, 5, 4, 3, 2, 1];
  var reach = {};
  var processed = {};
  var stepIdx = 0;
  var timer = null;
  var svg = document.getElementById('dg-svg');
  var rowsEl = document.getElementById('dg-rows');
  var btnStep = document.getElementById('dg-step');
  var btnAuto = document.getElementById('dg-auto');
  var btnReset = document.getElementById('dg-reset');
  var statusEl = document.getElementById('dg-status');
  NODES.forEach(function (u) {
    ADJ[u] = [];
    reach[u] = 0;
  });
  EDGES.forEach(function (e) {
    ADJ[e[0]].push(e[1]);
  });
  function addSvg(tag, attrs) {
    var el = document.createElementNS(NS, tag);
    Object.keys(attrs).forEach(function (k) {
      el.setAttribute(k, attrs[k]);
    });
    return el;
  }
  function markerDef(id, color) {
    var m = addSvg('marker', {
      id: id,
      viewBox: '0 0 7 7',
      refX: '6',
      refY: '3.5',
      markerWidth: '7',
      markerHeight: '7',
      markerUnits: 'userSpaceOnUse',
      orient: 'auto'
    });
    var p = addSvg('path', { d: 'M0,0 L7,3.5 L0,7 z', fill: color });
    m.appendChild(p);
    return m;
  }
  function edgePoints(a, b) {
    var p = POS[a];
    var q = POS[b];
    var dx = q.x - p.x;
    var dy = q.y - p.y;
    var len = Math.sqrt(dx * dx + dy * dy);
    var ux = dx / len;
    var uy = dy / len;
    return {
      x1: p.x + ux * 19,
      y1: p.y + uy * 19,
      x2: q.x - ux * 25,
      y2: q.y - uy * 25
    };
  }
  function buildSvg() {
    svg.textContent = '';
    var defs = addSvg('defs', {});
    defs.appendChild(markerDef('dg-arrow', 'rgba(127,127,127,.65)'));
    defs.appendChild(markerDef('dg-arrow-lit', '#d97706'));
    svg.appendChild(defs);
    EDGES.forEach(function (e) {
      var pts = edgePoints(e[0], e[1]);
      var line = addSvg('line', {
        x1: pts.x1,
        y1: pts.y1,
        x2: pts.x2,
        y2: pts.y2,
        'class': 'dg-edge',
        'data-key': e[0] + '-' + e[1],
        'marker-end': 'url(#dg-arrow)'
      });
      svg.appendChild(line);
    });
    NODES.forEach(function (u) {
      var p = POS[u];
      var g = addSvg('g', { 'class': 'dg-node', 'data-id': String(u) });
      g.appendChild(addSvg('circle', { cx: p.x, cy: p.y, r: 19 }));
      var t = addSvg('text', { x: p.x, y: p.y });
      t.textContent = String(u);
      g.appendChild(t);
      svg.appendChild(g);
    });
  }
  function listOf(v) {
    var arr = [];
    for (var u = 1; u <= 6; ++u) {
      if ((v >> (u - 1)) & 1) arr.push(u);
    }
    return '{' + arr.join(', ') + '}';
  }
  function bitCount(v) {
    var c = 0;
    while (v) {
      c += v & 1;
      v >>= 1;
    }
    return c;
  }
  function renderRows(added) {
    rowsEl.textContent = '';
    NODES.forEach(function (u) {
      var row = document.createElement('div');
      row.className = 'bs-row';
      if (!processed[u]) row.classList.add('pending');
      var lab = document.createElement('div');
      lab.className = 'bs-label';
      lab.textContent = 'reach[' + u + ']';
      row.appendChild(lab);
      var cells = document.createElement('div');
      cells.className = 'bs-cells';
      var v = reach[u];
      for (var j = 1; j <= 6; ++j) {
        var c = document.createElement('span');
        var on = (v >> (j - 1)) & 1;
        c.className = 'bs-cell';
        if (on) c.classList.add('on');
        if (added && ((added >> (j - 1)) & 1)) c.classList.add('green', 'bs-new-cell');
        c.textContent = on ? '1' : '0';
        cells.appendChild(c);
      }
      row.appendChild(cells);
      var val = document.createElement('span');
      val.className = 'bs-val';
      val.textContent = bitCount(v);
      row.appendChild(val);
      rowsEl.appendChild(row);
    });
  }
  function syncNodes(activeU) {
    svg.querySelectorAll('.dg-node').forEach(function (g) {
      g.classList.remove('active');
      var id = Number(g.getAttribute('data-id'));
      g.classList.toggle('done', !!processed[id]);
    });
    if (activeU) {
      var cur = svg.querySelector('.dg-node[data-id="' + activeU + '"]');
      if (cur) cur.classList.add('done', 'active');
    }
    svg.querySelectorAll('.dg-edge').forEach(function (line) {
      var key = line.getAttribute('data-key');
      var from = Number(key.split('-')[0]);
      if (from === activeU) {
        line.classList.add('lit');
        line.setAttribute('marker-end', 'url(#dg-arrow-lit)');
      } else {
        line.classList.remove('lit');
        line.setAttribute('marker-end', 'url(#dg-arrow)');
      }
    });
  }
  function stopAuto() {
    if (timer) {
      clearInterval(timer);
      timer = null;
    }
    btnAuto.textContent = 'Auto run';
  }
  function doStep() {
    if (stepIdx >= ORDER.length) {
      stopAuto();
      return;
    }
    var u = ORDER[stepIdx];
    var nv = 1 << (u - 1);
    ADJ[u].forEach(function (v) {
      nv |= reach[v];
    });
    var old = reach[u];
    reach[u] = nv;
    processed[u] = true;
    stepIdx++;
    syncNodes(u);
    renderRows(nv ^ old);
    if (stepIdx === ORDER.length) {
      statusEl.textContent = 'Done. reach[' + u + '] = ' + listOf(nv) + '. From node 1 you can reach ' + bitCount(reach[1]) + ' nodes.';
      btnStep.textContent = 'All done';
      btnStep.disabled = true;
      btnAuto.disabled = true;
      stopAuto();
    } else {
      statusEl.textContent = 'Processed node ' + u + ': reach[' + u + '] = ' + listOf(nv) + ' (' + bitCount(nv) + ' nodes).';
      btnStep.textContent = 'Next step';
    }
  }
  function reset() {
    stopAuto();
    reach = {};
    processed = {};
    NODES.forEach(function (u) {
      reach[u] = 0;
    });
    stepIdx = 0;
    btnAuto.disabled = false;
    btnStep.disabled = false;
    btnStep.textContent = 'Next step';
    buildSvg();
    syncNodes(0);
    renderRows(0);
    statusEl.textContent = 'Topological order: 1, 2, 3, 4, 5, 6. Processing backwards: 6, 5, 4, 3, 2, 1. Press Next step or Auto run.';
  }
  btnStep.addEventListener('click', function () {
    stopAuto();
    doStep();
  });
  btnAuto.addEventListener('click', function () {
    if (timer) {
      stopAuto();
      return;
    }
    if (stepIdx >= ORDER.length) return;
    btnAuto.textContent = 'Stop';
    timer = setInterval(function () {
      doStep();
      if (stepIdx >= ORDER.length) {
        if (timer) {
          clearInterval(timer);
          timer = null;
        }
        btnAuto.textContent = 'Auto run';
      }
    }, 950);
  });
  btnReset.addEventListener('click', reset);
  reset();
})();
</script>

Với đồ thị có hướng tổng quát, có chu trình thì xử lý kiểu topo không được nữa. Lúc đó có thể dùng Warshall cải tiến bằng bitset: khởi tạo `reach[i]` gồm chính đỉnh `i` và các đỉnh kề, sau đó:

```cpp
for (int k = 1; k <= n; ++k) {
    for (int i = 1; i <= n; ++i) {
        if (reach[i][k]) reach[i] |= reach[k];
    }
}
```

Độ phức tạp là $O(n^3 / 64)$, bộ nhớ $O(n^2 / 8)$ byte. Với $n$ cỡ vài nghìn thì ổn, còn bài CSES Reachability Queries có $n \le 5 \cdot 10^4$ thì phải co SCC lại trước rồi mới chạy bitset trên DAG, hoặc xử lý offline theo kiểu khác.

### AtCoder ABC 258 G - Triangle

Bài này cho ma trận kề của đồ thị vô hướng $n \le 3000$ đỉnh, đếm số bộ ba $(i, j, k)$ đôi một có cạnh với nhau. Với mỗi cặp đỉnh $i < j$ có cạnh, số đỉnh $k$ nối với cả $i$ lẫn $j$ chính là số bit 1 của `adj[i] & adj[j]`. Cộng hết lại thì mỗi tam giác bị đếm 3 lần ứng với 3 cạnh của nó, nên kết quả cuối cùng chia 3. Code như sau:

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 3e3 + 5;

int n;
bitset<N> adj[N];

void solve() {
    cin >> n;
    rep(i, 0, n - 1) {
        string s;
        cin >> s;
        rep(j, 0, n - 1) {
            if (s[j] == '1') adj[i][j] = 1;
        }
    }

    int res = 0;
    rep(i, 0, n - 1) rep(j, i + 1, n - 1) {
        if (adj[i][j]) res += (adj[i] & adj[j]).count();
    }

    cout << res / 3 << endl;
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

Chú ý đáp án có thể lên cỡ $\binom{3000}{3} \approx 4.5 \cdot 10^9$ nên phải dùng `long long`, ở đây `#define int long long` lo giùm rồi. Độ phức tạp $O(n^3 / 64)$, với $n = 3000$ chạy thoải mái trong 3 giây. Bấm thử đồ thị nhỏ bên dưới để thấy `(adj[i] & adj[j]).count()` hoạt động ra sao:

<div class="bs-demo" id="bs-tri">
  <div class="bs-head">Count triangles with bitset intersections</div>
  <p class="bs-desc">Click an edge to toggle it. Row adj[i] is the adjacency bitset of node i (cell j is 1 when i is connected to j). For every edge (i, j) we add the popcount of adj[i] &amp; adj[j], then divide the total by 3.</p>
  <div class="bs-tri-layout">
    <div class="bs-tri-graph">
      <svg id="tri-svg" viewBox="0 0 480 330" role="img" aria-label="Small undirected graph"></svg>
    </div>
    <div class="bs-scroll bs-tri-rows">
      <div class="bs-rows" id="tri-rows"></div>
    </div>
  </div>
  <div class="bs-tools">
    <button type="button" class="bs-btn" id="tri-reset">Reset edges</button>
  </div>
  <div class="bs-status" id="tri-status"></div>
</div>
<style>
#bs-tri .bs-tri-layout {
  display: flex;
  flex-wrap: wrap;
  gap: .9rem;
  align-items: center;
}
#bs-tri .bs-tri-graph {
  flex: 1 1 300px;
  min-width: 250px;
  max-width: 440px;
}
#bs-tri .bs-tri-graph svg {
  width: 100%;
  height: auto;
  max-height: 330px;
  display: block;
}
#bs-tri .bs-tri-rows {
  flex: 1 1 240px;
}
#bs-tri .tri-edge {
  stroke: rgba(127, 127, 127, .28);
  stroke-width: 1.8;
  pointer-events: none;
  transition: stroke .2s, stroke-width .2s;
}
#bs-tri .tri-edge.on {
  stroke: var(--bs-blue);
  stroke-width: 3;
}
#bs-tri .tri-hit {
  stroke: transparent;
  stroke-width: 16;
  stroke-linecap: round;
  cursor: pointer;
  outline: none;
}
#bs-tri .tri-hit:hover,
#bs-tri .tri-hit:focus-visible {
  stroke: var(--bs-orange-soft);
}
#bs-tri .tri-node circle {
  fill: var(--card-bg, #fff);
  stroke: rgba(127, 127, 127, .55);
  stroke-width: 1.8;
}
#bs-tri .tri-node text {
  font-family: var(--bs-mono);
  font-size: 13px;
  font-weight: 700;
  fill: var(--text-color, #333);
  text-anchor: middle;
  dominant-baseline: central;
  pointer-events: none;
}
</style>
<script>
(function () {
  var root = document.getElementById('bs-tri');
  if (!root) return;
  var NS = 'http://www.w3.org/2000/svg';
  var POS = {
    1: { x: 240, y: 40 },
    2: { x: 364, y: 130 },
    3: { x: 316, y: 275 },
    4: { x: 164, y: 275 },
    5: { x: 116, y: 130 }
  };
  var PAIRS = [[1, 2], [1, 3], [1, 4], [1, 5], [2, 3], [2, 4], [2, 5], [3, 4], [3, 5], [4, 5]];
  var DEFAULT = ['1-2', '2-3', '1-3', '1-4', '3-4'];
  var active = {};
  var svg = document.getElementById('tri-svg');
  var rowsEl = document.getElementById('tri-rows');
  var statusEl = document.getElementById('tri-status');
  var btnReset = document.getElementById('tri-reset');
  function addSvg(tag, attrs) {
    var el = document.createElementNS(NS, tag);
    Object.keys(attrs).forEach(function (k) {
      el.setAttribute(k, attrs[k]);
    });
    return el;
  }
  function buildSvg() {
    svg.textContent = '';
    PAIRS.forEach(function (pair) {
      var p = POS[pair[0]];
      var q = POS[pair[1]];
      svg.appendChild(addSvg('line', {
        x1: p.x, y1: p.y, x2: q.x, y2: q.y,
        'class': 'tri-edge',
        'data-key': pair[0] + '-' + pair[1]
      }));
    });
    PAIRS.forEach(function (pair) {
      var p = POS[pair[0]];
      var q = POS[pair[1]];
      var key = pair[0] + '-' + pair[1];
      var hit = addSvg('line', {
        x1: p.x, y1: p.y, x2: q.x, y2: q.y,
        'class': 'tri-hit',
        role: 'button',
        tabindex: '0',
        'aria-label': 'Toggle edge ' + pair[0] + '-' + pair[1]
      });
      hit.addEventListener('click', function () {
        toggle(key);
      });
      hit.addEventListener('keydown', function (ev) {
        if (ev.key === 'Enter' || ev.key === ' ') {
          ev.preventDefault();
          toggle(key);
        }
      });
      svg.appendChild(hit);
    });
    Object.keys(POS).forEach(function (id) {
      var p = POS[id];
      var g = addSvg('g', { 'class': 'tri-node' });
      g.appendChild(addSvg('circle', { cx: p.x, cy: p.y, r: 20 }));
      var t = addSvg('text', { x: p.x, y: p.y });
      t.textContent = id;
      g.appendChild(t);
      svg.appendChild(g);
    });
  }
  function toggle(key) {
    if (active[key]) delete active[key];
    else active[key] = true;
    render();
  }
  function bitCount(v) {
    var c = 0;
    while (v) {
      c += v & 1;
      v >>= 1;
    }
    return c;
  }
  function render() {
    svg.querySelectorAll('.tri-edge').forEach(function (line) {
      line.classList.toggle('on', !!active[line.getAttribute('data-key')]);
    });
    var adj = {};
    var u;
    for (u = 1; u <= 5; ++u) adj[u] = 0;
    PAIRS.forEach(function (pair) {
      if (active[pair[0] + '-' + pair[1]]) {
        adj[pair[0]] |= 1 << (pair[1] - 1);
        adj[pair[1]] |= 1 << (pair[0] - 1);
      }
    });
    rowsEl.textContent = '';
    for (u = 1; u <= 5; ++u) {
      var row = document.createElement('div');
      row.className = 'bs-row';
      var lab = document.createElement('div');
      lab.className = 'bs-label';
      lab.textContent = 'adj[' + u + ']';
      row.appendChild(lab);
      var cells = document.createElement('div');
      cells.className = 'bs-cells';
      for (var j = 1; j <= 5; ++j) {
        var c = document.createElement('span');
        var on = (adj[u] >> (j - 1)) & 1;
        c.className = 'bs-cell' + (on ? ' on' : '');
        c.textContent = on ? '1' : '0';
        cells.appendChild(c);
      }
      row.appendChild(cells);
      rowsEl.appendChild(row);
    }
    var total = 0;
    var a, b, k;
    for (a = 1; a <= 5; ++a) {
      for (b = a + 1; b <= 5; ++b) {
        if ((adj[a] >> (b - 1)) & 1) {
          total += bitCount(adj[a] & adj[b]);
        }
      }
    }
    var tris = [];
    for (a = 1; a <= 3; ++a) {
      for (b = a + 1; b <= 4; ++b) {
        for (k = b + 1; k <= 5; ++k) {
          var e1 = (adj[a] >> (b - 1)) & 1;
          var e2 = (adj[a] >> (k - 1)) & 1;
          var e3 = (adj[b] >> (k - 1)) & 1;
          if (e1 && e2 && e3) tris.push('(' + a + ', ' + b + ', ' + k + ')');
        }
      }
    }
    var triangleCount = total / 3;
    statusEl.textContent = 'Sum of common neighbors over edges = ' + total + ', divided by 3 gives ' + triangleCount + ' triangle(s): ' + (tris.length ? tris.join(', ') : 'none') + '.';
  }
  function reset() {
    active = {};
    DEFAULT.forEach(function (key) {
      active[key] = true;
    });
    render();
  }
  btnReset.addEventListener('click', reset);
  buildSvg();
  reset();
})();
</script>

### CSES - Corner Subgrid Count

Một bài nữa cùng ý tưởng là đếm số hình chữ nhật có 4 góc đen trong lưới $n \times n$ với $n \le 3000$. Thay vì lưu lưới, mỗi hàng lưu thành một `bitset`. Chọn hai hàng $i < j$, một cột được chọn nếu cả hai hàng đều có số 1 ở cột đó. Số cột như vậy là `(row[i] & row[j]).count()`, gọi là `cnt`. Cứ hai cột trong số đó tạo thành một hình chữ nhật nên đóng góp `cnt * (cnt - 1) / 2`. Cộng hết lại là xong:

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 3e3 + 5;

int n;
bitset<N> row[N];

void solve() {
    cin >> n;
    rep(i, 0, n - 1) {
        string s;
        cin >> s;
        rep(j, 0, n - 1) {
            if (s[j] == '1') row[i][j] = 1;
        }
    }

    int res = 0;
    rep(i, 0, n - 1) rep(j, i + 1, n - 1) {
        int cnt = (row[i] & row[j]).count();
        res += cnt * (cnt - 1) / 2;
    }

    cout << res << endl;
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

Độ phức tạp cũng là $O(n^3 / 64)$, bộ nhớ chỉ khoảng $n^2$ bit tức hơn 1 MB cho $n = 3000$. Đáp án lớn nhất cỡ $2 \cdot 10^{13}$ nên `#define int long long` là bắt buộc.

## Ứng dụng 3: Chữa cháy string matching

Bài Codeforces 914F cho xâu $s$ độ dài không quá $10^5$ và $q$ truy vấn: một là đổi ký tự tại vị trí $i$, hai là đếm số lần xâu $y$ xuất hiện trong đoạn $s[l..r]$. Cách chuẩn chắc phải dùng suffix automaton kết hợp chia block các thứ, nhưng bitset cho một lời giải ngắn hơn rất nhiều và vẫn qua được trong 6 giây.

Mở 26 bitset `pos[c]`, bit $i$ bằng 1 nếu $s[i] = c$. Khi sửa ký tự thì chỉ cần `reset` bit cũ và `set` bit mới, mất $O(1)$. Với truy vấn đếm $y$ trong $[l, r]$, vị trí bắt đầu $p$ khớp $y$ khi với mọi $k$ ta có $s[p + k] = y[k]$, tức là bit $p$ của `pos[y[k]] >> k` bằng 1. Giao hết các bitset đó lại thì bit nào còn 1 là vị trí bắt đầu khớp. Cuối cùng chỉ cần đếm các vị trí bắt đầu nằm trong $[l, r - \lvert y \rvert + 1]$.

```cpp
#include <bits/stdc++.h>
#define int long long
#define endl "\n"

using namespace std;

const int N = 1e5 + 5;

string s;
int q;
bitset<N> pos[26];

void solve() {
    cin >> s >> q;
    int n = s.size();
    for (int i = 0; i < n; ++i) pos[s[i] - 'a'].set(i);

    while (q--) {
        int type;
        cin >> type;
        if (type == 1) {
            int p;
            char c;
            cin >> p >> c;
            --p;
            pos[s[p] - 'a'].reset(p);
            s[p] = c;
            pos[c - 'a'].set(p);
        } else {
            int l, r;
            string y;
            cin >> l >> r >> y;
            --l;
            --r;
            int len = y.size();
            if (len > r - l + 1) {
                cout << 0 << endl;
                continue;
            }

            bitset<N> cur;
            cur.set();
            for (int i = 0; i < len; ++i) {
                cur &= pos[y[i] - 'a'] >> i;
            }

            int res = (int)(cur >> l).count() - (int)(cur >> (r - len + 2)).count();
            cout << res << endl;
        }
    }
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

Giải thích nhanh chỗ đếm: `cur >> l` dồn vị trí $l$ về bit 0 nên `.count()` đếm số vị trí khớp từ $l$ trở về sau. Tương tự, `cur >> (r - len + 2)` đếm số vị trí khớp từ $r - len + 2$ trở về sau. Hiệu hai số này là số vị trí khớp trong đoạn cần tìm. Nhớ ép `(int)` trước khi trừ vì `.count()` trả về số không dấu, và nếu $\lvert y \rvert > r - l + 1$ thì phải in 0 luôn.

Độ phức tạp mỗi truy vấn loại 2 là $O(\lvert y \rvert \cdot N / 64)$. Tổng $\lvert y \rvert$ không quá $10^5$ nên tổng thời gian cỡ $10^5 \times 10^5 / 64 \approx 1.56 \cdot 10^8$ thao tác word, chạy trong 6 giây ổn. Cách này nhiều người gọi là brute bitset chữa cháy chứ không phải thuật toán chuẩn, nhưng code ngắn và dễ nhớ.

## Tổng kết

Nhìn chung `bitset<>` hợp nhất với mấy bài mà trạng thái chỉ có đúng hoặc sai: subset sum, đánh dấu visited, tập hợp, đếm giao hai tập, lan truyền trên đồ thị. Khi nào cần đếm số cách, tìm min/max hay truy vấn phức tạp thì bitset không thay thế được DP thường. Với mảng bitset lớn nhớ khai báo toàn cục cho khỏi tràn stack, và nhớ rằng bitset chỉ tăng tốc khoảng 64 lần chứ không đổi bản chất độ phức tạp của thuật toán.

## Bài tập áp dụng

Mấy bài subset sum và DP:

- [CSES - Money Sums](https://cses.fi/problemset/task/1745): bài mẫu ở trên, `dp |= dp << x`.
- [CodeChef - Odd Topic](https://www.codechef.com/AABH2020/problems/ODTPIC): bài medium được nhắc trong blog của Errichto, hướng làm cũng là bitset DP.
- [VNOJ - Lật sỏi](https://oj.vnoi.info/problem/dovui_2024_b): dùng bitset để lấy đoạn và xor trên đoạn, editorial có sẵn trên VNOJ.

Mấy bài đồ thị và ma trận:

- [CSES - Reachable Nodes](https://cses.fi/problemset/task/2138): bài mẫu, chú ý bộ nhớ 512 MB.
- [CSES - Corner Subgrid Count](https://cses.fi/problemset/task/2137): bài mẫu, nhớ dùng `long long`.
- [AtCoder Beginner Contest 258 G - Triangle](https://atcoder.jp/contests/abc258/tasks/abc258_g): bài mẫu.
- [CSES - Reachability Queries](https://cses.fi/problemset/task/2143): đồ thị có chu trình, co SCC rồi chạy bitset trên DAG hoặc xử lý offline.
- [Codeforces 1214G - Feeling Good](https://codeforces.com/problemset/problem/1214/G): bài khó, bảng $2000 \times 2000$ với thao tác lật đoạn, dùng bitset để tìm 4 ô thỏa mãn.

Mấy bài xâu và ứng dụng khác:

- [Codeforces 914F - Substrings in a String](https://codeforces.com/problemset/problem/914/F): bài mẫu ở trên.
- [VNOI Wiki - Sàng nguyên tố](https://wiki.vnoi.info/algo/algebra/prime_sieve): có mục dùng `std::bitset` kết hợp `_Find_next` để làm sàng.
- [SPOJ - LCS0](https://www.spoj.com/problems/LCS0/): LCS với hai xâu độ dài $50000$, thử thách hơn vì `std::bitset` không có phép trừ, muốn làm phải tự viết bitset động.

## Tham khảo

- [VNOI Wiki - Phép toán bit](https://wiki.vnoi.info/algo/basic/bitwise-operators)
- [VNOI Wiki - Sàng nguyên tố (mục bitset)](https://wiki.vnoi.info/algo/algebra/prime_sieve)
- [VNOI Wiki - Fun with Bits](https://wiki.vnoi.info/translate/topcoder/fun-with-bits)
- [cp-algorithms - Bit manipulation](https://cp-algorithms.com/algebra/bit-manipulation.html)
- [cppreference - std::bitset](https://en.cppreference.com/w/cpp/utility/bitset)
- [OI Wiki - bitset](https://en.oi-wiki.org/lang/csl/bitset)
- [Errichto - Bitwise operations 2: popcount & bitsets](https://codeforces.com/blog/entry/73558)
- [Errichto - Bitwise operations 1](https://codeforces.com/blog/entry/73490)
- [Codeforces - Optimising DP using bitset in C++](https://codeforces.com/blog/entry/45576)
- [Codeforces - [Tutorial] Collection of little techniques](https://codeforces.com/blog/entry/100910)
- [Codeforces - Dynamic Bitset Implementation](https://codeforces.com/blog/entry/134687)
- [Codeforces - Longest Common Subsequence using bit operations?](https://codeforces.com/blog/entry/127488)
- [Allison & Dix - A Bit-String Longest-Common-Subsequence Algorithm](https://www.cantab.net/users/mmlist/ll/Publications/1986IPL)
- [AtCoder ABC 258 G - Editorial](https://atcoder.jp/contests/abc258/editorial/4234)
- [GeeksforGeeks - Bitset and its Application in C++](https://www.geeksforgeeks.org/cpp/cpp-bitset-and-its-application/)
