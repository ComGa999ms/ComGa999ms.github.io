---
title: "Educational DSU Contest Part 1"
date: 2026-08-17 20:27:00 +0700
categories: [Competitive Programing, Educational DSU Contest]
tags: [cp, graph, dsu]
math: true
image:
  path: /assets/img/posts/voi-dsu-part-1.png
  alt: Educational DSU Contest Part 1
  fit: contain
---

Lần trước mình viết được sol của phần dijkstra rồi và mình thấy còn DSU và vài chuyên đề khác nữa nên là mình viết nốt. Mọi người đọc giải trí thui nhé.

Lý thuyết DSU
- [VNOI Wiki – Disjoint Set Union](https://wiki.vnoi.info/algo/data-structures/disjoint-set-union)
- [CP-Algorithms – Disjoint Set Union](https://cp-algorithms.com/data_structures/disjoint_set_union.html)
- [USACO Guide – Disjoint Set Union (C++)](https://usaco.guide/gold/dsu?lang=cpp)

Link contest: [Educational DSU Contest Part 1 trên VNOJ](https://oj.vnoi.info/contest/dsu)

## Disjoint Sets Union

### Ý tưởng

Bài này mình dùng DSU cơ bản. Với `union` thì gộp 2 tập theo size, còn `get` thì kiểm tra `find_set(u) == find_set(v)`.

Độ phức tạp: $O(n+m\alpha(n))$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 1e5 + 5;

int n, m;
int par[N], sz[N];

int find_set(int u) {
    if (u == par[u]) return u;
    return par[u] = find_set(par[u]);
}

void join(int u, int v) {
    u = find_set(u);
    v = find_set(v);
    if (u == v) return;

    if (sz[u] < sz[v]) swap(u, v);
    par[v] = u;
    sz[u] += sz[v];
}

void solve() {
    cin >> n >> m;
    rep(i, 1, n) {
        par[i] = i;
        sz[i] = 1;
    }

    while (m--) {
        string op;
        int u, v;

        cin >> op >> u >> v;

        if (op == "union") join(u, v);
        else {
            if (find_set(u) == find_set(v)) cout << "YES" << endl;
            else cout << "NO" << endl;
        }
    }
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```


## Giá trị tập

### Ý tưởng

Tương tự bài trên, mình lưu thêm min và max của mỗi tập tại root. Khi join thì cập nhật lại 2 giá trị này ở root mới. Với truy vấn `get u` mình tìm root của $u$ rồi in ra min, max và size của tập đó.

Độ phức tạp: $O(n+m\alpha(n))$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 3e5 + 5;

int n, m;
int par[N], sz[N];
int mn[N], mx[N];

int find_set(int u) {
    if (u == par[u]) return u;
    return par[u] = find_set(par[u]);
}

void join(int u, int v) {
    u = find_set(u);
    v = find_set(v);
    if (u == v) return;

    if (sz[u] < sz[v]) swap(u, v);
    par[v] = u;
    sz[u] += sz[v];

    mn[u] = min(mn[u], mn[v]);
    mx[u] = max(mx[u], mx[v]);
}

void solve() {
    cin >> n >> m;
    rep(i, 1, n) {
        par[i] = i;
        sz[i] = 1;
        mn[i] = i;
        mx[i] = i;
    }

    while (m--) {
        string op;
        int u, v;
        cin >> op >> u;

        if (op == "union") {
            cin >> v;
            join(u, v);
        }
        else {
            u = find_set(u);
            cout << mn[u] << " " << mx[u] << " " << sz[u] << endl;
        }
    }
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

## Trò con bò

### Ý tưởng

Ví dụ mình gọi `add 1 5` rồi `join 1 2` thì chuồng 1 có 5 con bò, còn chuồng 2 vẫn có 0 con vì lúc cộng 5 con bò vào chuồng 1 thì 2 chuồng chưa nối với nhau.

Mình lưu `sum[u]` là lượng cộng chung ở gốc $u$, còn `extra[v]` là độ lệch của $v$ so với **cha trực tiếp** của nó. Giờ muốn treo gốc $v$ vô $u$ mà số bò bên $v$ vẫn y nguyên thì phải có

$$
sum_u + extra_v = sum_v
$$

Suy ra $extra_v = sum_v - sum_u$. Quay lại ví dụ trên, treo 2 vô 1 thì độ lệch là $0-5=-5$. Giờ gọi thêm `add 2 3` thì tổng ở gốc thành 8. Chuồng 1 có 8 con, còn chuồng 2 có $8+(-5)=3$ con, đúng bằng số bò được thêm sau lúc nối.

Có một chỗ dễ sai là khi nén đường đi mình đổi cha của $v$ thành root luôn. Thành ra phải lưu cha cũ $p$, tìm root của $p$ trước rồi cộng thêm `extra[p]` vào `extra[v]`. Lúc này mới lấy `sum[root] + extra[v]` được.

Độ phức tạp: $O(n+m\alpha(n))$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 1e5 + 5;

int n, m;
int par[N], sz[N];
int sum[N], extra[N];

int find_set(int u) {
    if (u == par[u]) return u;

    int p = par[u];
    par[u] = find_set(par[u]);
    extra[u] += extra[p];

    return par[u];
}

void join(int u, int v) {
    u = find_set(u);
    v = find_set(v);

    if (u == v) return;

    if (sz[u] < sz[v]) swap(u, v);

    par[v] = u;
    extra[v] = sum[v] - sum[u];
    sz[u] += sz[v];
}

void solve() {
    cin >> n >> m;

    rep(i, 1, n) {
        par[i] = i;
        sz[i] = 1;
        sum[i] = 0;
        extra[i] = 0;
    }

    while (m--) {
        string op;
        int u, v;
        cin >> op >> u;

        if (op == "join") {
            cin >> v;
            join(u, v);
        }
        else if (op == "add") {
            cin >> v;
            u = find_set(u);
            sum[u] += v;
        }
        else {
            int root = find_set(u);
            cout << sum[root] + extra[u] << endl;
        }
    }
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

## Monkeys

### Ý tưởng

Mỗi lần một con khỉ buông tay thì mình xóa đi một cạnh. Một con khỉ bắt đầu rơi khi nó không còn cùng component với con số 1.

Mình đọc hết truy vấn, lưu lại tay đó đang nắm con nào rồi cho nó buông luôn. Nối những tay còn nắm thì mình được trạng thái sau giây cuối. Giờ duyệt ngược lại, mỗi lần buông tay trở thành một lần thêm cạnh.

Ví dụ 2 nắm 1, 3 nắm 2. Giây 0 con 2 buông tay, giây 1 con 3 mới buông. Duyệt ngược thì ở giây 1 mình nối 3 với 2, cả 2 vẫn chưa dính tới 1 nên chưa ghi gì hết. Tới giây 0 nối 2 với 1 thì **cả 2 và 3 đều có đáp án là 0**. Thành ra chỉ lưu đáp án cho con vừa buông tay là sai nha.

Mình lưu danh sách các con trong từng component. Trước khi join, nếu đúng một bên chứa 1 thì duyệt hết bên còn lại và gán đáp án bằng giây hiện tại. Mỗi con chỉ được gán một lần vì đã nối tới 1 rồi thì lúc đi ngược nó sẽ không tách ra nữa. Những con còn bám tới cuối giữ nguyên $-1$.

Khi join mình chuyển danh sách các con khỉ ở component nhỏ sang component lớn.

Độ phức tạp: $O(n\log n + m\alpha(n))$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair <int, int>
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 2e5 + 5;

int n, m, par[N], sz[N], a[N][3], res[N];
pii q[2 * N];
vector<int> adj[N];

int find_set(int u) {
    if (u == par[u]) return u;
    return par[u] = find_set(par[u]);
}

void join(int u, int v, int t) {
    u = find_set(u);
    v = find_set(v);
    if (u == v) return;

    int root = find_set(1);
    if (u == root || v == root) {
        int x;
        if (u == root) x = v;
        else x = u;
        for (int i : adj[x]) res[i] = t;
    }

    if (sz[u] < sz[v]) swap(u, v);
    par[v] = u;
    sz[u] += sz[v];
    for (int i : adj[v]) adj[u].push_back(i);
    vector<int>().swap(adj[v]);
}

void solve() {
    cin >> n >> m;
    rep(i, 1, n) {
        cin >> a[i][1] >> a[i][2];
        par[i] = i;
        sz[i] = 1;
        res[i] = -1;
        adj[i].push_back(i);
    }

    rep(i, 0, m - 1) {
        int u, h;
        cin >> u >> h;
        q[i] = pii(u, a[u][h]);
        a[u][h] = -1;
    }

    rep(i, 1, n) rep(j, 1, 2)
        if (a[i][j] != -1) join(i, a[i][j], -1);

    for (int i = m - 1; i >= 0; --i)
        join(q[i].first, q[i].second, i);

    rep(i, 1, n) cout << res[i] << endl;
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

## Cutting a graph

### Ý tưởng

Bài này mình cũng xử lý ngược như bài Monkeys ở trên. Tuy nhiên ở đây đề đảm bảo mỗi cạnh đều xuất hiện trong truy vấn `cut` đúng một lần. Như vậy sau khi thực hiện hết các truy vấn thì đồ thị không còn cạnh nào cả, nên $m$ cạnh ban đầu mình chỉ cần đọc vào thôi.

Gặp cut thì nối lại, gặp ask thì so root. Lý do mình trả lời được ngay là ask không làm thay đổi đồ thị, thành ra trạng thái ngay trước và ngay sau ask giống hệt nhau. Còn đáp án thì nhớ đảo lại, mình đang gặp câu hỏi cuối trước mà.

Độ phức tạp: $O(n + m + k\alpha(n))$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair <int, int>
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 5e4 + 5;

int n, m, k, par[N], sz[N];
pii q[150005];
string op[150005];

int find_set(int u) {
    if (u == par[u]) return u;
    return par[u] = find_set(par[u]);
}

bool join(int u, int v) {
    u = find_set(u);
    v = find_set(v);
    if (u == v) return false;

    if (sz[u] < sz[v]) swap(u, v);
    par[v] = u;
    sz[u] += sz[v];
    return true;
}

void solve() {
    cin >> n >> m >> k;
    rep(i, 1, n) {
        par[i] = i;
        sz[i] = 1;
    }
    rep(i, 1, m) {
        int u, v;
        cin >> u >> v;
    }
    rep(i, 1, k) cin >> op[i] >> q[i].first >> q[i].second;

    vector<string> res;
    for (int i = k; i >= 1; --i) {
        auto [u, v] = q[i];
        if (op[i] == "cut") join(u, v);
        else {
            if (find_set(u) == find_set(v)) res.push_back("YES");
            else res.push_back("NO");
        }
    }

    reverse(res.begin(), res.end());
    for (auto &x : res) cout << x << endl;
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

## Mọi người đang rời đi

### Ý tưởng

Mình dùng `get(x)` để tìm vị trí đầu tiên còn người đứng tính từ $x$, kể cả vị trí $x$. Ban đầu `nxt[i] = i`. Khi người ở vị trí $x$ rời đi thì mình gán `nxt[x] = get(x + 1)`.

Do cần giữ đúng thứ tự các vị trí nên ở đây mình chỉ nén đường đi. Nếu `get(x)` trả về $n+1$ thì mình in ra $-1$.

Độ phức tạp: $O((n+m)\log n)$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 1e6 + 5;

int n, m, nxt[N];

int get(int u) {
    if (u == nxt[u]) return u;
    return nxt[u] = get(nxt[u]);
}

void solve() {
    cin >> n >> m;
    rep(i, 1, n + 1) nxt[i] = i;

    while (m--) {
        char op;
        int x;
        cin >> op >> x;
        if (op == '-') nxt[x] = get(x + 1);
        else {
            int res = get(x);
            if (res == n + 1) res = -1;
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

## Parking

### Ý tưởng

Xe đậu vô một ô thì coi như người ở ô đó vừa rời hàng ở bài trên. Có điều bãi xe hình tròn nên nếu tìm ra $n+1$ thì mình quay lại tìm từ 1.

Ví dụ có 5 ô, 3 xe đầu đều thích ô 5. Xe đầu lấy 5, xe sau gặp $6$ nên vòng lại lấy 1, xe thứ ba cũng vòng lại nhưng lúc này 1 đã trỏ qua 2 rồi. Để ý mình phải xóa **ô xe thực sự đậu**, xóa ô mà nó thích thì xe thứ ba lại đậu chung với xe thứ hai.

Độ phức tạp: $O(n\log n)$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 3e5 + 5;

int n, nxt[N];

int get(int u) {
    if (u == nxt[u]) return u;
    return nxt[u] = get(nxt[u]);
}

void solve() {
    cin >> n;
    rep(i, 1, n + 1) nxt[i] = i;
    rep(i, 1, n) {
        int x;
        cin >> x;
        int res = get(x);
        if (res == n + 1) res = get(1);
        nxt[res] = get(res + 1);

        if (i > 1) cout << " ";
        cout << res;
    }
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

## Tái cấu trúc công ty

### Ý tưởng

Truy vấn loại 1 và 3 mình xử lý như bài đầu tiên. Với loại 2, nếu duyệt từ $x$ tới $y-1$ rồi gọi `join(i, i + 1)` thì khi các đoạn giao nhau mình sẽ phải xét lại nhiều cặp đã gộp trước đó.

Để ý sau khi đã nối 3 với 4 một lần thì từ đây về sau 2 đứa đó luôn cùng phòng. Vậy cái mình cần bỏ qua là **ranh giới giữa 3 và 4**. Đánh số ranh giới đó là 3, bài này lại quay về bài mọi người rời đi.

- `par` dùng để kiểm tra nhân viên có chung phòng hay không.
- `get(i)` tìm ranh giới đầu tiên từ $i$ trở đi chưa xử lý bằng loại 2. Số $n$ là điểm dừng.

Ví dụ gộp đoạn $[2,5]$ thì xóa các ranh giới 2, 3, 4. Lần sau gộp $[3,7]$ mình nhảy tới 5 luôn, chỉ cần nối thêm 5 với 6 và 6 với 7. Còn nếu loại 1 nối 2 với 7 thì mấy người ở giữa chưa chắc liên quan gì nên mình để nguyên mảng nxt nha.

Độ phức tạp: $O((n+q)\log n)$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 2e5 + 5;

int n, q, par[N], sz[N], nxt[N];

int find_set(int u) {
    if (u == par[u]) return u;
    return par[u] = find_set(par[u]);
}

bool join(int u, int v) {
    u = find_set(u);
    v = find_set(v);
    if (u == v) return false;

    if (sz[u] < sz[v]) swap(u, v);
    par[v] = u;
    sz[u] += sz[v];
    return true;
}

int get(int u) {
    if (u == nxt[u]) return u;
    return nxt[u] = get(nxt[u]);
}

void solve() {
    cin >> n >> q;
    rep(i, 1, n) {
        par[i] = nxt[i] = i;
        sz[i] = 1;
    }

    while (q--) {
        int op, x, y;
        cin >> op >> x >> y;
        if (op == 1) join(x, y);
        else if (op == 2) {
            int i = get(x);
            while (i < y) {
                join(i, i + 1);
                nxt[i] = get(i + 1);
                i = nxt[i];
            }
        }
        else {
            if (find_set(x) == find_set(y)) cout << "YES" << endl;
            else cout << "NO" << endl;
        }
    }
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

## Bosses

### Ý tưởng

Bài này mình sẽ làm tương tự phần extra ở bài Trò con bò. Đề đảm bảo lúc nối thì $a,b$ đều là root và yêu cầu $a$ làm con của $b$ nên mình gán `par[a] = b` và `d[a] = 1`. Ở đây nếu mình swap theo size thì quan hệ giữa $a$ và $b$ có thể bị ngược so với đề bài.

Giả sử có $1 \to 2 \to 3$. Hỏi 1 thì đáp án bằng 2. Nếu nén cho 1 trỏ thẳng tới 3 mà vẫn đếm số lần nhảy thì lần sau hỏi 1 lại ra 1. Vậy mình lưu `d[u]` là số cạnh **trên cây gốc** từ $u$ tới cha đang lưu trong DSU.

Mình lưu cha cũ của $u$ là $p$ rồi gọi `get(p)`. Sau khi gọi đệ quy thì `d[p]` là khoảng cách từ $p$ tới root nên khi nén đường đi mình cộng thêm `d[p]` vào `d[u]`.

Nếu sau đó 3 làm con của 4 thì đoạn từ 1 tới 3 vẫn dài 2, cộng thêm đoạn từ 3 tới 4 là ra 3. Vậy không cần cập nhật hết nhân viên mỗi khi đổi sếp.

Độ phức tạp: $O((n+m)\log n)$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 3e5 + 5;

int n, m, par[N], d[N];

int get(int u) {
    if (u == par[u]) return u;
    int p = par[u];
    par[u] = get(p);
    d[u] += d[p];
    return par[u];
}

void solve() {
    cin >> n >> m;
    rep(i, 1, n) par[i] = i;
    while (m--) {
        int op, a, b;
        cin >> op >> a;
        if (op == 1) {
            cin >> b;
            par[a] = b;
            d[a] = 1;
        }
        else {
            get(a);
            cout << d[a] << endl;
        }
    }
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

Trong [Part 2]({% post_url 2026-09-26-voi-dsu-educational-part-2 %}) mình sẽ làm tiếp các bài về cây khung, đồ thị hai phía và DSU Rollback.
