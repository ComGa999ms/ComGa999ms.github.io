---
title: "Number Theory Part 1"
date: 2026-12-28 10:30:00 +0700
categories: [Competitive Programing, Number Theory]
tags: [cp, math, number-theory, prime, sieve]
math: true
image:
  path: /assets/img/posts/number-theory-part-1.png
  alt: Number Theory Part 1
  fit: contain
---

## Định nghĩa

### Ước và số nguyên tố

- **Ước** của số nguyên dương $n$ là số nguyên dương $d$ sao cho $n$ chia hết cho $d$ (hay $n \bmod d = 0$). Chẳng hạn các ước của $12$ là $1, 2, 3, 4, 6, 12$.
- **Số nguyên tố** là số nguyên dương $p > 1$ chỉ có đúng hai ước dương là $1$ và $p$.
- **Hợp số** là số nguyên dương $n > 1$ không phải là số nguyên tố, tức là có ít nhất một ước $d$ khác $1$ và $n$.
- Số $1$ không phải số nguyên tố cũng không phải hợp số. Số $0$ và các số nguyên âm không được coi là số nguyên tố. Số $2$ là số nguyên tố chẵn duy nhất, mọi số nguyên tố còn lại đều là số lẻ.
- **Phân tích thừa số nguyên tố**: mọi số nguyên dương $n > 1$ đều viết được duy nhất dưới dạng
  $$n = p_1^{a_1} \cdot p_2^{a_2} \cdots p_k^{a_k},$$
  trong đó $p_1 < p_2 < \dots < p_k$ là các số nguyên tố và $a_i \ge 1$.
- **Ước nguyên tố** của $n$ là số nguyên tố chia hết $n$.
- **Hai số nguyên tố cùng nhau** nếu ước chung lớn nhất của chúng bằng $1$.
- **Hàm $\pi(n)$** đếm số lượng số nguyên tố không vượt quá $n$. Ví dụ $\pi(10) = 4$ vì có $2, 3, 5, 7$; $\pi(100) = 25$.

### Tính chất quan trọng

Nếu $n > 1$ là hợp số thì $n$ có một ước nguyên tố $p \le \sqrt{n}$.

Thật vậy, gọi $p$ là ước nhỏ nhất lớn hơn $1$ của $n$. Khi đó $p$ phải là số nguyên tố (nếu $p$ có ước nhỏ hơn thì đó cũng là ước của $n$, mâu thuẫn với cách chọn $p$). Ngoài ra $n / p$ cũng là một ước của $n$ và $n / p \ge p$, do đó $p \le \sqrt{n}$.

Từ tính chất này suy ra:

- Để kiểm tra $n$ có phải số nguyên tố hay không, chỉ cần kiểm tra các ước từ $2$ đến $\sqrt{n}$.
- Khi sàng và biết $p$ là số nguyên tố, chỉ cần bắt đầu đánh dấu các bội của $p$ từ $p^2$ trở đi, vì các bội nhỏ hơn $p^2$ đã bị đánh dấu bởi ước nguyên tố nhỏ hơn $p$.

## Kiểm tra một số có phải số nguyên tố hay không

### Duyệt tới $n$

Cách đơn giản nhất là duyệt tất cả các số từ $2$ đến $n - 1$ và kiểm tra $n$ có chia hết cho số nào không. Nếu không có số nào chia hết $n$ thì $n$ là số nguyên tố.

```cpp
bool isPrime(int n) {
    if (n < 2) return false;
    for (int i = 2; i < n; ++i) {
        if (n % i == 0) return false;
    }
    return true;
}
```

- **Thời gian:** $O(n)$ trong trường hợp xấu nhất (khi $n$ là số nguyên tố).
- **Bộ nhớ:** $O(1)$.

### Duyệt tới $\sqrt{n}$

Theo tính chất ở trên, nếu $n$ là hợp số thì nó có ước không vượt quá $\sqrt{n}$. Vì vậy chỉ cần duyệt $i$ từ $2$ đến khi $i^2 > n$.

```cpp
bool isPrime(int n) {
    if (n < 2) return false;
    for (int i = 2; 1LL * i * i <= n; ++i) {
        if (n % i == 0) return false;
    }
    return true;
}
```

Điều kiện viết bằng `1LL * i * i <= n` hoặc `i <= n / i` để tránh tràn số khi $i$ lớn.

- **Thời gian:** $O(\sqrt{n})$.
- **Bộ nhớ:** $O(1)$.

### Nhận xét $6k \pm 1$

Mọi số nguyên tố lớn hơn $3$ đều có dạng $6k - 1$ hoặc $6k + 1$ với $k$ nguyên dương. Thật vậy, các số có dạng $6k, 6k + 2, 6k + 3, 6k + 4$ lần lượt chia hết cho $2$, $2$, $3$, $2$.

Nhờ nhận xét này, sau khi xử lý riêng $2$ và $3$, ta chỉ cần kiểm tra $n$ có chia hết cho các số $5, 7, 11, 13, 17, 19, \dots$ hay không, tức là mỗi vòng lặp tăng $6$ và kiểm tra hai giá trị $i$ và $i + 2$:

```cpp
bool isPrime(int n) {
    if (n < 2) return false;
    if (n == 2 || n == 3) return true;
    if (n % 2 == 0 || n % 3 == 0) return false;

    for (int i = 5; 1LL * i * i <= n; i += 6) {
        if (n % i == 0 || n % (i + 2) == 0) return false;
    }
    return true;
}
```

- **Thời gian:** $O(\sqrt{n})$, nhưng số phép chia chỉ khoảng $\sqrt{n} / 3$ thay vì $\sqrt{n}$, nên nhanh hơn khoảng 3 lần so với cách duyệt mọi số.
- **Bộ nhớ:** $O(1)$.

Đây là cách thường được dùng trong lập trình thi đấu khi chỉ cần kiểm tra một vài số có giá trị không quá lớn. Với các số 64-bit, duyệt tới $\sqrt{n}$ vẫn quá chậm; khi đó cần dùng kiểm tra nguyên tố xác suất như Miller–Rabin.

## Sinh số nguyên tố ngây thơ

Nếu cần liệt kê tất cả số nguyên tố không vượt quá $n$, cách đơn giản là duyệt từng số $i$ từ $2$ đến $n$ và kiểm tra nguyên tố bằng cách duyệt tới $\sqrt{i}$:

```cpp
bool isPrime(int n) {
    if (n < 2) return false;
    for (int i = 2; 1LL * i * i <= n; ++i) {
        if (n % i == 0) return false;
    }
    return true;
}

vector<int> primes;
for (int i = 2; i <= n; ++i) {
    if (isPrime(i)) primes.push_back(i);
}
```

- **Thời gian:** $\sum_{i=2}^{n} O(\sqrt{i}) = O(n\sqrt{n})$. Cách này kiểm tra lại rất nhiều ước mà các số trước đó đã biết, nên chậm khi $n$ lớn.
- **Bộ nhớ:** $O(1)$ nếu chỉ kiểm tra và in ra; $O(\pi(n)) = O(n)$ nếu lưu danh sách số nguyên tố.

## Sàng Eratosthenes cơ bản

Thay vì kiểm tra từng số một cách độc lập, sàng Eratosthenes dùng một mảng đánh dấu cho biết mỗi số còn là ứng viên nguyên tố hay không. Ban đầu mọi số từ $2$ đến $n$ đều được coi là nguyên tố. Duyệt $i$ từ $2$ đến $\sqrt{n}$: nếu $i$ vẫn chưa bị đánh dấu thì $i$ là số nguyên tố, ta đánh dấu tất cả bội của $i$ bắt đầu từ $i^2$ là hợp số.

```cpp
vector<bool> sieve(int n) {
    vector<bool> isPrime(n + 1, true);
    if (n >= 0) isPrime[0] = false;
    if (n >= 1) isPrime[1] = false;

    for (int i = 2; 1LL * i * i <= n; ++i) {
        if (isPrime[i]) {
            for (long long j = 1LL * i * i; j <= n; j += i) {
                isPrime[j] = false;
            }
        }
    }
    return isPrime;
}
```

- **Thời gian:** $O(n \log \log n)$. Số lần đánh dấu xấp xỉ $\sum_{p \le n} n/p = O(n \log \log n)$.
- **Bộ nhớ:** $O(n)$ bit nếu dùng `vector<bool>` (khoảng $n / 8$ byte); nếu dùng `bool` hoặc `char` thường thì tốn $O(n)$ byte.

Chỉ cần duyệt $i$ tới $\sqrt{n}$ khi đánh dấu, vì mọi hợp số đều có ước nguyên tố không vượt quá $\sqrt{n}$. Sau khi sàng xong, để liệt kê hoặc đếm số nguyên tố ta duyệt qua mảng $2 \dots n$.

Ví dụ tương tác bên dưới mô phỏng sàng Eratosthenes với các số từ $2$ đến $60$:

<div class="nt-demo" id="nt-sieve">
  <div class="nt-head">Sieve of Eratosthenes</div>
  <p class="nt-desc">Numbers 2..60. Press Next step to move one action at a time, or Auto run to watch each prime and its multiples light up one by one. Numbers left unmarked at the end are primes.</p>
  <div class="nt-grid" id="sie-grid"></div>
  <div class="nt-legend">
    <span><i class="nt-dot gray"></i>candidate</span>
    <span><i class="nt-dot orange"></i>current prime</span>
    <span><i class="nt-dot red"></i>newly marked in this step</span>
    <span><i class="nt-dot muted"></i>composite</span>
    <span><i class="nt-dot blue"></i>prime at the end</span>
  </div>
  <div class="nt-tools">
    <button type="button" class="nt-btn primary" id="sie-next">Next step</button>
    <button type="button" class="nt-btn" id="sie-auto">Auto run</button>
    <button type="button" class="nt-btn" id="sie-reset">Reset</button>
  </div>
  <div class="nt-status" id="sie-status"></div>
</div>

<style>
.nt-demo {
  --nt-blue: #2f7df6;
  --nt-blue-soft: rgba(47, 125, 246, .13);
  --nt-blue-line: rgba(47, 125, 246, .45);
  --nt-orange: #d97706;
  --nt-orange-soft: rgba(245, 158, 11, .16);
  --nt-orange-line: rgba(245, 158, 11, .5);
  --nt-green: #16a34a;
  --nt-green-soft: rgba(34, 197, 94, .15);
  --nt-green-line: rgba(34, 197, 94, .45);
  --nt-red: #dc2626;
  --nt-red-soft: rgba(239, 68, 68, .14);
  --nt-red-line: rgba(239, 68, 68, .45);
  --nt-muted: var(--text-muted-color, #777);
  --nt-border: rgba(127, 127, 127, .28);
  --nt-mono: ui-monospace, SFMono-Regular, Menlo, Consolas, "Liberation Mono", monospace;
  margin: 1.6rem 0 2rem;
  padding: .95rem 1rem 1rem;
  border: 1px solid var(--nt-border);
  border-radius: 12px;
  background: var(--card-bg, #fff);
  color: var(--text-color, #222);
  box-shadow: 0 8px 24px rgba(15, 23, 42, .06);
}
html[data-mode='dark'] .nt-demo {
  --nt-blue: #62a4ff;
  --nt-blue-soft: rgba(98, 164, 255, .16);
  --nt-blue-line: rgba(98, 164, 255, .5);
  --nt-orange: #fbbf24;
  --nt-orange-soft: rgba(251, 191, 36, .14);
  --nt-orange-line: rgba(251, 191, 36, .5);
  --nt-green: #4ade80;
  --nt-green-soft: rgba(74, 222, 128, .14);
  --nt-green-line: rgba(74, 222, 128, .45);
  --nt-red: #f87171;
  --nt-red-soft: rgba(248, 113, 113, .14);
  --nt-red-line: rgba(248, 113, 113, .45);
  box-shadow: 0 8px 24px rgba(0, 0, 0, .25);
}
@media (prefers-color-scheme: dark) {
  html:not([data-mode]) .nt-demo {
    --nt-blue: #62a4ff;
    --nt-blue-soft: rgba(98, 164, 255, .16);
    --nt-blue-line: rgba(98, 164, 255, .5);
    --nt-orange: #fbbf24;
    --nt-orange-soft: rgba(251, 191, 36, .14);
    --nt-orange-line: rgba(251, 191, 36, .5);
    --nt-green: #4ade80;
    --nt-green-soft: rgba(74, 222, 128, .14);
    --nt-green-line: rgba(74, 222, 128, .45);
    --nt-red: #f87171;
    --nt-red-soft: rgba(248, 113, 113, .14);
    --nt-red-line: rgba(248, 113, 113, .45);
    box-shadow: 0 8px 24px rgba(0, 0, 0, .25);
  }
}
.nt-head {
  font-weight: 700;
  font-size: .98rem;
  margin-bottom: .35rem;
  display: flex;
  align-items: center;
  gap: .5rem;
}
.nt-head::before {
  content: '';
  width: .55rem;
  height: .55rem;
  border-radius: 2px;
  background: var(--nt-blue);
  display: inline-block;
  flex: 0 0 auto;
}
.nt-desc {
  font-size: .86rem;
  color: var(--nt-muted);
  margin: 0 0 .75rem;
  line-height: 1.55;
}
.nt-tools {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: .5rem;
  margin-top: .8rem;
}
.nt-btn {
  appearance: none;
  border: 1px solid var(--nt-border);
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
.nt-btn:hover {
  border-color: var(--nt-blue);
  color: var(--nt-blue);
}
.nt-btn:active {
  transform: translateY(1px);
}
.nt-btn.primary {
  background: var(--nt-blue);
  border-color: var(--nt-blue);
  color: #fff;
}
.nt-btn.primary:hover {
  color: #fff;
  filter: brightness(1.06);
}
.nt-btn:disabled {
  opacity: .45;
  cursor: default;
  pointer-events: none;
}
.nt-btn:focus-visible {
  outline: 2px solid var(--nt-blue);
  outline-offset: 2px;
}
.nt-status {
  font-size: .84rem;
  color: var(--nt-muted);
  margin-top: .65rem;
  line-height: 1.55;
  min-height: 1.3rem;
}
.nt-legend {
  display: flex;
  flex-wrap: wrap;
  gap: .35rem .9rem;
  margin-top: .65rem;
  font-size: .76rem;
  color: var(--nt-muted);
}
.nt-legend span {
  display: inline-flex;
  align-items: center;
  gap: .32rem;
}
.nt-dot {
  width: .62rem;
  height: .62rem;
  border-radius: 50%;
  display: inline-block;
  flex: 0 0 auto;
}
.nt-dot.blue { background: var(--nt-blue); }
.nt-dot.orange { background: var(--nt-orange); }
.nt-dot.green { background: var(--nt-green); }
.nt-dot.red { background: var(--nt-red); }
.nt-dot.gray { background: rgba(127, 127, 127, .45); }
.nt-dot.muted { background: rgba(127, 127, 127, .25); }
.nt-grid {
  display: grid;
  grid-template-columns: repeat(10, minmax(0, 1fr));
  gap: .28rem;
  max-width: 560px;
  margin-bottom: .35rem;
}
.nt-cell {
  height: 32px;
  box-sizing: border-box;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 7px;
  font-family: var(--nt-mono);
  font-size: .76rem;
  font-weight: 600;
  background: rgba(127, 127, 127, .1);
  color: var(--text-color, #222);
  border: 1px solid transparent;
  user-select: none;
  transition: background-color .2s, color .2s, border-color .2s, opacity .2s;
}
.nt-cell.candidate {
  color: var(--text-color, #222);
}
.nt-cell.current {
  background: var(--nt-orange-soft);
  color: var(--nt-orange);
  border-color: var(--nt-orange-line);
}
.nt-cell.newmark {
  background: var(--nt-red-soft);
  color: var(--nt-red);
  border-color: var(--nt-red-line);
  text-decoration: line-through;
}
.nt-cell.marked {
  background: rgba(127, 127, 127, .08);
  color: var(--nt-muted);
  opacity: .62;
  text-decoration: line-through;
}
.nt-cell.prime {
  background: var(--nt-blue-soft);
  color: var(--nt-blue);
  border-color: var(--nt-blue-line);
}
.nt-layout {
  display: flex;
  flex-wrap: wrap;
  gap: .9rem;
  align-items: flex-start;
}
.nt-linear-grid {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: .3rem;
  flex: 1 1 300px;
  max-width: 350px;
}
.nt-lin-cell {
  border: 1px solid var(--nt-border);
  border-radius: 8px;
  padding: .25rem .2rem .22rem;
  text-align: center;
  font-family: var(--nt-mono);
  background: rgba(127, 127, 127, .06);
  min-height: 44px;
  box-sizing: border-box;
  transition: background-color .2s, border-color .2s;
}
.nt-lin-cell .num {
  display: block;
  font-size: .8rem;
  font-weight: 700;
  color: var(--text-color, #222);
}
.nt-lin-cell .lpf {
  display: block;
  font-size: .64rem;
  color: var(--nt-muted);
  margin-top: .1rem;
}
.nt-lin-cell.prime {
  background: var(--nt-blue-soft);
  border-color: var(--nt-blue-line);
}
.nt-lin-cell.prime .num {
  color: var(--nt-blue);
}
.nt-lin-cell.updated {
  background: var(--nt-green-soft);
  border-color: var(--nt-green-line);
}
.nt-lin-cell.updated .lpf {
  color: var(--nt-green);
  font-weight: 700;
}
.nt-lin-cell.current {
  border-color: var(--nt-orange);
  box-shadow: 0 0 0 2px var(--nt-orange-line);
}
.nt-lin-cell.current .num {
  color: var(--nt-orange);
}
.nt-side {
  flex: 1 1 230px;
  min-width: 200px;
}
.nt-small-label {
  font-size: .74rem;
  font-family: var(--nt-mono);
  color: var(--nt-muted);
  margin-bottom: .3rem;
}
.nt-chip-row {
  display: flex;
  flex-wrap: wrap;
  gap: .3rem;
  margin-bottom: .7rem;
  min-height: 1.6rem;
}
.nt-chip {
  font-family: var(--nt-mono);
  font-size: .75rem;
  font-weight: 600;
  padding: .1rem .48rem;
  border-radius: 999px;
  border: 1px solid var(--nt-border);
  color: var(--nt-muted);
  background: rgba(127, 127, 127, .07);
}
.nt-chip.prime {
  border-color: var(--nt-blue-line);
  color: var(--nt-blue);
  background: var(--nt-blue-soft);
}
.nt-chip.updated {
  border-color: var(--nt-green-line);
  color: var(--nt-green);
  background: var(--nt-green-soft);
}
.nt-empty {
  font-family: var(--nt-mono);
  font-size: .75rem;
  color: var(--nt-muted);
}
.nt-seg-info {
  margin-bottom: .7rem;
}
.nt-seg-range {
  font-size: .82rem;
  color: var(--nt-muted);
  line-height: 1.5;
  margin-bottom: .35rem;
}
.nt-seg-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
  gap: .65rem;
}
.nt-segment {
  border: 1px solid var(--nt-border);
  border-radius: 10px;
  padding: .5rem .55rem .55rem;
  background: rgba(127, 127, 127, .04);
  transition: border-color .2s, background-color .2s;
}
.nt-segment.processed {
  background: rgba(127, 127, 127, .02);
  border-color: var(--nt-blue-line);
}
.nt-seg-title {
  font-family: var(--nt-mono);
  font-size: .71rem;
  font-weight: 700;
  color: var(--nt-muted);
  margin-bottom: .4rem;
  text-align: center;
}
.nt-segment.processed .nt-seg-title {
  color: var(--nt-blue);
}
.nt-seg-grid {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: .18rem;
}
.nt-seg-cell {
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 5px;
  font-family: var(--nt-mono);
  font-size: .65rem;
  font-weight: 600;
  background: rgba(127, 127, 127, .07);
  color: var(--nt-muted);
  border: 1px solid transparent;
  transition: background-color .2s, color .2s, border-color .2s;
}
.nt-seg-cell.prime {
  background: var(--nt-blue-soft);
  color: var(--nt-blue);
  border-color: var(--nt-blue-line);
}
.nt-seg-cell.composite {
  background: rgba(127, 127, 127, .07);
  color: var(--nt-muted);
  opacity: .55;
  text-decoration: line-through;
}
@media (max-width: 575px) {
  .nt-demo {
    padding: .8rem .7rem .85rem;
  }
  .nt-grid {
    gap: .18rem;
  }
  .nt-cell {
    height: 27px;
    font-size: .65rem;
  }
  .nt-linear-grid {
    gap: .22rem;
  }
  .nt-lin-cell {
    min-height: 40px;
  }
  .nt-seg-cell {
    height: 21px;
    font-size: .6rem;
  }
}
</style>

<script>
(function () {
  var root = document.getElementById('nt-sieve');
  if (!root) return;
  var N = 60;
  var grid = document.getElementById('sie-grid');
  var statusEl = document.getElementById('sie-status');
  var btnStep = document.getElementById('sie-next');
  var btnAuto = document.getElementById('sie-auto');
  var btnReset = document.getElementById('sie-reset');
  var frames = [];
  var idx = 0;
  var timer = null;

  function buildFrames() {
    var out = [];
    var marked = new Array(N + 1).fill(false);
    function snap(obj) {
      out.push({
        marked: marked.slice(),
        current: obj.current || 0,
        newMark: obj.newMark || 0,
        final: !!obj.final,
        msg: obj.msg
      });
    }
    snap({ msg: 'Initial state. Numbers 2..60 are candidates. Press Next step to move one action at a time, or Auto run to watch slowly.' });
    for (var i = 2; i * i <= N; ++i) {
      if (!marked[i]) {
        snap({
          current: i,
          msg: 'p = ' + i + ' is prime. Next, cross out multiples of ' + i + ' starting at p² = ' + (i * i) + '.'
        });
        for (var j = i * i; j <= N; j += i) {
          if (!marked[j]) {
            marked[j] = true;
            snap({
              current: i,
              newMark: j,
              msg: 'Mark ' + j + ' = ' + i + ' × ' + (j / i) + ' as composite.'
            });
          }
        }
      }
    }
    var primes = [];
    for (var x = 2; x <= N; ++x) {
      if (!marked[x]) primes.push(x);
    }
    snap({
      final: true,
      msg: 'Done. Primes up to ' + N + ': ' + primes.join(', ') + ' (' + primes.length + ' primes).'
    });
    return out;
  }

  function renderFrame(f) {
    grid.textContent = '';
    for (var x = 2; x <= N; ++x) {
      var cell = document.createElement('div');
      var cls = 'nt-cell';
      if (f.final) {
        cls += f.marked[x] ? ' marked' : ' prime';
      } else if (x === f.current) {
        cls += ' current';
      } else if (x === f.newMark) {
        cls += ' newmark';
      } else if (f.marked[x]) {
        cls += ' marked';
      } else {
        cls += ' candidate';
      }
      cell.className = cls;
      cell.textContent = String(x);
      grid.appendChild(cell);
    }
    statusEl.textContent = f.msg;
    var last = idx >= frames.length - 1;
    btnStep.disabled = last;
    btnStep.textContent = last ? 'All done' : 'Next step';
    btnAuto.disabled = last;
  }

  function stopAuto() {
    if (timer) {
      clearInterval(timer);
      timer = null;
    }
    btnAuto.textContent = 'Auto run';
  }

  function step() {
    if (idx >= frames.length - 1) return;
    ++idx;
    renderFrame(frames[idx]);
    if (idx >= frames.length - 1) stopAuto();
  }

  function reset() {
    stopAuto();
    frames = buildFrames();
    idx = 0;
    btnAuto.disabled = false;
    btnAuto.textContent = 'Auto run';
    renderFrame(frames[0]);
  }

  btnStep.addEventListener('click', function () {
    stopAuto();
    step();
  });
  btnAuto.addEventListener('click', function () {
    if (timer) {
      stopAuto();
      return;
    }
    if (idx >= frames.length - 1) return;
    btnAuto.textContent = 'Stop';
    timer = setInterval(function () {
      step();
      if (idx >= frames.length - 1 && timer) {
        clearInterval(timer);
        timer = null;
        btnAuto.textContent = 'Auto run';
      }
    }, 300);
  });
  btnReset.addEventListener('click', reset);
  reset();
})();
</script>
## Các biến thể sàng tối ưu

### Sàng chỉ lưu số lẻ

Số $2$ là số nguyên tố chẵn duy nhất, mọi số chẵn lớn hơn $2$ đều là hợp số. Vì vậy có thể xử lý riêng số $2$ và chỉ lưu thông tin của các số lẻ. Quy ước `isPrime[i]` biểu diễn số $2i + 1$:

- `isPrime[0]` biểu diễn số $1$, luôn bằng `false`.
- `isPrime[1]` biểu diễn số $3$, `isPrime[2]` biểu diễn số $5$, ...
- Khi đánh dấu bội của số nguyên tố lẻ $p$, các bội cần xét là $p^2, p^2 + 2p, p^2 + 4p, \dots$ (nhảy từng $2p$ để luôn là số lẻ) và được lưu ở chỉ số $j / 2$.

```cpp
vector<bool> sieveOdd(int n) {
    // isPrime[i] <=> so 2*i + 1 la so nguyen to
    vector<bool> isPrime(n / 2 + 1, true);
    isPrime[0] = false;  // 1 khong phai so nguyen to

    for (int i = 1; 1LL * (2 * i + 1) * (2 * i + 1) <= n; ++i) {
        int p = 2 * i + 1;
        if (isPrime[i]) {
            for (long long j = 1LL * p * p; j <= n; j += 2LL * p) {
                isPrime[j / 2] = false;
            }
        }
    }
    return isPrime;
}

bool isPrimeNumber(int x, const vector<bool>& isPrime) {
    if (x == 2) return true;
    if (x < 2 || x % 2 == 0) return false;
    return isPrime[x / 2];
}
```

- **Thời gian:** $O(n \log \log n)$, số thao tác đánh dấu giảm khoảng một nửa so với sàng thường.
- **Bộ nhớ:** $O(n)$ bit với `vector<bool>` (khoảng $n / 2$ bit, tức $n / 16$ byte); nếu dùng mảng `bool` thường thì khoảng $n / 2$ byte.

### Sàng tuyến tính (Linear sieve / Euler sieve)

Sàng Eratosthenes có thể đánh dấu cùng một hợp số nhiều lần (ví dụ $12$ bị đánh dấu bởi cả $2$ và $3$). Sàng tuyến tính khắc phục điều này bằng cách đảm bảo mỗi hợp số được gán đúng một lần, nhờ lưu `lp[i]` là **ước nguyên tố nhỏ nhất** của $i$.

Ý tưởng:

- Nếu `lp[i] == 0` thì $i$ chưa bị đánh dấu, tức $i$ là số nguyên tố: đặt `lp[i] = i` và thêm $i$ vào danh sách `primes`.
- Duyệt các số nguyên tố $p$ trong `primes` theo thứ tự tăng dần. Nếu $p > lp[i]$ hoặc $i \cdot p > n$ thì dừng. Ngược lại đặt `lp[i * p] = p`.

```cpp
vector<int> lp(n + 1, 0);
vector<int> primes;

for (int i = 2; i <= n; ++i) {
    if (lp[i] == 0) {
        lp[i] = i;
        primes.push_back(i);
    }

    for (int p : primes) {
        if (p > lp[i] || 1LL * i * p > n) break;
        lp[i * p] = p;
    }
}
```

Điều kiện `p > lp[i]` đảm bảo mỗi hợp số $x$ chỉ được sinh ra từ một cặp duy nhất $(i, p)$ với $p$ là ước nguyên tố nhỏ nhất của $x$, nên số lần gán `lp[...]` trên toàn bộ vòng lặp là $O(n)$.

- **Thời gian:** $O(n)$.
- **Bộ nhớ:** $O(n)$ cho mảng `lp` (mỗi phần tử là `int`) và $O(\pi(n)) = O(n)$ cho danh sách `primes`.
- **Ứng dụng:** ngoài việc kiểm tra nguyên tố trong $O(1)$, mảng `lp` còn giúp phân tích thừa số nguyên tố trong $O(\log n)$ và cài đặt các hàm nhân tính.

Ví dụ tương tác bên dưới chạy sàng tuyến tính với $n = 20$:

<div class="nt-demo" id="nt-linear">
  <div class="nt-head">Linear sieve (Euler sieve)</div>
  <p class="nt-desc">Press Next step to iterate i = 2..20. lp[x] is the smallest prime factor of x. Every composite is assigned exactly once inside the inner loop, so the total work is O(n).</p>
  <div class="nt-layout">
    <div class="nt-linear-grid" id="lin-grid"></div>
    <div class="nt-side">
      <div class="nt-small-label">Primes list</div>
      <div class="nt-chip-row" id="lin-primes"></div>
      <div class="nt-small-label">Inner loop updates</div>
      <div class="nt-chip-row" id="lin-updates"></div>
    </div>
  </div>
  <div class="nt-legend">
    <span><i class="nt-dot orange"></i>current i</span>
    <span><i class="nt-dot blue"></i>prime (lp[i] = i)</span>
    <span><i class="nt-dot green"></i>new lp assignment in this step</span>
  </div>
  <div class="nt-tools">
    <button type="button" class="nt-btn primary" id="lin-next">Next step</button>
    <button type="button" class="nt-btn" id="lin-auto">Auto run</button>
    <button type="button" class="nt-btn" id="lin-reset">Reset</button>
  </div>
  <div class="nt-status" id="lin-status"></div>
</div>

<script>
(function () {
  var root = document.getElementById('nt-linear');
  if (!root) return;
  var N = 20;
  var grid = document.getElementById('lin-grid');
  var primesEl = document.getElementById('lin-primes');
  var updatesEl = document.getElementById('lin-updates');
  var statusEl = document.getElementById('lin-status');
  var btnStep = document.getElementById('lin-next');
  var btnAuto = document.getElementById('lin-auto');
  var btnReset = document.getElementById('lin-reset');
  var frames = [];
  var idx = 0;
  var timer = null;

  function buildFrames() {
    var out = [];
    var lp = new Array(N + 1).fill(0);
    var primes = [];
    function snap(obj) {
      out.push({
        i: obj.i || 0,
        lp: lp.slice(),
        primes: primes.slice(),
        updates: (obj.updates || []).slice(),
        msg: obj.msg
      });
    }
    snap({ msg: 'Initial state. lp[2..20] = 0. Press Next step to start with i = 2.' });
    for (var i = 2; i <= N; ++i) {
      var msg = 'i = ' + i + ': ';
      if (lp[i] === 0) {
        lp[i] = i;
        primes.push(i);
        msg += 'lp[' + i + '] = ' + i + ' (prime), push ' + i + ' to primes. ';
      } else {
        msg += 'lp[' + i + '] = ' + lp[i] + ' (composite). ';
      }
      var updates = [];
      for (var k = 0; k < primes.length; ++k) {
        var p = primes[k];
        if (p > lp[i] || i * p > N) break;
        lp[i * p] = p;
        updates.push([i * p, p]);
      }
      if (updates.length) {
        msg += 'Inner loop: ' + updates.map(function (u) {
          return 'lp[' + u[0] + '] = ' + u[1];
        }).join(', ') + '.';
      } else {
        msg += 'Inner loop makes no updates.';
      }
      snap({ i: i, updates: updates, msg: msg });
    }
    snap({ i: 0, msg: 'Done. lp[x] is the smallest prime factor for every x = 2..20; the primes list has ' + primes.length + ' primes.' });
    return out;
  }

  function renderFrame(f) {
    grid.textContent = '';
    var updated = {};
    f.updates.forEach(function (u) { updated[u[0]] = u[1]; });
    for (var x = 2; x <= N; ++x) {
      var cell = document.createElement('div');
      var cls = 'nt-lin-cell';
      if (f.lp[x] > 0 && f.lp[x] === x) cls += ' prime';
      if (updated[x]) cls += ' updated';
      if (f.i === x) cls += ' current';
      cell.className = cls;
      var num = document.createElement('span');
      num.className = 'num';
      num.textContent = String(x);
      cell.appendChild(num);
      var lpf = document.createElement('span');
      lpf.className = 'lpf';
      lpf.textContent = f.lp[x] ? 'lp=' + f.lp[x] : 'lp=-';
      cell.appendChild(lpf);
      grid.appendChild(cell);
    }

    primesEl.textContent = '';
    if (!f.primes.length) {
      var empty1 = document.createElement('span');
      empty1.className = 'nt-empty';
      empty1.textContent = 'empty';
      primesEl.appendChild(empty1);
    } else {
      f.primes.forEach(function (p) {
        var chip = document.createElement('span');
        chip.className = 'nt-chip prime';
        chip.textContent = String(p);
        primesEl.appendChild(chip);
      });
    }

    updatesEl.textContent = '';
    if (!f.updates.length) {
      var empty2 = document.createElement('span');
      empty2.className = 'nt-empty';
      empty2.textContent = 'no updates';
      updatesEl.appendChild(empty2);
    } else {
      f.updates.forEach(function (u) {
        var chip = document.createElement('span');
        chip.className = 'nt-chip updated';
        chip.textContent = 'lp[' + u[0] + '] = ' + u[1];
        updatesEl.appendChild(chip);
      });
    }

    statusEl.textContent = f.msg;
    var last = idx >= frames.length - 1;
    btnStep.disabled = last;
    btnStep.textContent = last ? 'All done' : 'Next step';
    btnAuto.disabled = last;
  }

  function stopAuto() {
    if (timer) {
      clearInterval(timer);
      timer = null;
    }
    btnAuto.textContent = 'Auto run';
  }
  function step() {
    if (idx >= frames.length - 1) return;
    ++idx;
    renderFrame(frames[idx]);
    if (idx >= frames.length - 1) stopAuto();
  }
  function reset() {
    stopAuto();
    frames = buildFrames();
    idx = 0;
    btnAuto.disabled = false;
    renderFrame(frames[0]);
  }

  btnStep.addEventListener('click', function () {
    stopAuto();
    step();
  });
  btnAuto.addEventListener('click', function () {
    if (timer) {
      stopAuto();
      return;
    }
    if (idx >= frames.length - 1) return;
    btnAuto.textContent = 'Stop';
    timer = setInterval(function () {
      step();
      if (idx >= frames.length - 1 && timer) {
        clearInterval(timer);
        timer = null;
        btnAuto.textContent = 'Auto run';
      }
    }, 600);
  });
  btnReset.addEventListener('click', reset);
  reset();
})();
</script>

### Sàng ước số (Divisor sieve)

Sàng cũng có thể dùng để tính số lượng ước của mọi số từ $1$ đến $n$. Với mỗi $i$ từ $1$ đến $n$, ta duyệt các bội của $i$ và tăng biến đếm của bội đó lên $1$:

```cpp
vector<int> divCount(n + 1, 0);
for (int i = 1; i <= n; ++i) {
    for (int j = i; j <= n; j += i) {
        ++divCount[j];
    }
}
```

- **Thời gian:** $O(n \log n)$ vì tổng số lần lặp là $\sum_{i=1}^{n} \lfloor n / i \rfloor = O(n \log n)$.
- **Bộ nhớ:** $O(n)$.
- Có thể thay `++divCount[j]` bằng `divCount[j] += i` để tính tổng các ước của mỗi số; hoặc lưu danh sách ước nhưng khi đó bộ nhớ tăng lên $O(n \log n)$.

### Sàng bằng bitset

Bài [Bitsets]({% post_url 2026-12-26-bitsets %}) đã trình bày chi tiết về `std::bitset`. Với sàng nguyên tố, ta có thể thay mảng `bool` bằng `bitset<MAXN>` để giảm bộ nhớ:

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 1e7 + 5;
bitset<MAXN> isPrime;

void sieveBitset(int n) {
    isPrime.set();
    isPrime[0] = isPrime[1] = 0;

    for (int i = 2; 1LL * i * i <= n; ++i) {
        if (isPrime[i]) {
            for (long long j = 1LL * i * i; j <= n; j += i) {
                isPrime[j] = 0;
            }
        }
    }
}

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    sieveBitset(n);

    for (int x = isPrime._Find_first(); x <= n; x = isPrime._Find_next(x)) {
        cout << x << ' ';
    }
    return 0;
}
```

- **Thời gian:** $O(n \log \log n)$. Bản chất là vẫn gán từng bit một như sàng thường nên không có thêm bước tăng tốc theo word; ưu điểm chính là bộ nhớ nhỏ và duyệt bit 1 nhanh bằng `_Find_first` / `_Find_next`.
- **Bộ nhớ:** $O(n)$ bit, tức $O(n / 8)$ byte. Với $n = 10^7$ chỉ tốn khoảng $1.25$ MB. `MAXN` phải là hằng số lúc biên dịch và nên khai báo `isPrime` toàn cục.
- Lưu ý `isPrime.set()` bật toàn bộ `MAXN` bit nên các bit lớn hơn $n$ vẫn bằng $1$; khi đếm hoặc duyệt chỉ xét tới $n$. Có thể kết hợp sàng chỉ lưu số lẻ để giảm bộ nhớ còn khoảng $n / 16$ byte.

## Sàng trên đoạn (Segmented sieve)

Sàng Eratosthenes thông thường cần mảng kích thước $O(n)$, nên không thể dùng khi $n$ lên tới $10^9$ hoặc $10^{12}$. Tuy nhiên, nếu chỉ cần tìm số nguyên tố trong một đoạn $[L, R]$ có độ dài $R - L + 1$ nhỏ (cỡ $10^5 \dots 10^6$), ta có thể dùng **sàng trên đoạn** (giả sử $1 \le L \le R$):

1. Dùng sàng thường để tìm tất cả số nguyên tố không vượt quá $\sqrt{R}$. Gọi chúng là các **số nguyên tố cơ sở**; số lượng chỉ cỡ $O(\sqrt{R} / \log R)$, rất nhỏ so với $R$.
2. Chia đoạn $[L, R]$ thành các khối nhỏ $[l, r]$ có độ dài không quá $B$. Với mỗi khối, tạo mảng `isPrime` kích thước $r - l + 1$ toàn `true`.
3. Với mỗi số nguyên tố cơ sở $p$, đánh dấu các bội của $p$ trong khối: bắt đầu từ
   $$\max(p^2, \lceil l / p \rceil \cdot p)$$
   rồi tăng dần $p$. Lấy $\max$ với $p^2$ để không đánh dấu nhầm chính số $p$ nếu $p$ nằm trong khối.
4. Nếu $L = 1$, đặt phần tử ứng với số $1$ bằng `false`. Các số còn `true` trong khối là số nguyên tố.

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<long long> segmentedSieve(long long L, long long R) {
    long long limit = sqrtl((long double)R);
    while ((limit + 1) * (limit + 1) <= R) ++limit;
    while (limit * limit > R) --limit;
    int lim = (int)limit;

    // Sang co so de tim cac so nguyen to <= sqrt(R)
    vector<bool> base(lim + 1, true);
    if (lim >= 0) base[0] = false;
    if (lim >= 1) base[1] = false;
    for (int i = 2; 1LL * i * i <= lim; ++i) {
        if (base[i]) {
            for (long long j = 1LL * i * i; j <= lim; j += i) {
                base[j] = false;
            }
        }
    }

    vector<int> basePrimes;
    for (int i = 2; i <= lim; ++i) {
        if (base[i]) basePrimes.push_back(i);
    }

    vector<long long> primes;
    const long long BLOCK = 1e6;  // do lon moi khoi

    for (long long l = L; l <= R; l += BLOCK) {
        long long r = min(R, l + BLOCK - 1);
        vector<bool> isPrime(r - l + 1, true);

        for (int p : basePrimes) {
            if (1LL * p * p > r) break;
            long long start = max(1LL * p * p, (l + p - 1) / p * p);
            for (long long j = start; j <= r; j += p) {
                isPrime[j - l] = false;
            }
        }

        if (l == 1) isPrime[0] = false;

        for (long long x = l; x <= r; ++x) {
            if (isPrime[x - l]) primes.push_back(x);
        }
    }

    return primes;
}
```

Các điểm cần chú ý khi cài đặt:

- Dùng `long long` cho $L, R$ và các bội để tránh tràn số khi $R$ lớn.
- Hàm `sqrtl` có thể cho sai số làm tròn; hai vòng `while` chỉnh lại `limit` cho chắc chắn `limit * limit <= R < (limit + 1) * (limit + 1)`.
- Chỉ nên xét $p$ tới khi $p^2 \le r$; nếu $p^2 > r$ thì bội nhỏ nhất cần đánh dấu là $p^2$ đã vượt khỏi khối.
- Nếu có nhiều truy vấn trên cùng khoảng giá trị lớn nhất, có thể sàng cơ sở một lần tới $\sqrt{R_{\max}}$ rồi tái sử dụng cho mọi truy vấn.

- **Thời gian:** $O(\sqrt{R} \log \log \sqrt{R})$ để sàng cơ sở và $O((R - L + 1) \log \log R)$ để đánh dấu toàn bộ đoạn. Với $R \approx 10^{12}$ và độ dài đoạn $10^6$, chi phí rất nhỏ.
- **Bộ nhớ:** $O(\sqrt{R})$ cho sàng cơ sở cộng thêm $O(B)$ cho mỗi khối đang xử lý (nếu không xử lý theo khối thì là $O(R - L + 1)$). Tổng quát là $O(\sqrt{R} + B)$.

Ví dụ tương tác bên dưới chia đoạn $[100, 199]$ thành 4 khối, mỗi khối 25 số:

<div class="nt-demo" id="nt-segmented">
  <div class="nt-head">Segmented sieve</div>
  <p class="nt-desc">Find primes in [L, R] by splitting the range into blocks. Base primes up to sqrt(R) come from a normal sieve; each block is processed independently with a small array.</p>
  <div class="nt-seg-info">
    <div class="nt-seg-range" id="seg-range"></div>
    <div class="nt-small-label">Base primes up to floor(sqrt(R))</div>
    <div class="nt-chip-row" id="seg-base"></div>
  </div>
  <div class="nt-seg-list" id="seg-list"></div>
  <div class="nt-tools">
    <button type="button" class="nt-btn primary" id="seg-next">Next segment</button>
    <button type="button" class="nt-btn" id="seg-random">Random range</button>
    <button type="button" class="nt-btn" id="seg-reset">Reset</button>
  </div>
  <div class="nt-status" id="seg-status"></div>
</div>

<script>
(function () {
  var root = document.getElementById('nt-segmented');
  if (!root) return;
  var BLOCK = 25;
  var rangeEl = document.getElementById('seg-range');
  var baseEl = document.getElementById('seg-base');
  var listEl = document.getElementById('seg-list');
  var statusEl = document.getElementById('seg-status');
  var btnNext = document.getElementById('seg-next');
  var btnRandom = document.getElementById('seg-random');
  var btnReset = document.getElementById('seg-reset');

  var L = 100, R = 199;
  var basePrimes = [];
  var segments = [];
  var idx = 0;

  function sieveSmall(limit) {
    var isP = new Array(limit + 1).fill(true);
    if (limit >= 0) isP[0] = false;
    if (limit >= 1) isP[1] = false;
    for (var i = 2; i * i <= limit; ++i) {
      if (isP[i]) {
        for (var j = i * i; j <= limit; j += i) isP[j] = false;
      }
    }
    var res = [];
    for (var x = 2; x <= limit; ++x) {
      if (isP[x]) res.push(x);
    }
    return res;
  }

  function setupRange(newL, newR) {
    L = newL;
    R = newR;
    var limit = Math.floor(Math.sqrt(R));
    while ((limit + 1) * (limit + 1) <= R) ++limit;
    while (limit * limit > R) --limit;
    basePrimes = sieveSmall(limit);

    segments = [];
    for (var l = L; l <= R; l += BLOCK) {
      var r = Math.min(R, l + BLOCK - 1);
      var len = r - l + 1;
      var isP = new Array(len).fill(true);

      for (var bi = 0; bi < basePrimes.length; ++bi) {
        var p = basePrimes[bi];
        if (p * p > r) break;
        var start = Math.max(p * p, Math.ceil(l / p) * p);
        for (var j = start; j <= r; j += p) isP[j - l] = false;
      }
      if (l === 1) isP[0] = false;

      var primeList = [];
      for (var k = 0; k < len; ++k) {
        if (isP[k]) primeList.push(l + k);
      }
      segments.push({ l: l, r: r, isPrime: isP, primeList: primeList });
    }

    idx = 0;
    rangeEl.textContent = 'Range: [' + L + ', ' + R + '] · block size: ' + BLOCK + ' · floor(sqrt(R)) = ' + limit;
    baseEl.textContent = '';
    basePrimes.forEach(function (p) {
      var chip = document.createElement('span');
      chip.className = 'nt-chip prime';
      chip.textContent = String(p);
      baseEl.appendChild(chip);
    });
    render();
  }

  function render() {
    listEl.textContent = '';
    segments.forEach(function (s, i) {
      var processed = i < idx;
      var card = document.createElement('div');
      card.className = 'nt-segment' + (processed ? ' processed' : '');

      var title = document.createElement('div');
      title.className = 'nt-seg-title';
      title.textContent = 'Segment ' + (i + 1) + ': [' + s.l + ', ' + s.r + ']';
      card.appendChild(title);

      var grid = document.createElement('div');
      grid.className = 'nt-seg-grid';
      for (var k = 0; k < s.r - s.l + 1; ++k) {
        var cell = document.createElement('div');
        cell.className = 'nt-seg-cell';
        if (processed) cell.classList.add(s.isPrime[k] ? 'prime' : 'composite');
        cell.textContent = String(s.l + k);
        grid.appendChild(cell);
      }
      card.appendChild(grid);
      listEl.appendChild(card);
    });

    btnNext.disabled = idx >= segments.length;
    btnNext.textContent = idx >= segments.length ? 'All done' : 'Next segment';
    if (idx === 0) {
      statusEl.textContent = 'Press Next segment to process [' + segments[0].l + ', ' + segments[0].r +
        '] using base primes ' + basePrimes.join(', ') + '.';
    }
  }

  function processNext() {
    if (idx >= segments.length) return;
    var s = segments[idx];
    ++idx;
    render();
    if (idx === segments.length) {
      var allPrimes = [];
      segments.forEach(function (sg) { allPrimes = allPrimes.concat(sg.primeList); });
      statusEl.textContent = 'Done. Found ' + allPrimes.length + ' primes in [' + L + ', ' + R + ']: ' +
        (allPrimes.length ? allPrimes.join(', ') : 'none') + '.';
    } else {
      statusEl.textContent = 'Processed [' + s.l + ', ' + s.r + ']: marked multiples of base primes; primes: ' +
        (s.primeList.length ? s.primeList.join(', ') : 'none') + '. Next segment: [' +
        segments[idx].l + ', ' + segments[idx].r + '].';
    }
  }

  btnNext.addEventListener('click', processNext);
  btnReset.addEventListener('click', function () {
    setupRange(L, R);
  });
  btnRandom.addEventListener('click', function () {
    var newL = 100 + Math.floor(Math.random() * 800);
    setupRange(newL, newL + 99);
  });

  setupRange(L, R);
})();
</script>

## Tổng kết

Bảng so sánh thời gian và bộ nhớ của các thuật toán trong bài:

| Thuật toán | Thời gian | Bộ nhớ |
| --- | --- | --- |
| Duyệt tới $n$ | $O(n)$ | $O(1)$ |
| Duyệt tới $\sqrt{n}$ | $O(\sqrt{n})$ | $O(1)$ |
| $6k \pm 1$ | $O(\sqrt{n})$ (khoảng $\sqrt{n} / 3$ phép chia) | $O(1)$ |
| Sinh số nguyên tố ngây thơ | $O(n\sqrt{n})$ | $O(1)$ nếu không lưu danh sách, $O(n)$ nếu lưu |
| Sàng Eratosthenes | $O(n \log \log n)$ | $O(n)$ bit với `vector<bool>`, hoặc $O(n)$ byte với `bool`/`char` |
| Sàng chỉ lưu số lẻ | $O(n \log \log n)$ | $O(n)$ bit (`vector<bool>` dùng khoảng $n / 2$ bit), hoặc khoảng $n / 2$ byte |
| Sàng tuyến tính | $O(n)$ | $O(n)$ cho `lp` và danh sách số nguyên tố |
| Sàng ước số | $O(n \log n)$ | $O(n)$ |
| Sàng bằng bitset | $O(n \log \log n)$ | $O(n)$ bit $= O(n / 8)$ byte |
| Sàng trên đoạn | $O(\sqrt{R} \log \log \sqrt{R} + (R - L + 1) \log \log R)$ | $O(\sqrt{R} + B)$ với $B$ là kích thước khối |

Một số nhận xét khi chọn thuật toán:

- Kiểm tra một vài số nhỏ: dùng duyệt tới $\sqrt{n}$ hoặc $6k \pm 1$.
- Cần kiểm tra nhiều số hoặc nhiều truy vấn trong phạm vi $n$ vừa phải: dùng sàng Eratosthenes; nếu cần tiết kiệm bộ nhớ thì dùng sàng số lẻ hoặc bitset.
- Cần phân tích thừa số nguyên tố hoặc bộ nhớ không phải vấn đề: dùng sàng tuyến tính.
- $n$ quá lớn để sàng tới $n$ nhưng chỉ cần tìm nguyên tố trên một đoạn: dùng sàng trên đoạn.

## Bài tập áp dụng

- [CSES - Counting Divisors](https://cses.fi/problemset/task/1713): dùng sàng ước số hoặc sàng tuyến tính kết hợp phân tích thừa số nguyên tố.
- [CSES - Common Divisors](https://cses.fi/problemset/task/1081): đếm tần suất các giá trị rồi duyệt các ước bằng sàng.
- [CSES - Sum of Divisors](https://cses.fi/problemset/task/1082): tính tổng ước dựa vào phân tích thừa số nguyên tố.
- [SPOJ - Prime1](https://www.spoj.com/problems/PRIME1/): bài kinh điển dùng sàng trên đoạn với $R$ lên tới $10^9$.
- [Codeforces 230B - T-primes](https://codeforces.com/problemset/problem/230/B): kiểm tra một số có phải bình phương của số nguyên tố không; sàng tới $10^6$.
- [Codeforces 26A - Almost Prime](https://codeforces.com/problemset/problem/26/A): đếm số có đúng hai ước nguyên tố khác nhau.
- [Codeforces 776B - Sherlock and his girlfriend](https://codeforces.com/problemset/problem/776/B): bài áp dụng kiểm tra nguyên tố để tô màu số.

## Tham khảo

- [cp-algorithms - Sieve of Eratosthenes](https://cp-algorithms.com/algebra/sieve-of-eratosthenes.html)
- [cp-algorithms - Primality tests](https://cp-algorithms.com/algebra/primality_tests.html)
- [VNOI Wiki - Sàng nguyên tố](https://wiki.vnoi.info/algo/algebra/prime_sieve)
