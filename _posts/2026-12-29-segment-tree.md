---
title: "Segment Tree"
date: 2026-12-29 11:00:00 +0700
categories: [Competitive Programing, Segment Tree]
tags: [cp, data-structures, segment-tree, lazy]
math: true
image:
  path: /assets/img/posts/segment-tree.png
  alt: Segment Tree
  fit: contain
---

## Bài toán gốc

Cho mảng $a$ gồm $n$ phần tử (đánh số từ $1$ đến $n$) và $q$ truy vấn thuộc hai loại:

- Cập nhật: đổi giá trị một phần tử hoặc cộng thêm một giá trị vào tất cả phần tử trong đoạn $[l, r]$.
- Truy vấn: tính tổng (hoặc min, max, ...) các phần tử trong đoạn $[l, r]$.

Cách đơn giản (brute force):

```cpp
long long query(const vector<int>& a, int l, int r) {
    long long sum = 0;
    for (int i = l; i <= r; ++i) sum += a[i];
    return sum;
}
```

- Truy vấn: $O(n)$.
- Cập nhật một phần tử: $O(1)$.
- Bộ nhớ: $O(n)$.

Nếu mảng cố định, ta có thể dùng mảng cộng dồn (prefix sum) để truy vấn $O(1)$, nhưng mỗi lần cập nhật lại phải tính lại prefix sum mất $O(n)$. Với $n, q$ lên tới $10^5$, tổng thời gian $O(nq)$ có thể lên tới $10^{10}$ thao tác, quá chậm.

**Segment Tree** là cây phân đoạn chia mảng thành các đoạn, mỗi node lưu thông tin tổng hợp của đoạn đó. Ta chỉ cần $O(\log n)$ node để trả lời một truy vấn đoạn và cũng chỉ $O(\log n)$ node bị ảnh hưởng khi cập nhật.

## Segment Tree cơ bản (viết đệ quy trong struct)

### Ý tưởng

Xây cây nhị phân trên đoạn $[1, n]$:

- Node gốc quản lý đoạn $[1, n]$.
- Node quản lý đoạn $[l, r]$ có hai con quản lý $[l, mid]$ và $[mid + 1, r]$, với $mid = \lfloor (l + r) / 2 \rfloor$.
- Node lá quản lý một phần tử $a[l]$.
- Mỗi node lưu tổng các phần tử trong đoạn của nó; giá trị node bằng tổng hai node con.

Vì cây được lưu trong mảng với node $1$ là gốc, node $p$ có hai con là $2p$ và $2p + 1$. Với đệ quy, cần cấp phát mảng kích thước `4 * n + 4` để đảm bảo đủ chỗ.

### Code trong struct

Đóng gói toàn bộ cây vào `struct` giúp:

- Không cần biến toàn cục; có thể tạo nhiều segment tree trong cùng một chương trình.
- Dễ mở rộng thêm `lazy`, đổi kiểu dữ liệu, thêm hàm tìm kiếm.
- Hàm `build`, `update`, `query` đều là hàm thành viên, gọn và tránh trùng tên biến.

```cpp
#include <bits/stdc++.h>
using namespace std;

struct SegTree {
    int n;
    vector<long long> tree;

    SegTree(const vector<int>& a) {
        n = (int)a.size() - 1;          // a duoc danh so 1..n
        tree.assign(4 * n + 4, 0);
        build(1, 1, n, a);
    }

    void build(int node, int l, int r, const vector<int>& a) {
        if (l == r) {
            tree[node] = a[l];
            return;
        }
        int mid = (l + r) / 2;
        build(node * 2, l, mid, a);
        build(node * 2 + 1, mid + 1, r, a);
        tree[node] = tree[node * 2] + tree[node * 2 + 1];
    }

    void update(int node, int l, int r, int idx, long long val) {
        if (l == r) {
            tree[node] = val;
            return;
        }
        int mid = (l + r) / 2;
        if (idx <= mid) update(node * 2, l, mid, idx, val);
        else update(node * 2 + 1, mid + 1, r, idx, val);
        tree[node] = tree[node * 2] + tree[node * 2 + 1];
    }

    long long query(int node, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return 0;          // doan khong giao
        if (ql <= l && r <= qr) return tree[node]; // doan nam hoan toan trong truy van
        int mid = (l + r) / 2;
        return query(node * 2, l, mid, ql, qr)
             + query(node * 2 + 1, mid + 1, r, ql, qr);
    }

    void update(int idx, long long val) {
        update(1, 1, n, idx, val);
    }

    long long query(int l, int r) {
        return query(1, 1, n, l, r);
    }
};
```

Ví dụ sử dụng:

```cpp
vector<int> a = {0, 5, 2, 6, 3, 1, 4}; // 1-indexed
SegTree st(a);
cout << st.query(2, 5) << '\n'; // 2 + 6 + 3 + 1 = 12
st.update(3, 10);
cout << st.query(2, 5) << '\n'; // 2 + 10 + 3 + 1 = 16
```

- **Xây cây:** $O(n)$.
- **Cập nhật một phần tử:** $O(\log n)$.
- **Truy vấn đoạn:** $O(\log n)$.
- **Bộ nhớ:** $O(n)$ (mảng `tree` kích thước $4n + 4$).

### Đổi phép toán: min, max, gcd, ...

Segment Tree không chỉ dùng cho tổng. Chỉ cần phép kết hợp ở mỗi node có tính kết hợp (associative): `sum`, `min`, `max`, `gcd`, `xor`, ... Khi đó cần đổi:

- Giá trị trung tính khi đoạn không giao: `0` cho tổng/xor, `+INF` cho `min`, `-INF` cho `max`, `0` cho `gcd`.
- Phép gộp hai node con trong `build`, `update`, `query`.

Ví dụ với phép `min`:

```cpp
const long long INF = (1LL << 60);

long long queryMin(int node, int l, int r, int ql, int qr) {
    if (qr < l || r < ql) return INF;
    if (ql <= l && r <= qr) return tree[node];
    int mid = (l + r) / 2;
    return min(queryMin(node * 2, l, mid, ql, qr),
               queryMin(node * 2 + 1, mid + 1, r, ql, qr));
}
```

- Thời gian: $O(\log n)$ mỗi truy vấn/cập nhật.
- Bộ nhớ: $O(n)$.

### Tìm vị trí đầu tiên có giá trị $\ge x$ hoặc $\le x$

Nếu node lưu **giá trị lớn nhất** của đoạn, ta có thể tìm vị trí đầu tiên trong $[ql, qr]$ có $a_i \ge x$ trong $O(\log n)$ bằng cách đệ quy và tỉa nhánh:

- Nếu đoạn của node không giao với $[ql, qr]$ hoặc `tree[node] < x` thì không có giá trị nào $\ge x$, trả về $-1$.
- Nếu là lá, trả về vị trí lá.
- Thử tìm bên con trái trước, nếu không có thì tìm bên con phải.

```cpp
int findFirstGE(int node, int l, int r, int ql, int qr, long long x) {
    if (qr < l || r < ql || tree[node] < x) return -1;
    if (l == r) return l;

    int mid = (l + r) / 2;
    int res = findFirstGE(node * 2, l, mid, ql, qr, x);
    if (res != -1) return res;
    return findFirstGE(node * 2 + 1, mid + 1, r, ql, qr, x);
}
```

Tương tự:

- Tìm vị trí đầu tiên có $a_i \le x$: node lưu `min`, tỉa khi `tree[node] > x`.
- Tìm vị trí cuối cùng thỏa mãn: thử con phải trước rồi mới tới con trái.
- Nếu đang dùng lazy (xem phần sau), cần `push` trước khi đi xuống con để đảm bảo giá trị hai con đã được cập nhật đầy đủ.

- **Thời gian:** $O(\log n)$ (truy vấn đi qua $O(\log n)$ node biên và tỉa các nhánh không thỏa mãn).
- **Bộ nhớ:** $O(n)$.

### Mỗi node có thể thay bằng cấu trúc dữ liệu khác

Điểm mạnh của Segment Tree là mỗi node có thể lưu **bất kỳ cấu trúc dữ liệu nào** phù hợp với bài toán, miễn là có hàm gộp hai node con:

- `sum`, `min`, `max`, `gcd`, `xor`, số đếm, cặp giá trị, ma trận, đa thức hash, ...
- **Merge Sort Tree:** mỗi node lưu một `vector` đã sắp xếp các giá trị trong đoạn. Khi đó có thể đếm số phần tử $\le x$ trong đoạn $[l, r]$ bằng cách chia đoạn thành $O(\log n)$ node và chạy `upper_bound` trên vector mỗi node. Thời gian truy vấn $O(\log^2 n)$ (hoặc $O(\log n)$ với một số kỹ thuật tối ưu), xây cây tốn $O(n \log n)$ thời gian và bộ nhớ $O(n \log n)$.
- **Node lưu `multiset` / cây cân bằng:** hỗ trợ đếm hoặc tìm kiếm động theo giá trị, nhưng cần cẩn thận chi phí cập nhật và bộ nhớ.
- **Node lưu thông tin của nhiều chiều:** ví dụ segment tree 2D hoặc segment tree lồng segment tree.

Khi thay đổi dữ liệu lưu ở node, cần tính lại cả độ phức tạp thời gian lẫn bộ nhớ. Ví dụ merge sort tree có **thời gian xây dựng $O(n \log n)$**, **truy vấn $O(\log^2 n)$**, **bộ nhớ $O(n \log n)$** thay vì $O(n)$ như segment tree tổng thông thường.

### Segment Tree 2D (giới thiệu)

Với bảng $n \times m$ và các thao tác:

- Cập nhật một ô $(x, y)$.
- Truy vấn tổng hình chữ nhật $[x_1, x_2] \times [y_1, y_2]$.

Ta có thể dùng **Segment Tree 2D**: mỗi node trên trục hàng quản lý một đoạn hàng sẽ có thêm một segment tree trên trục cột. Nói cách khác, cây ngoài chia theo hàng, mỗi node lưu một cây trong chia theo cột.

- **Xây dựng:** $O(nm)$ cho bảng tĩnh (nếu cài mảng 2 chiều kích thước $4n \times 4m$, bộ nhớ $O(nm)$ với hằng số khá lớn, khoảng $16nm$ phần tử).
- **Cập nhật một ô:** $O(\log n \log m)$.
- **Truy vấn hình chữ nhật:** $O(\log n \log m)$.
- **Bộ nhớ:** $O(nm)$ nếu cấp phát đầy đủ; với dữ liệu thưa có thể dùng cây động hoặc nén tọa độ để giảm bộ nhớ.

Segment Tree 2D đầy đủ rất tốn bộ nhớ, và nếu có cập nhật cả đoạn theo hai chiều thì lazy 2D phức tạp hơn nhiều. Trong nhiều bài toán 2D dạng tổng/điểm, Fenwick Tree 2D thường được dùng thay thế vì cài đặt ngắn và bộ nhớ nhỏ hơn về hằng số (xem bài Fenwick Tree).

## Lazy Propagation (cập nhật đoạn và truy vấn đoạn)

### Vì sao cần lazy?

Với Segment Tree cơ bản ở trên:

- Cập nhật một phần tử mất $O(\log n)$.
- Muốn cộng thêm $\Delta$ vào **cả đoạn** $[l, r]$ thì nếu cập nhật từng phần tử sẽ mất $O((r - l + 1) \log n)$, trường hợp xấu nhất là $O(n \log n)$.
- Truy vấn đoạn đã nhanh $O(\log n)$, nhưng nếu mỗi truy vấn lại đi kèm một cập nhật đoạn thì tổng thời gian vẫn quá lớn.

**Lazy Propagation** (lan truyền lười) giải quyết bằng cách: khi node có đoạn nằm hoàn toàn trong đoạn cần cập nhật, ta cập nhật luôn giá trị tổng của node đó và ghi lại một **nhãn lazy** cho biết các node con đang nợ bao nhiêu. Ta chưa vội đi xuống các node con. Chỉ khi nào một truy vấn hoặc cập nhật sau này cần đi vào node con, ta mới đẩy (push) nhãn lazy xuống hai con.

Ví dụ với phép cộng đoạn và truy vấn tổng:

- Mỗi node lưu `tree[node]` là tổng của đoạn, đã bao gồm cả phần đã cộng tại node.
- `lazy[node]` là giá trị cần cộng thêm cho mọi phần tử trong đoạn của node đó, nhưng chưa được cộng vào các node con.
- Khi phủ toàn bộ node: `tree[node] += val * (r - l + 1)` và `lazy[node] += val`.
- Khi cần đi xuống con: đẩy `lazy[node]` xuống hai con bằng đúng phép trên rồi đặt `lazy[node] = 0`.

### Code đệ quy trong struct

```cpp
#include <bits/stdc++.h>
using namespace std;

struct LazySegTree {
    int n;
    vector<long long> tree, lazy;

    LazySegTree(const vector<int>& a) {
        n = (int)a.size() - 1;          // a 1-indexed
        tree.assign(4 * n + 4, 0);
        lazy.assign(4 * n + 4, 0);
        build(1, 1, n, a);
    }

    void build(int node, int l, int r, const vector<int>& a) {
        if (l == r) {
            tree[node] = a[l];
            return;
        }
        int mid = (l + r) / 2;
        build(node * 2, l, mid, a);
        build(node * 2 + 1, mid + 1, r, a);
        tree[node] = tree[node * 2] + tree[node * 2 + 1];
    }

    // Ap dung cong val cho toan bo doan [l, r] cua node
    void apply(int node, int l, int r, long long val) {
        tree[node] += val * (r - l + 1);
        lazy[node] += val;
    }

    // Day lazy cua node xuong hai con
    void push(int node, int l, int r) {
        if (lazy[node] == 0 || l == r) return;
        int mid = (l + r) / 2;
        apply(node * 2, l, mid, lazy[node]);
        apply(node * 2 + 1, mid + 1, r, lazy[node]);
        lazy[node] = 0;
    }

    void update(int node, int l, int r, int ql, int qr, long long val) {
        if (qr < l || r < ql) return;
        if (ql <= l && r <= qr) {
            apply(node, l, r, val);
            return;
        }

        push(node, l, r);
        int mid = (l + r) / 2;
        update(node * 2, l, mid, ql, qr, val);
        update(node * 2 + 1, mid + 1, r, ql, qr, val);
        tree[node] = tree[node * 2] + tree[node * 2 + 1];
    }

    long long query(int node, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return 0;
        if (ql <= l && r <= qr) return tree[node];

        push(node, l, r);
        int mid = (l + r) / 2;
        return query(node * 2, l, mid, ql, qr)
             + query(node * 2 + 1, mid + 1, r, ql, qr);
    }

    void update(int l, int r, long long val) {
        update(1, 1, n, l, r, val);
    }

    long long query(int l, int r) {
        return query(1, 1, n, l, r);
    }
};
```

Ví dụ:

```cpp
vector<int> a = {0, 5, 2, 6, 3, 1, 4}; // 1-indexed
LazySegTree st(a);

cout << st.query(2, 5) << '\n'; // 2 + 6 + 3 + 1 = 12
st.update(2, 5, 3);             // cong 3 vao a[2..5]
cout << st.query(2, 5) << '\n'; // 5 + 9 + 6 + 4 = 24
```

- **Xây cây:** $O(n)$.
- **Cập nhật đoạn:** $O(\log n)$.
- **Truy vấn đoạn:** $O(\log n)$.
- **Bộ nhớ:** $O(n)$ cho hai mảng `tree` và `lazy` (mỗi mảng $4n + 4$ phần tử).

Một số lưu ý:

- `push` phải được gọi **trước khi đi xuống con** trong cả `update` và `query`, nếu không kết quả sẽ sai khi node cha còn lazy.
- Với node lá (`l == r`), `push` không làm gì.
- Nếu phép cập nhật là **gán giá trị** thay vì cộng thêm, tag lazy phức tạp hơn: cần lưu cả cờ “đã gán” và giá trị gán; khi có phép gán mới thì ghi đè phép gán cũ, còn phép cộng và phép gán cần được kết hợp đúng thứ tự. Vì vậy cần định nghĩa rõ hàm `apply` và `push` cho từng loại bài toán.
- Lazy cũng dùng được cho cập nhật min/max, đảo bit, nhân, ... miễn là biểu diễn được nhãn lazy và cách gộp nhãn.

### Ví dụ tương tác: lazy propagation

Bấm các nút bên dưới để xem từng bước đệ quy của `update` (cộng thêm $3$ vào $[2, 5]$) và `query` (tính tổng $[2, 5]$). Các node màu cam là node đang duyệt dở, màu xanh lá là node được phủ trọn, màu xanh dương là bước tính lại tổng, màu tím là bước đẩy lazy:

<div class="st-demo" id="st-demo">
  <div class="st-head">Lazy propagation playground</div>
  <p class="st-desc">Array a = [5, 2, 6, 3, 1, 4]. Each node shows its segment [l, r] and sum; the orange text below a node is its pending lazy tag. Watch how a fully covered node stops early and stores lazy, and how push moves the tag down when needed.</p>
  <div class="st-graph">
    <svg id="st-svg" viewBox="0 0 560 345" role="img" aria-label="Segment tree with lazy propagation"></svg>
  </div>
  <div class="st-legend">
    <span><i class="st-dot green"></i>fully covered (apply)</span>
    <span><i class="st-dot orange"></i>partial overlap (recurse)</span>
    <span><i class="st-dot blue"></i>recalculate from children</span>
    <span><i class="st-dot purple"></i>push lazy down</span>
  </div>
  <div class="st-tools">
    <button type="button" class="st-btn primary" id="st-update">Range add +3 to [2, 5]</button>
    <button type="button" class="st-btn" id="st-query">Query sum [2, 5]</button>
    <button type="button" class="st-btn" id="st-reset">Reset</button>
  </div>
  <div class="st-status" id="st-status"></div>
</div>

<style>
.st-demo {
  --st-blue: #2f7df6;
  --st-blue-soft: rgba(47, 125, 246, .13);
  --st-blue-line: rgba(47, 125, 246, .45);
  --st-orange: #d97706;
  --st-orange-soft: rgba(245, 158, 11, .16);
  --st-orange-line: rgba(245, 158, 11, .5);
  --st-green: #16a34a;
  --st-green-soft: rgba(34, 197, 94, .15);
  --st-green-line: rgba(34, 197, 94, .45);
  --st-purple: #7c3aed;
  --st-purple-soft: rgba(124, 58, 237, .13);
  --st-purple-line: rgba(124, 58, 237, .45);
  --st-muted: var(--text-muted-color, #777);
  --st-border: rgba(127, 127, 127, .28);
  --st-mono: ui-monospace, SFMono-Regular, Menlo, Consolas, "Liberation Mono", monospace;
  margin: 1.6rem 0 2rem;
  padding: .95rem 1rem 1rem;
  border: 1px solid var(--st-border);
  border-radius: 12px;
  background: var(--card-bg, #fff);
  color: var(--text-color, #222);
  box-shadow: 0 8px 24px rgba(15, 23, 42, .06);
}
html[data-mode='dark'] .st-demo {
  --st-blue: #62a4ff;
  --st-blue-soft: rgba(98, 164, 255, .16);
  --st-blue-line: rgba(98, 164, 255, .5);
  --st-orange: #fbbf24;
  --st-orange-soft: rgba(251, 191, 36, .14);
  --st-orange-line: rgba(251, 191, 36, .5);
  --st-green: #4ade80;
  --st-green-soft: rgba(74, 222, 128, .14);
  --st-green-line: rgba(74, 222, 128, .45);
  --st-purple: #a78bfa;
  --st-purple-soft: rgba(167, 139, 250, .14);
  --st-purple-line: rgba(167, 139, 250, .45);
  box-shadow: 0 8px 24px rgba(0, 0, 0, .25);
}
@media (prefers-color-scheme: dark) {
  html:not([data-mode]) .st-demo {
    --st-blue: #62a4ff;
    --st-blue-soft: rgba(98, 164, 255, .16);
    --st-blue-line: rgba(98, 164, 255, .5);
    --st-orange: #fbbf24;
    --st-orange-soft: rgba(251, 191, 36, .14);
    --st-orange-line: rgba(251, 191, 36, .5);
    --st-green: #4ade80;
    --st-green-soft: rgba(74, 222, 128, .14);
    --st-green-line: rgba(74, 222, 128, .45);
    --st-purple: #a78bfa;
    --st-purple-soft: rgba(167, 139, 250, .14);
    --st-purple-line: rgba(167, 139, 250, .45);
    box-shadow: 0 8px 24px rgba(0, 0, 0, .25);
  }
}
.st-head {
  font-weight: 700;
  font-size: .98rem;
  margin-bottom: .35rem;
  display: flex;
  align-items: center;
  gap: .5rem;
}
.st-head::before {
  content: '';
  width: .55rem;
  height: .55rem;
  border-radius: 2px;
  background: var(--st-blue);
  display: inline-block;
  flex: 0 0 auto;
}
.st-desc {
  font-size: .86rem;
  color: var(--st-muted);
  margin: 0 0 .75rem;
  line-height: 1.55;
}
.st-graph svg {
  width: 100%;
  height: auto;
  display: block;
}
.st-tools {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: .5rem;
  margin-top: .8rem;
}
.st-btn {
  appearance: none;
  border: 1px solid var(--st-border);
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
.st-btn:hover {
  border-color: var(--st-blue);
  color: var(--st-blue);
}
.st-btn:active {
  transform: translateY(1px);
}
.st-btn.primary {
  background: var(--st-blue);
  border-color: var(--st-blue);
  color: #fff;
}
.st-btn.primary:hover {
  color: #fff;
  filter: brightness(1.06);
}
.st-btn:disabled {
  opacity: .45;
  cursor: default;
  pointer-events: none;
}
.st-status {
  font-size: .84rem;
  color: var(--st-muted);
  margin-top: .65rem;
  line-height: 1.55;
  min-height: 1.3rem;
}
.st-legend {
  display: flex;
  flex-wrap: wrap;
  gap: .35rem .9rem;
  margin-top: .55rem;
  font-size: .76rem;
  color: var(--st-muted);
}
.st-legend span {
  display: inline-flex;
  align-items: center;
  gap: .32rem;
}
.st-dot {
  width: .62rem;
  height: .62rem;
  border-radius: 50%;
  display: inline-block;
  flex: 0 0 auto;
}
.st-dot.blue { background: var(--st-blue); }
.st-dot.green { background: var(--st-green); }
.st-dot.orange { background: var(--st-orange); }
.st-dot.purple { background: var(--st-purple); }
.st-edge {
  stroke: rgba(127, 127, 127, .45);
  stroke-width: 2;
}
.st-node rect {
  fill: var(--card-bg, #fff);
  stroke: rgba(127, 127, 127, .45);
  stroke-width: 1.8;
  transition: fill .2s, stroke .2s, stroke-width .2s;
}
.st-node text.range {
  font-family: var(--st-mono);
  font-size: 10px;
  fill: var(--st-muted);
  text-anchor: middle;
  pointer-events: none;
}
.st-node text.sum {
  font-family: var(--st-mono);
  font-size: 15px;
  font-weight: 700;
  fill: var(--text-color, #222);
  text-anchor: middle;
  pointer-events: none;
}
.st-node text.lazy-tag {
  font-family: var(--st-mono);
  font-size: 10px;
  font-weight: 700;
  fill: var(--st-orange);
  text-anchor: middle;
  pointer-events: none;
}
.st-node.apply rect {
  fill: var(--st-green-soft);
  stroke: var(--st-green);
  stroke-width: 2.4;
}
.st-node.visit rect {
  fill: var(--st-orange-soft);
  stroke: var(--st-orange);
  stroke-width: 2.4;
}
.st-node.pull rect {
  fill: var(--st-blue-soft);
  stroke: var(--st-blue);
  stroke-width: 2.4;
}
.st-node.push rect {
  fill: var(--st-purple-soft);
  stroke: var(--st-purple);
  stroke-width: 2.4;
}
.st-node.mark rect {
  fill: var(--st-green-soft);
  stroke: var(--st-green);
  stroke-width: 2.4;
  stroke-dasharray: 4 3;
}
@media (max-width: 575px) {
  .st-demo {
    padding: .8rem .7rem .85rem;
  }
  .st-btn {
    font-size: .76rem;
    padding: .34rem .55rem;
  }
}
</style>

<script>
(function () {
  var root = document.getElementById('st-demo');
  if (!root) return;
  var NS = 'http://www.w3.org/2000/svg';
  var N = 6;
  var INIT = [0, 5, 2, 6, 3, 1, 4];
  var svg = document.getElementById('st-svg');
  var statusEl = document.getElementById('st-status');
  var btnUpdate = document.getElementById('st-update');
  var btnQuery = document.getElementById('st-query');
  var btnReset = document.getElementById('st-reset');
  var nodeInfo = {};
  var nodeEls = {};
  var leafCounter = 0;
  var timer = null;
  var playFrames = [];
  var playIdx = 0;
  var busy = false;
  var state = null;

  function addSvg(tag, attrs) {
    var el = document.createElementNS(NS, tag);
    Object.keys(attrs).forEach(function (k) {
      el.setAttribute(k, attrs[k]);
    });
    return el;
  }

  function layout(node, l, r, depth) {
    var info = { idx: node, l: l, r: r, x: 0, y: 42 + depth * 80 };
    nodeInfo[node] = info;
    if (l === r) {
      info.x = 46 + (leafCounter++) * 94;
      return info;
    }
    var mid = (l + r) >> 1;
    info.left = layout(node * 2, l, mid, depth + 1);
    info.right = layout(node * 2 + 1, mid + 1, r, depth + 1);
    info.x = (info.left.x + info.right.x) / 2;
    return info;
  }

  function buildSvg() {
    svg.textContent = '';
    nodeEls = {};
    Object.keys(nodeInfo).forEach(function (k) {
      var info = nodeInfo[k];
      if (info.left) {
        svg.appendChild(addSvg('line', {
          x1: info.x, y1: info.y, x2: info.left.x, y2: info.left.y, 'class': 'st-edge'
        }));
        svg.appendChild(addSvg('line', {
          x1: info.x, y1: info.y, x2: info.right.x, y2: info.right.y, 'class': 'st-edge'
        }));
      }
    });
    Object.keys(nodeInfo).forEach(function (k) {
      var info = nodeInfo[k];
      var g = addSvg('g', {
        'class': 'st-node',
        'data-node': String(info.idx),
        'transform': 'translate(' + info.x + ',' + info.y + ')'
      });
      g.appendChild(addSvg('rect', { x: '-32', y: '-23', width: '64', height: '46', rx: '10' }));
      var rangeT = addSvg('text', { 'class': 'range', x: '0', y: '-8' });
      rangeT.textContent = '[' + info.l + ',' + info.r + ']';
      g.appendChild(rangeT);
      var sumT = addSvg('text', { 'class': 'sum', x: '0', y: '13' });
      g.appendChild(sumT);
      var lazyT = addSvg('text', { 'class': 'lazy-tag', x: '0', y: '32' });
      g.appendChild(lazyT);
      svg.appendChild(g);
      nodeEls[info.idx] = { g: g, sum: sumT, lazy: lazyT };
    });
  }

  function makeInitialState() {
    var tree = new Array(4 * N + 5).fill(0);
    var lazy = new Array(4 * N + 5).fill(0);
    function build(node, l, r) {
      if (l === r) {
        tree[node] = INIT[l];
        return;
      }
      var mid = (l + r) >> 1;
      build(node * 2, l, mid);
      build(node * 2 + 1, mid + 1, r);
      tree[node] = tree[node * 2] + tree[node * 2 + 1];
    }
    build(1, 1, N);
    return { tree: tree, lazy: lazy };
  }

  function renderTree(tree, lazy, active, kind, mark) {
    Object.keys(nodeEls).forEach(function (k) {
      var idx = Number(k);
      var refs = nodeEls[k];
      refs.sum.textContent = String(tree[idx]);
      refs.lazy.textContent = lazy[idx] !== 0
        ? 'lazy ' + (lazy[idx] > 0 ? '+' : '') + lazy[idx]
        : '';
      refs.g.classList.remove('visit', 'apply', 'pull', 'push', 'mark');
      if (active === idx) refs.g.classList.add(kind);
      if (mark && mark.indexOf(idx) !== -1) refs.g.classList.add('mark');
    });
  }

  function renderFrame(f) {
    renderTree(f.tree, f.lazy, f.active, f.kind, f.mark);
    statusEl.textContent = f.msg;
  }

  function makeFramesUpdate(ql, qr, val) {
    var work = { tree: state.tree.slice(), lazy: state.lazy.slice() };
    var frames = [];
    function snap(active, kind, mark, msg) {
      frames.push({
        tree: work.tree.slice(),
        lazy: work.lazy.slice(),
        active: active || 0,
        kind: kind || 'visit',
        mark: (mark || []).slice(),
        msg: msg
      });
    }
    snap(0, 'visit', [], 'Start range add: add +' + val + ' to [' + ql + ', ' + qr + '].');
    function apply(node, l, r, v) {
      work.tree[node] += v * (r - l + 1);
      work.lazy[node] += v;
    }
    function push(node, l, r) {
      if (work.lazy[node] === 0 || l === r) return;
      var v = work.lazy[node];
      var mid = (l + r) >> 1;
      var left = node * 2, right = node * 2 + 1;
      snap(node, 'push', [], 'Node [' + l + ',' + r + '] has lazy ' + v + ': push it to children before going deeper.');
      apply(left, l, mid, v);
      apply(right, mid + 1, r, v);
      work.lazy[node] = 0;
      snap(node, 'push', [left, right], 'Pushed lazy ' + v + ' to [' + l + ',' + mid + '] and [' + (mid + 1) + ',' + r + ']; clear lazy at parent.');
    }
    function upd(node, l, r, qL, qR, v) {
      if (qR < l || r < qL) return;
      if (qL <= l && r <= qR) {
        apply(node, l, r, v);
        snap(node, 'apply', [], 'Segment [' + l + ',' + r + '] is fully covered: tree += ' + v + ' × ' + (r - l + 1) + ' = ' + (v * (r - l + 1)) + ', lazy += ' + v + '. Stop here.');
        return;
      }
      snap(node, 'visit', [], 'Segment [' + l + ',' + r + '] partially overlaps [' + qL + ',' + qR + ']: recurse into children.');
      push(node, l, r);
      var mid = (l + r) >> 1;
      upd(node * 2, l, mid, qL, qR, v);
      upd(node * 2 + 1, mid + 1, r, qL, qR, v);
      work.tree[node] = work.tree[node * 2] + work.tree[node * 2 + 1];
      snap(node, 'pull', [node * 2, node * 2 + 1], 'Recalculate [' + l + ',' + r + '] = ' + work.tree[node * 2] + ' + ' + work.tree[node * 2 + 1] + ' = ' + work.tree[node] + '.');
    }
    upd(1, 1, N, ql, qr, val);
    snap(1, 'apply', [], 'Update finished. Root sum = ' + work.tree[1] + '.');
    return { frames: frames, finalState: { tree: work.tree, lazy: work.lazy } };
  }

  function makeFramesQuery(ql, qr) {
    var work = { tree: state.tree.slice(), lazy: state.lazy.slice() };
    var frames = [];
    function snap(active, kind, mark, msg) {
      frames.push({
        tree: work.tree.slice(),
        lazy: work.lazy.slice(),
        active: active || 0,
        kind: kind || 'visit',
        mark: (mark || []).slice(),
        msg: msg
      });
    }
    snap(0, 'visit', [], 'Start range sum query on [' + ql + ', ' + qr + '].');
    function apply(node, l, r, v) {
      work.tree[node] += v * (r - l + 1);
      work.lazy[node] += v;
    }
    function push(node, l, r) {
      if (work.lazy[node] === 0 || l === r) return;
      var v = work.lazy[node];
      var mid = (l + r) >> 1;
      var left = node * 2, right = node * 2 + 1;
      snap(node, 'push', [], 'Node [' + l + ',' + r + '] has lazy ' + v + ': push it to children before going deeper.');
      apply(left, l, mid, v);
      apply(right, mid + 1, r, v);
      work.lazy[node] = 0;
      snap(node, 'push', [left, right], 'Pushed lazy ' + v + ' to children of [' + l + ',' + r + ']; clear lazy at parent.');
    }
    function qry(node, l, r, qL, qR) {
      if (qR < l || r < qL) return 0;
      if (qL <= l && r <= qR) {
        snap(node, 'apply', [], 'Segment [' + l + ',' + r + '] is fully inside the query: take tree = ' + work.tree[node] + '.');
        return work.tree[node];
      }
      snap(node, 'visit', [], 'Segment [' + l + ',' + r + '] partially overlaps the query: push lazy if needed, then recurse.');
      push(node, l, r);
      var mid = (l + r) >> 1;
      var left = qry(node * 2, l, mid, qL, qR);
      var right = qry(node * 2 + 1, mid + 1, r, qL, qR);
      var res = left + right;
      snap(node, 'pull', [node * 2, node * 2 + 1], 'Combine children of [' + l + ',' + r + ']: ' + left + ' + ' + right + ' = ' + res + '.');
      return res;
    }
    var ans = qry(1, 1, N, ql, qr);
    snap(0, 'visit', [], 'Query finished: sum(' + ql + ', ' + qr + ') = ' + ans + '.');
    return { frames: frames, finalState: { tree: work.tree, lazy: work.lazy } };
  }

  function stopTimer() {
    if (timer) {
      clearInterval(timer);
      timer = null;
    }
  }
  function setBusy(v) {
    busy = v;
    btnUpdate.disabled = v;
    btnQuery.disabled = v;
  }
  function play(result) {
    stopTimer();
    playFrames = result.frames;
    state = result.finalState;
    playIdx = 0;
    setBusy(true);
    renderFrame(playFrames[0]);
    timer = setInterval(function () {
      ++playIdx;
      if (playIdx >= playFrames.length) {
        stopTimer();
        setBusy(false);
        return;
      }
      renderFrame(playFrames[playIdx]);
    }, 620);
  }

  btnUpdate.addEventListener('click', function () {
    if (busy) return;
    play(makeFramesUpdate(2, 5, 3));
  });
  btnQuery.addEventListener('click', function () {
    if (busy) return;
    play(makeFramesQuery(2, 5));
  });
  function resetDemo() {
    stopTimer();
    setBusy(false);
    state = makeInitialState();
    renderFrame({
      tree: state.tree,
      lazy: state.lazy,
      active: 0,
      kind: 'visit',
      mark: [],
      msg: 'Initial tree: root sum = ' + state.tree[1] + '. Try "Range add +3 to [2, 5]" then "Query sum [2, 5]".'
    });
  }

  btnReset.addEventListener('click', resetDemo);
  layout(1, 1, N, 0);
  buildSvg();
  resetDemo();
})();
</script>

## Một số bài toán và ứng dụng

- **Range sum + point update / range update:** các bài cơ bản như CSES - Dynamic Range Sum Queries, Range Update Queries, Range Sum Queries; dùng Segment Tree hoặc Fenwick Tree đều được.
- **Range min/max + đếm / tìm phần tử:** Segment Tree linh hoạt hơn Fenwick vì hỗ trợ trực tiếp phép `min`/`max` và tìm vị trí đầu tiên thỏa mãn điều kiện $\ge x$ hoặc $\le x$.
- **Lazy propagation:** các bài cập nhật cả đoạn và truy vấn đoạn như cộng đoạn, gán đoạn, nhân đoạn, đảo bit, ... cần lazy nếu không muốn mất $O(n)$ mỗi lần cập nhật.
- **Merge Sort Tree / Segment Tree of Vectors:** đếm số phần tử thỏa mãn điều kiện trong đoạn, tìm phần tử nhỏ thứ $k$, ... thường có độ phức tạp $O(\log^2 n)$ mỗi truy vấn và bộ nhớ $O(n \log n)$.
- **Segment Tree 2D / Segment Tree of Fenwick:** bài toán trên lưới hoặc điểm 2D; đổi lại bộ nhớ và cài đặt phức tạp hơn.

## Bài tập áp dụng

- [CSES - Dynamic Range Sum Queries](https://cses.fi/problemset/task/1648): cập nhật điểm, truy vấn tổng đoạn.
- [CSES - Range Update Queries](https://cses.fi/problemset/task/1651): cộng đoạn, hỏi giá trị một phần tử (có thể dùng lazy hoặc BIT hiệu).
- [CSES - Static Range Sum Queries](https://cses.fi/problemset/task/1646): biến thể truy vấn tổng cơ bản khi mảng không đổi.
- [CSES - Nested Ranges Count](https://cses.fi/problemset/task/2169): có thể giải bằng cấu trúc dữ liệu quản lý theo thứ tự (Segment Tree/BIT sau khi nén tọa độ).
- [Codeforces 19D - Points](https://codeforces.com/problemset/problem/19/D): bài kết hợp segment tree tìm phần tử đầu tiên thỏa mãn điều kiện.
- [Codeforces 339D - Xenia and Bit Operations](https://codeforces.com/problemset/problem/339/D): segment tree với phép gộp luân phiên theo tầng.
- [SPOJ - GSS1](https://www.spoj.com/problems/GSS1/): truy vấn tổng đoạn lớn nhất, node lưu bộ 4 giá trị (sum, prefix, suffix, best).

## Tham khảo

- [cp-algorithms - Segment Tree](https://cp-algorithms.com/data_structures/segment_tree.html)
- [Codeforces - Efficient and easy segment trees](https://codeforces.com/blog/entry/18051)
- [Codeforces - Lazy propagation](https://codeforces.com/blog/entry/16780)
