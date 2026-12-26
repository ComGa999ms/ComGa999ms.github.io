---
title: "Educational DSU Contest Part 2"
date: 2026-09-26 20:27:00 +0700
categories: [Competitive Programing, Educational DSU Contest]
tags: [cp, graph, dsu]
math: true
image:
  path: /assets/img/posts/voi-dsu-part-2.png
  alt: Educational DSU Contest Part 2
  fit: contain
---

Ở [Part 1]({% post_url 2026-08-17-voi-dsu-educational-part-1 %}) mình đã viết lời giải cho các bài DSU cơ bản. Phần này mình sẽ làm tiếp các bài về cây khung, đồ thị hai phía và DSU Rollback.

Lý thuyết cần xem trước khi đọc

- [VNOI Wiki – Disjoint Set Union](https://wiki.vnoi.info/algo/data-structures/disjoint-set-union)
- [CP-Algorithms – Disjoint Set Union](https://cp-algorithms.com/data_structures/disjoint_set_union.html)
- [USACO Guide – Disjoint Set Union (C++)](https://usaco.guide/gold/dsu?lang=cpp)
- [VNOI Wiki – DSU Rollback](https://wiki.vnoi.info/algo/data-structures/dsu-rollback)
- [VNOI Wiki – Đồ thị hai phía](https://wiki.vnoi.info/algo/graph-theory/graph#%C4%91%E1%BB%93-th%E1%BB%8B-hai-ph%C3%ADa)

Link contest: [Educational DSU Contest Part 2 trên VNOJ](https://oj.vnoi.info/contest/dsu2)

## Cây khung nhỏ nhất

### Ý tưởng

Bài này mình dùng Kruskal. Sort các cạnh tăng dần theo trọng số rồi duyệt lần lượt từng cạnh $(u,v)$. Nếu $u,v$ thuộc 2 component khác nhau thì mình join lại và cộng trọng số cạnh đó vào đáp án.

Độ phức tạp: $O(m\log m)$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair <int, int>
#define p2i pair <int, pii>
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 2e5 + 5;

int n, m, par[N], sz[N];
p2i a[N];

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
    cin >> n >> m;
    rep(i, 1, m) {
        int u, v, w;
        cin >> u >> v >> w;
        a[i] = p2i(w, pii(u, v));
    }
    sort(a + 1, a + m + 1);

    rep(i, 1, n) {
        par[i] = i;
        sz[i] = 1;
    }
    int res = 0;
    rep(i, 1, m) {
        auto [w, e] = a[i];
        if (join(e.first, e.second)) res += w;
    }
    cout << res;
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

## Cây khung dày nhất

### Ý tưởng

Bài này mà lấy cây khung nhỏ nhất ở trên rồi trừ 2 cạnh lớn nhất với bé nhất là sai nha. Xét tam giác có trọng số 1, 2, 2. Kruskal lấy 1 và 2 thì hiệu bằng 1, trong khi lấy 2 cạnh trọng số 2 thì hiệu bằng 0.

Mình vẫn sort tăng nhưng lần này thử bỏ hết các cạnh đứng trước vị trí $l$. Sau đó thêm lần lượt từ $l$ tới khi đủ $n-1$ lần join thành công. Gọi vị trí vừa thêm là $r$, mình lấy $w_r-w_l$ cập nhật đáp án. Với cùng $l$ thì duyệt tiếp chỉ làm cho cận phải lớn hơn hoặc bằng hiện tại thôi.

Có thể cạnh $l$ bị bỏ qua, ví dụ nó là khuyên. Vậy hiệu mình tính có thể lớn hơn hiệu thật. Nhưng xét đúng lượt $l$ là vị trí cạnh đầu tiên của một cây tối ưu, tới cạnh cuối của cây đó thì chắc chắn đồ thị đã liên thông rồi. Mình sẽ dừng ở đó hoặc sớm hơn, nên không bị mất đáp án.

Nếu duyệt hết các cạnh từ $l$ tới $m$ mà đồ thị vẫn chưa liên thông thì mình dừng luôn vì tăng $l$ chỉ làm mất thêm cạnh. Nếu không tìm được cây khung thì in `NOT FOUND`.

Độ phức tạp: $O(mn + m^2\alpha(n))$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair <int, int>
#define p2i pair <int, pii>
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 1e4 + 5;
const int inf = 1e18 + 7;

int n, m, par[N], sz[N];
p2i a[N];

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
    cin >> n >> m;
    rep(i, 1, m) {
        int u, v, w;
        cin >> u >> v >> w;
        a[i] = p2i(w, pii(u, v));
    }
    sort(a + 1, a + m + 1);

    int res = inf;
    rep(l, 1, m) {
        if (l > 1 && a[l].first == a[l - 1].first) continue;
        rep(i, 1, n) {
            par[i] = i;
            sz[i] = 1;
        }

        int cnt = n;
        rep(r, l, m) {
            auto [w, e] = a[r];
            if (join(e.first, e.second)) --cnt;
            if (cnt == 1) {
                res = min(res, w - a[l].first);
                break;
            }
        }
        if (cnt > 1 || res == 0) break;
    }

    if (res == inf) cout << "NOT FOUND";
    else cout << res;
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

## Đổ xăng

### Ý tưởng

Do ở mỗi thành phố mình đều có thể đổ đầy bình nên với dung tích $x$ mình đi được qua tất cả các cạnh có trọng số không quá $x$.

Mình cần tìm $x$ nhỏ nhất sao cho các cạnh này tạo thành một đồ thị liên thông. Vậy mình chạy Kruskal như bài đầu và lấy trọng số của cạnh cuối cùng được chọn.

Độ phức tạp: $O(m\log m)$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair <int, int>
#define p2i pair <int, pii>
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 4e5 + 5;

int n, m, par[N], sz[N];
p2i a[N];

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
    cin >> n >> m;
    rep(i, 1, m) {
        int u, v, w;
        cin >> u >> v >> w;
        a[i] = p2i(w, pii(u, v));
    }
    sort(a + 1, a + m + 1);

    rep(i, 1, n) {
        par[i] = i;
        sz[i] = 1;
    }
    int res = 0;
    rep(i, 1, m) {
        auto [w, e] = a[i];
        if (join(e.first, e.second)) res = w;
    }
    cout << res;
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

## Họa Hóc

### Ý tưởng

Nếu chỉ sort các cạnh tăng dần theo chi phí rồi lần lượt xóa thì có thể làm đồ thị mất liên thông. Chẳng hạn nếu cạnh có chi phí nhỏ nhất là cầu thì mình vẫn phải giữ cạnh này lại.

Mình thử nghĩ ngược lại xem cạnh nào nên **giữ**. Cạnh càng mắc thì càng ngại xóa nên mình chạy Kruskal từ lớn xuống nhỏ để giữ một cây khung lớn nhất. Những cạnh join thất bại mình bỏ vô một vector, sau đó duyệt ngược vector này để mua từ rẻ tới mắc cho tới khi hết tiền.

Giả sử có một phương án xóa được $k$ cạnh. Mình xét lần lượt các cạnh mà Kruskal chọn. Nếu cạnh $e$ đang bị xóa thì mình cho nó lại vào đồ thị còn giữ. Hai đầu $e$ vốn đã đi tới nhau được nên sẽ có một chu trình.

Trên đường cũ có một cạnh $f$ đi ra khỏi component của một đầu $e$ tại lúc Kruskal chọn $e$. Cạnh $f$ chưa thuộc các cạnh đã chốt và có giá không quá $e$. Vậy đổi qua xóa $f$ thì vẫn liên thông, vẫn xóa được $k$ cạnh mà chi phí không tăng. Đổi hết một lượt thì giữ được nguyên cây của mình rồi.

Cuối cùng mình sort lại chỉ số các cạnh bị xóa theo thứ tự tăng dần rồi in ra.

Độ phức tạp: $O(m\log m)$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair <int, int>
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 1e5 + 5;

int n, m, s, par[N], sz[N];
int u[N], v[N];
pii a[N];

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
    cin >> n >> m >> s;
    rep(i, 1, n) {
        par[i] = i;
        sz[i] = 1;
    }
    rep(i, 1, m) {
        int w;
        cin >> u[i] >> v[i] >> w;
        a[i] = pii(w, i);
    }
    sort(a + 1, a + m + 1);

    vector<pii> b;
    for (int i = m; i >= 1; --i) {
        auto [w, id] = a[i];
        if (!join(u[id], v[id])) b.push_back(a[i]);
    }

    vector<int> res;
    reverse(b.begin(), b.end());
    for (auto [w, id] : b) {
        if (w > s) break;
        s -= w;
        res.push_back(id);
    }

    sort(res.begin(), res.end());
    cout << res.size();
    rep(i, 0, (int)res.size() - 1) {
        if (i == 0) cout << endl;
        else cout << " ";
        cout << res[i];
    }
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

## Trang trí cây thông

### Ý tưởng

Giả sử mình nối 1 với 2 rồi 2 với 3. Nếu 1 màu đỏ thì 2 xanh và 3 đỏ, còn nếu đổi 1 thành xanh thì 3 cũng xanh theo. Vậy mình đâu cần biết chính xác 1 màu gì, chỉ cần biết 1 và 3 **cùng hay khác màu** là đủ rồi.

Quy ước cùng màu là 0, khác màu là 1. Mình lưu `d[u]` là quan hệ màu giữa $u$ với cha nó. Đi qua 2 cạnh khác màu thì quay lại màu ban đầu, tức là $1 \oplus 1 = 0$. Vậy lúc nén đường đi mình làm y chang bài Trò con bò nhưng thay cộng bằng XOR.

Khúc dễ nhầm nhất là khi nối $u,v$ mình lại treo root $y$ vô root $x$. Lúc này $u,v$ phải khác màu, còn $x,y$ thì chưa chắc. Đi từ $u$ qua $x$, qua $y$ rồi tới $v$ thì mình có

$$
d_u \oplus d_y \oplus d_v = 1
$$

XOR hai vế với $d_u$ và $d_v$ thì ra `d[y] = d[u] ^ d[v] ^ 1`. Đổi hướng treo cũng không sao vì quan hệ màu có tính đối xứng.

Với truy vấn loại 1 nếu 2 đỉnh đã cùng component thì mình bỏ qua. Còn với loại 2 mình gọi find_set cho cả 2 đỉnh để cập nhật lại mảng d. Nếu khác component thì in `Merry Christmas!`, ngược lại chỉ cần kiểm tra `d[u] == d[v]`.

Độ phức tạp: $O(n+m\alpha(n))$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 1e5 + 5;

int n, m, par[N], sz[N], d[N];

int find_set(int u) {
    if (u == par[u]) return u;
    int p = par[u];
    par[u] = find_set(p);
    d[u] ^= d[p];
    return par[u];
}

bool join(int u, int v) {
    int x = find_set(u), y = find_set(v);
    if (x == y) return d[u] != d[v];

    if (sz[x] < sz[y]) swap(x, y);
    par[y] = x;
    d[y] = d[u] ^ d[v] ^ 1;
    sz[x] += sz[y];
    return true;
}

void solve() {
    cin >> n >> m;
    rep(i, 1, n) {
        par[i] = i;
        sz[i] = 1;
    }
    while (m--) {
        int op, u, v;
        cin >> op >> u >> v;
        if (op == 1) join(u, v);
        else {
            int x = find_set(u), y = find_set(v);
            if (x != y) cout << "Merry Christmas!" << endl;
            else {
                if (d[u] == d[v]) cout << "Yes" << endl;
                else cout << "No" << endl;
            }
        }
    }
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

## Thêm cạnh trên đồ thị

### Ý tưởng

Đồ thị hai phía thì mình tô được bằng 2 màu sao cho 2 đầu mỗi cạnh khác màu. Nghe giống bài cây thông rồi đó, có điều lần này 2 đỉnh cùng component mình không được bỏ qua nữa.

- Khác component thì luôn nối được vì cùng lắm mình đảo màu nguyên một bên. Các cạnh cũ bên đó vẫn có 2 đầu khác màu.
- Cùng component và khác màu thì cạnh mới thỏa sẵn.
- Cùng component và cùng màu thì đường đi cũ giữa 2 đỉnh có độ dài chẵn. Thêm cạnh này vô tạo ra chu trình lẻ, tới đây in chỉ số cạnh rồi dừng luôn.

Ví dụ thêm $(1,2),(2,3),(1,3)$ thì sau 2 cạnh đầu 1 với 3 bắt buộc cùng màu. Giờ có đảo màu cả component thì tụi nó vẫn cùng màu, nên đáp án là 3.

Ở đây hàm `join` trả về `false` khi cạnh vừa thêm làm đồ thị mất tính hai phía. Nếu duyệt hết các cạnh mà đồ thị vẫn là đồ thị hai phía thì in $-1$.

Độ phức tạp: $O(n+m\alpha(n))$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 3e5 + 5;

int n, m, par[N], sz[N], d[N];

int find_set(int u) {
    if (u == par[u]) return u;
    int p = par[u];
    par[u] = find_set(p);
    d[u] ^= d[p];
    return par[u];
}

bool join(int u, int v) {
    int x = find_set(u), y = find_set(v);
    if (x == y) return d[u] != d[v];

    if (sz[x] < sz[y]) swap(x, y);
    par[y] = x;
    d[y] = d[u] ^ d[v] ^ 1;
    sz[x] += sz[y];
    return true;
}

void solve() {
    cin >> n >> m;
    rep(i, 1, n) {
        par[i] = i;
        sz[i] = 1;
    }
    int res = -1;
    rep(i, 1, m) {
        int u, v;
        cin >> u >> v;
        if (!join(u, v)) {
            res = i;
            break;
        }
    }
    cout << res;
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

## DSU Rollback

### Ý tưởng

Mỗi lần join thành công, giả sử mình cho $v$ làm con của $u$ thì mình chỉ thay đổi `par[v]`, `sz[u]` và số lượng component. Để rollback mình chỉ cần lưu $v$ vào vector his.

Do mình rollback theo thứ tự ngược lại nên khi gỡ $v$ ra thì các lần join sau đó đều đã được hoàn tác. Lúc này $u$ chính là `par[v]` và `sz[v]` vẫn giữ nguyên giá trị lúc join. Mình cập nhật `sz[u] -= sz[v]`, gán lại `par[v] = v` rồi tăng số component lên 1.

Ở đây mình lưu ý một tí là **không nén đường đi** trong code này. Ví dụ 2 trỏ tới 1, sau checkpoint mình treo 1 vô 3. Nếu tìm root của 2 rồi nén cho 2 trỏ thẳng tới 3 thì lúc rollback mình chỉ gỡ 1 ra, còn 2 vẫn dính với 3. Muốn nén phải lưu cả mấy thay đổi đó nữa.

- persist thì lưu độ dài hiện tại của his.
- union cùng tập thì không đẩy gì vô his nhưng vẫn in số tập.
- rollback thì lấy mốc gần nhất, gỡ tới khi độ dài bằng mốc đó rồi bỏ mốc. Hai lần persist liên tiếp có thể lưu cùng một số nên nhớ giữ cả hai.

Độ phức tạp: $O(n+q\log n)$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 2e5 + 5;

int n, q;
int par[N], sz[N], cnt;
vector<int> his;

int find_set(int u) {
    if (u == par[u]) return u;
    return find_set(par[u]);
}

void join(int u, int v) {
    u = find_set(u);
    v = find_set(v);
    if (u == v) return;

    if (sz[u] < sz[v]) swap(u, v);
    his.push_back(v);
    par[v] = u;
    sz[u] += sz[v];
    --cnt;
}

void rollback(int pos) {
    while ((int)his.size() > pos) {
        int v = his.back();
        his.pop_back();
        int u = par[v];
        sz[u] -= sz[v];
        par[v] = v;
        ++cnt;
    }
}

void solve() {
    cin >> n >> q;
    cnt = n;
    rep(i, 1, n) {
        par[i] = i;
        sz[i] = 1;
    }
    vector<int> checkpoint;
    while (q--) {
        string op;
        cin >> op;
        if (op == "persist") {
            checkpoint.push_back(his.size());
            continue;
        }
        if (op == "union") {
            int u, v;
            cin >> u >> v;
            join(u, v);
        }
        else {
            rollback(checkpoint.back());
            checkpoint.pop_back();
        }
        cout << cnt << endl;
    }
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

## Xây cầu

### Ý tưởng

Mỗi truy vấn $[l,r]$ cho mình đúng các cạnh từ $l$ tới $r$, hỏi có bao nhiêu component. Làm trâu thì mỗi lần tạo lại DSU rồi join từ $l$ tới $r$. Mà nếu có 2 đoạn $[2,10000]$ và $[3,10001]$ thì gần như mình đang làm cùng một việc 2 lần.

Mình chia dãy cạnh thành các block độ dài $B = \lfloor\sqrt m\rfloor$, gom những câu hỏi có **đầu trái** cùng block lại. Giả sử block đang xét kết thúc ở $R$. Sort các câu hỏi trong nhóm theo $r$ tăng dần rồi tách như sau.

- Nếu $r \le R$ thì cả đoạn nằm trong block, cứ làm trâu rồi rollback về rỗng. Do đã sort nên mấy câu này được xử lý đầu tiên.
- Nếu $r > R$ thì tách thành $[l,R]$ và $[R+1,r]$. Phần bên phải có đầu trái cố định, còn $r$ chỉ tăng nên mình nối thêm rồi giữ luôn. Phần bên trái dài tối đa $B$, mình đánh dấu his, nối tạm, ghi đáp án rồi rollback về mốc vừa đánh dấu.

Ví dụ block $[1,4]$ có 2 câu hỏi $[2,7]$ và $[3,9]$. Câu đầu mình giữ cạnh 5, 6, 7 rồi thêm tạm 2, 3, 4. Trả lời xong gỡ phần tạm, vậy câu sau chỉ nối thêm 8, 9 vô bên phải rồi thêm tạm 3, 4. Cái hay là $l$ muốn nhảy qua nhảy lại kiểu gì cũng được.

Hết một block thì rollback về 0. Trong code mình lưu bộ $(r,l,id)$ để sort mặc định rồi trả kết quả theo id ban đầu.

Độ phức tạp: $O(n+k\log k+(m+k)\sqrt m\log n)$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair <int, int>
#define p2i pair <int, pii>
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 5e4 + 5;

int n, m, k, res[N];
pii a[N];
int par[N], sz[N], cnt;
vector<int> his;

int find_set(int u) {
    if (u == par[u]) return u;
    return find_set(par[u]);
}

void join(int u, int v) {
    u = find_set(u);
    v = find_set(v);
    if (u == v) return;

    if (sz[u] < sz[v]) swap(u, v);
    his.push_back(v);
    par[v] = u;
    sz[u] += sz[v];
    --cnt;
}

void rollback(int pos) {
    while ((int)his.size() > pos) {
        int v = his.back();
        his.pop_back();
        int u = par[v];
        sz[u] -= sz[v];
        par[v] = v;
        ++cnt;
    }
}

void solve() {
    cin >> n >> m;
    cnt = n;
    rep(i, 1, n) {
        par[i] = i;
        sz[i] = 1;
    }
    rep(i, 1, m) cin >> a[i].first >> a[i].second;

    int B = sqrt(m);
    vector<vector<p2i>> q((m + B - 1) / B);
    cin >> k;
    rep(i, 1, k) {
        int l, r;
        cin >> l >> r;
        q[(l - 1) / B].push_back(p2i(r, pii(l, i)));
    }

    rep(b, 0, (int)q.size() - 1) {
        int R = min(m, (b + 1) * B), cur = R;
        sort(q[b].begin(), q[b].end());
        for (auto [r, p] : q[b]) {
            auto [l, id] = p;
            while (cur < r) {
                ++cur;
                join(a[cur].first, a[cur].second);
            }

            int pos = his.size();
            rep(i, l, min(r, R)) join(a[i].first, a[i].second);
            res[id] = cnt;
            rollback(pos);
        }
        rollback(0);
    }

    rep(i, 1, k) cout << res[i] << endl;
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

## Dynamic Connectivity Offline

### Ý tưởng

Bài này có cả truy vấn thêm và xóa cạnh nên dù duyệt ngược như bài Cutting a graph mình vẫn phải xử lý thao tác xóa. Ở đây mình sẽ đọc hết các truy vấn trước để xác định khoảng thời gian tồn tại của từng cạnh.

Ví dụ có 6 thao tác như sau.

| Thời điểm | Thao tác | Các cạnh đang có |
| --- | --- | --- |
| 1 | `+ 1 2` | (1,2) |
| 2 | `?` | (1,2) |
| 3 | `+ 2 3` | (1,2), (2,3) |
| 4 | `?` | (1,2), (2,3) |
| 5 | `- 2 1` | (2,3) |
| 6 | `?` | (2,3) |

Vậy cạnh $(1,2)$ sống trên đoạn $[1,4]$, cạnh $(2,3)$ sống trên đoạn $[3,6]$. Nếu có 3 đỉnh thì 3 lần hỏi lần lượt in 2, 1, 2. Để ý ở thời điểm 5 mình cố tình nhập 2 trước 1, đồ thị vô hướng nên cần đưa đỉnh nhỏ về trước khi lưu vô map.

Để biết tại thời điểm $i$ có những cạnh nào đang tồn tại thì mình cần tìm các đoạn chứa $i$. Ở đây mình sẽ xây một cây segment tree trên các thời điểm từ 1 tới $m$. Mỗi lá ứng với một thao tác. Với cạnh được thêm lúc $l$ và xóa lúc $r$, mình update đoạn $[l,r-1]$. Cạnh nào tới cuối chưa xóa thì update tới $m$. Mỗi node lưu danh sách **id lần thêm** của những cạnh phủ trọn đoạn đó và mình dừng update ngay khi đã phủ trọn.

Mình gọi `get(1, 1, m)` để duyệt cây. Vừa vô node thì lưu lại độ dài his và nối hết các cạnh trong node. Nếu đang ở lá có dấu hỏi thì in cnt. Trước khi đi ra mình rollback về mốc lúc mới vô để những cạnh riêng của nhánh trái không ảnh hưởng tới nhánh phải.

Mỗi khoảng tồn tại được tách thành mấy đoạn con rời nhau trên cây. Nếu thời điểm đang hỏi nằm trong khoảng đó thì đúng một đoạn con chứa nó, mà node của đoạn này chắc chắn nằm trên đường từ root tới lá. Các cạnh hết hạn thì không có node nào trên đường đó. Vậy DSU ở lá chính xác là đồ thị mình cần hỏi.

Ví dụ ở trên mình gọi `update(1, 1, 6, 1, 4, 1)` cho cạnh $(1,2)$. Đoạn $[1,3]$ nằm hoàn toàn trong $[1,4]$ nên mình lưu 1 vào node quản lý đoạn này rồi dừng ở nhánh trái. Còn với nhánh phải $[4,6]$ thì mình tiếp tục đệ quy xuống tới lá $[4,4]$ và lưu 1 ở đó. Như vậy khi hàm `get` duyệt tới các lá từ 1 tới 4 thì cạnh $(1,2)$ đều đã được thêm vào DSU.

Đề cho phép $m=0$ nên trường hợp đó mình kết thúc luôn.

Độ phức tạp: $O(n+m\log m\log n)$

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair <int, int>
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define endl "\n"

using namespace std;

const int N = 3e5 + 5;

int n, m;
pii a[N];
bool ask[N];
vector<int> st[4 * N];
int par[N], sz[N], cnt;
vector<int> his;

int find_set(int u) {
    if (u == par[u]) return u;
    return find_set(par[u]);
}

void join(int u, int v) {
    u = find_set(u);
    v = find_set(v);
    if (u == v) return;

    if (sz[u] < sz[v]) swap(u, v);
    his.push_back(v);
    par[v] = u;
    sz[u] += sz[v];
    --cnt;
}

void rollback(int pos) {
    while ((int)his.size() > pos) {
        int v = his.back();
        his.pop_back();
        int u = par[v];
        sz[u] -= sz[v];
        par[v] = v;
        ++cnt;
    }
}

void update(int id, int l, int r, int u, int v, int val) {
    if (r < u || v < l) return;
    if (u <= l && r <= v) {
        st[id].push_back(val);
        return;
    }

    int mid = (l + r) / 2;
    update(id * 2, l, mid, u, v, val);
    update(id * 2 + 1, mid + 1, r, u, v, val);
}

void get(int id, int l, int r) {
    int pos = his.size();
    for (int i : st[id]) join(a[i].first, a[i].second);

    if (l == r) {
        if (ask[l]) cout << cnt << endl;
        rollback(pos);
        return;
    }

    int mid = (l + r) / 2;
    get(id * 2, l, mid);
    get(id * 2 + 1, mid + 1, r);
    rollback(pos);
}

void solve() {
    cin >> n >> m;
    if (m == 0) return;
    cnt = n;
    rep(i, 1, n) {
        par[i] = i;
        sz[i] = 1;
    }

    map<pii, int> pos;
    rep(i, 1, m) {
        char op;
        cin >> op;
        if (op == '?') {
            ask[i] = true;
            continue;
        }

        int u, v;
        cin >> u >> v;
        if (u > v) swap(u, v);
        pii e = pii(u, v);
        if (op == '+') {
            pos[e] = i;
            a[i] = e;
        }
        else {
            int l = pos[e];
            update(1, 1, m, l, i - 1, l);
            pos.erase(e);
        }
    }

    for (auto [e, l] : pos) update(1, 1, m, l, m, l);
    get(1, 1, m);
}

signed main() {
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

Như vậy ở bài Cutting a graph mình có thể đảo ngược các truy vấn do đề chỉ cho xóa cạnh. Còn ở bài này mình dùng segment tree để chia khoảng thời gian tồn tại của mỗi cạnh thành các đoạn nhỏ, sau đó dùng DSU Rollback để trả lại trạng thái ban đầu mỗi khi duyệt xong một đoạn.
