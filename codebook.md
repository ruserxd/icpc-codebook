## 1. Template 與工具

<!-- id:template -->
```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using pii = pair<int, int>;
#define all(x) (x).begin(), (x).end()

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int T = 1;
    // cin >> T;
    while (T--) {
    }
}
```

**編譯（除錯用）**

```bash
g++ -std=c++17 -O2 -Wall -Wextra -g -fsanitize=address,undefined a.cpp -o a
```

**對拍腳本**（`gen.py` 產生測資，`brute` 為暴力解）

```bash
for i in $(seq 1 1000); do
  python3 gen.py $i > in; ./a < in > o1; ./brute < in > o2
  cmp -s o1 o2 || { echo "diff on $i"; cat in; break; }
done
```

<!-- id:misc_utils -->
```cpp
// __int128 輸出
void print128(__int128 x) {
    if (x < 0) { putchar('-'); x = -x; }
    if (x >= 10) print128(x / 10);
    putchar('0' + (int)(x % 10));
}
// 正確處理負數的取整除法
ll floordiv(ll a, ll b) { return a / b - ((a % b != 0) && ((a < 0) != (b < 0))); }
ll ceildiv(ll a, ll b) { return a / b + ((a % b != 0) && ((a < 0) == (b < 0))); }
// 精確整數平方根
ll isqrt(ll n) {
    ll r = sqrtl((long double)n);
    while (r * r > n) r--;
    while ((r + 1) * (r + 1) <= n) r++;
    return r;
}
// 亂數
mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
ll rnd(ll l, ll r) { return uniform_int_distribution<ll>(l, r)(rng); }
```

**位元運算**：`__builtin_popcountll(x)` 1 的個數；`__builtin_ctzll(x)` 尾端 0 個數；`__lg(x)` 最高位位置；`x & -x` 最低位的 1；枚舉子集 `for (int s = m; s; s = (s - 1) & m)`。

**Python 備援**（大數）：`import sys; data = sys.stdin.buffer.read().split()`；遞迴記得 `sys.setrecursionlimit(1 << 25)`。

---

## 2. 基礎技巧

<!-- id:basics -->
```cpp
// 二分搜：回傳 [lo, hi] 中第一個 ok(x) 為 true 的 x（ok 為 F..FT..T）
// 若全部為 false 回傳 hi + 1
template <class F> ll first_true(ll lo, ll hi, F ok) {
    hi++;
    while (lo < hi) {
        ll mid = lo + (hi - lo) / 2;
        if (ok(mid)) hi = mid; else lo = mid + 1;
    }
    return lo;
}
// 實數二分：固定跑 100 次
template <class F> double bs_real(double lo, double hi, F ok) {
    for (int it = 0; it < 100; it++) {
        double mid = (lo + hi) / 2;
        if (ok(mid)) hi = mid; else lo = mid;
    }
    return lo;
}
// 離散化：回傳排序去重後的值，查詢用 lower_bound
vector<ll> compress(vector<ll> v) {
    sort(all(v)); v.erase(unique(all(v)), v.end());
    return v;
}
int idx_of(const vector<ll>& xs, ll x) { return lower_bound(all(xs), x) - xs.begin(); }

// 二維前綴和（1-indexed），sum of (x1..x2, y1..y2)
struct Prefix2D {
    vector<vector<ll>> s;
    Prefix2D(const vector<vector<ll>>& a) {  // a 為 0-indexed n x m
        int n = a.size(), m = a[0].size();
        s.assign(n + 1, vector<ll>(m + 1, 0));
        for (int i = 1; i <= n; i++)
            for (int j = 1; j <= m; j++)
                s[i][j] = a[i - 1][j - 1] + s[i - 1][j] + s[i][j - 1] - s[i - 1][j - 1];
    }
    ll query(int x1, int y1, int x2, int y2) {  // 1-indexed 含端點
        return s[x2][y2] - s[x1 - 1][y2] - s[x2][y1 - 1] + s[x1 - 1][y1 - 1];
    }
};
// 一維差分：區間 [l, r] 加 v → d[l] += v, d[r+1] -= v，最後做前綴和
// 二維差分：d[x1][y1]+=v, d[x1][y2+1]-=v, d[x2+1][y1]-=v, d[x2+1][y2+1]+=v

// 滑動視窗最大值（單調佇列），回傳每個長度 k 視窗的最大值
vector<ll> window_max(const vector<ll>& a, int k) {
    deque<int> dq; vector<ll> res;
    for (int i = 0; i < (int)a.size(); i++) {
        while (!dq.empty() && a[dq.back()] <= a[i]) dq.pop_back();
        dq.push_back(i);
        if (dq.front() <= i - k) dq.pop_front();
        if (i >= k - 1) res.push_back(a[dq.front()]);
    }
    return res;
}
// 單調堆疊：每個元素左邊第一個比它小的位置（沒有則 -1）
vector<int> prev_smaller(const vector<ll>& a) {
    vector<int> res(a.size()), st;
    for (int i = 0; i < (int)a.size(); i++) {
        while (!st.empty() && a[st.back()] >= a[i]) st.pop_back();
        res[i] = st.empty() ? -1 : st.back();
        st.push_back(i);
    }
    return res;
}
```

**雙指標**：右端點 `r` 往右推，左端點 `l` 只在條件不成立時往右移，總共 O(n)。適用於「最長 / 最短符合條件的子陣列」且條件具單調性。

<!-- id:ternary -->
```cpp
// 三分搜：整數單峰（先嚴格遞增、後非遞增）回傳最大值位置
template <class F> ll peak_int(ll lo, ll hi, F f) {
    while (lo < hi) {
        ll mid = lo + (hi - lo) / 2;
        if (f(mid) < f(mid + 1)) lo = mid + 1; else hi = mid;
    }
    return lo;
}
// 實數凸函數求最小值（求最大值把比較反過來）；二維可巢狀兩層三分
template <class F> double ternary_min(double lo, double hi, F f) {
    for (int it = 0; it < 200; it++) {
        double m1 = lo + (hi - lo) / 3, m2 = hi - (hi - lo) / 3;
        if (f(m1) < f(m2)) hi = m2; else lo = m1;
    }
    return (lo + hi) / 2;
}
```

---

## 3. 資料結構

<!-- id:dsu -->
```cpp
struct DSU {
    vector<int> p, sz;
    DSU(int n) : p(n), sz(n, 1) { iota(all(p), 0); }
    int find(int x) { while (x != p[x]) x = p[x] = p[p[x]]; return x; }
    bool unite(int a, int b) {
        a = find(a); b = find(b);
        if (a == b) return false;
        if (sz[a] < sz[b]) swap(a, b);
        p[b] = a; sz[a] += sz[b];
        return true;
    }
    bool same(int a, int b) { return find(a) == find(b); }
};
```

<!-- id:wdsu -->
```cpp
// 帶權並查集：維護 d[x] = val[x] − val[p[x]]，判斷「val[x] − val[y] = w」這類條件是否矛盾
// 只需奇偶（同組 / 不同組）時，把 + − 改成 XOR
struct WDSU {
    vector<int> p, sz; vector<ll> d;
    WDSU(int n) : p(n), sz(n, 1), d(n, 0) { iota(all(p), 0); }
    int find(int x) {
        if (p[x] == x) return x;
        int r = find(p[x]); d[x] += d[p[x]]; p[x] = r;
        return r;
    }
    bool unite(int x, int y, ll w) {  // 加入條件 val[x] − val[y] = w；矛盾回傳 false
        int rx = find(x), ry = find(y);
        if (rx == ry) return d[x] - d[y] == w;
        ll k = w - d[x] + d[y];  // val[rx] − val[ry] = k
        if (sz[rx] > sz[ry]) { swap(rx, ry); k = -k; }
        p[rx] = ry; d[rx] = k; sz[ry] += sz[rx];
        return true;
    }
    ll diff(int x, int y) { find(x); find(y); return d[x] - d[y]; }  // 須先確認同一集合
};
```

<!-- id:bit -->
```cpp
// Fenwick Tree，1-indexed
struct BIT {
    int n; vector<ll> t;
    BIT(int n) : n(n), t(n + 1, 0) {}
    void add(int i, ll v) { for (; i <= n; i += i & -i) t[i] += v; }
    ll sum(int i) { ll s = 0; for (; i > 0; i -= i & -i) s += t[i]; return s; }
    ll sum(int l, int r) { return sum(r) - sum(l - 1); }
    // 最小的 i 使 sum(i) >= k（所有值非負時才正確）；不存在回傳 n+1
    int lower_bound(ll k) {
        int pos = 0;
        for (int pw = 1 << __lg(n); pw; pw >>= 1)
            if (pos + pw <= n && t[pos + pw] < k) { pos += pw; k -= t[pos]; }
        return pos + 1;
    }
};
// 區間加、單點查：對差分陣列用 BIT，add(l, v), add(r+1, -v)，查 sum(i)
// 逆序數：由左到右，ans += i - sum(a[i])，再 add(a[i], 1)（值需先離散化）
```

<!-- id:segtree -->
```cpp
// 懶標線段樹：區間加值、區間和、區間最小值，0-indexed 閉區間
struct Seg {
    int n; vector<ll> sm, mn, lz;
    Seg(int n) : n(n), sm(4 * n), mn(4 * n), lz(4 * n) {}
    void pull(int o) { sm[o] = sm[o*2] + sm[o*2+1]; mn[o] = min(mn[o*2], mn[o*2+1]); }
    void app(int o, int l, int r, ll v) { sm[o] += v * (r - l + 1); mn[o] += v; lz[o] += v; }
    void push(int o, int l, int r) {
        if (!lz[o]) return;
        int m = (l + r) / 2;
        app(o*2, l, m, lz[o]); app(o*2+1, m + 1, r, lz[o]); lz[o] = 0;
    }
    void build(int o, int l, int r, const vector<ll>& a) {
        if (l == r) { sm[o] = mn[o] = a[l]; return; }
        int m = (l + r) / 2;
        build(o*2, l, m, a); build(o*2+1, m + 1, r, a); pull(o);
    }
    void upd(int o, int l, int r, int ql, int qr, ll v) {
        if (qr < l || r < ql) return;
        if (ql <= l && r <= qr) { app(o, l, r, v); return; }
        push(o, l, r); int m = (l + r) / 2;
        upd(o*2, l, m, ql, qr, v); upd(o*2+1, m + 1, r, ql, qr, v); pull(o);
    }
    ll qs(int o, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return 0;
        if (ql <= l && r <= qr) return sm[o];
        push(o, l, r); int m = (l + r) / 2;
        return qs(o*2, l, m, ql, qr) + qs(o*2+1, m + 1, r, ql, qr);
    }
    ll qm(int o, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return LLONG_MAX;
        if (ql <= l && r <= qr) return mn[o];
        push(o, l, r); int m = (l + r) / 2;
        return min(qm(o*2, l, m, ql, qr), qm(o*2+1, m + 1, r, ql, qr));
    }
    void build(const vector<ll>& a) { build(1, 0, n - 1, a); }
    void add(int l, int r, ll v) { upd(1, 0, n - 1, l, r, v); }
    ll sum(int l, int r) { return qs(1, 0, n - 1, l, r); }
    ll getmin(int l, int r) { return qm(1, 0, n - 1, l, r); }
};
// 改成「區間賦值」：lz 另存 flag，app 時直接覆蓋 sm = v*(len), mn = v
```

<!-- id:segdesc -->
```cpp
// 線段樹上二分（接 §3 Seg）：[ql, qr] 中第一個 a[i] ≤ h 的位置，沒有回傳 -1
// 要找「第一個 ≥ h」：值取負後存進 Seg（加值也取負），改找 ≤ −h
int first_leq(Seg& s, int o, int l, int r, int ql, int qr, ll h) {
    if (qr < l || r < ql || s.mn[o] > h) return -1;
    if (l == r) return l;
    s.push(o, l, r); int m = (l + r) / 2;
    int res = first_leq(s, o * 2, l, m, ql, qr, h);
    return res != -1 ? res : first_leq(s, o * 2 + 1, m + 1, r, ql, qr, h);
}
// 呼叫：first_leq(seg, 1, 0, n - 1, ql, qr, h)
```

<!-- id:segmerge -->
```cpp
// 自訂節點合併：區間最大子段和（單點修改），非遞迴線段樹，0-indexed
struct Node { ll sum, pre, suf, best; };
const ll NEG = LLONG_MIN / 4;
Node mk(ll v) { return {v, v, v, v}; }
Node merge(const Node& a, const Node& b) {
    return {a.sum + b.sum, max(a.pre, a.sum + b.pre), max(b.suf, b.sum + a.suf),
            max({a.best, b.best, a.suf + b.pre})};
}
struct SegM {
    int n; vector<Node> t;
    SegM(const vector<ll>& a) : n(a.size()), t(2 * n) {
        for (int i = 0; i < n; i++) t[n + i] = mk(a[i]);
        for (int i = n - 1; i > 0; i--) t[i] = merge(t[2 * i], t[2 * i + 1]);
    }
    void set(int i, ll v) {
        i += n; t[i] = mk(v);
        for (i >>= 1; i >= 1; i >>= 1) t[i] = merge(t[2 * i], t[2 * i + 1]);
    }
    Node query(int l, int r) {  // [l, r]，左右分開累積，所以不可交換的合併也正確
        Node L = {0, NEG, NEG, NEG}, R = L;
        for (l += n, r += n + 1; l < r; l >>= 1, r >>= 1) {
            if (l & 1) L = merge(L, t[l++]);
            if (r & 1) R = merge(t[--r], R);
        }
        return merge(L, R);
    }
};
// 區間賦值版：懶標存 x，長度 len 的節點 = {x·len, m, m, m}，其中 m = (x > 0 ? x·len : x)
```

**離線 DSU**：「只用權重 ≥ x 的邊時 u、v 是否連通」→ 邊與詢問都依權重由大到小排序，先加入權重夠大的邊再回答詢問。

<!-- id:sparse -->
```cpp
// Sparse Table：靜態區間最小值 O(1) 查詢
struct Sparse {
    vector<vector<ll>> t;
    Sparse(const vector<ll>& a) {
        int n = a.size(), K = __lg(n) + 1;
        t.assign(K, a);
        for (int k = 1; k < K; k++)
            for (int i = 0; i + (1 << k) <= n; i++)
                t[k][i] = min(t[k-1][i], t[k-1][i + (1 << (k-1))]);
    }
    ll query(int l, int r) {  // [l, r]
        int k = __lg(r - l + 1);
        return min(t[k][l], t[k][r - (1 << k) + 1]);
    }
};
```

<!-- id:pbds -->
```cpp
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>
using namespace __gnu_pbds;
template <class T>
using ordered_set = tree<T, null_type, less<T>, rb_tree_tag, tree_order_statistics_node_update>;
// s.find_by_order(k)：第 k 小（0-based）的 iterator
// s.order_of_key(x)：嚴格小於 x 的個數
// 允許重複值：存 pair<值, 唯一 id>
// 注意：常數大，n = 10^6 可能 TLE，能用 BIT + 離散化就用 BIT
```

<!-- id:xorbasis -->
```cpp
// 線性基（XOR basis）：子集 XOR 最大值、判斷某值能否被 XOR 出來
struct XorBasis {
    ll b[61] = {};
    bool insert(ll x) {
        for (int i = 60; i >= 0; i--) if (x >> i & 1) {
            if (!b[i]) { b[i] = x; return true; }
            x ^= b[i];
        }
        return false;  // x 可被現有基底表示
    }
    ll max_xor() { ll r = 0; for (int i = 60; i >= 0; i--) r = max(r, r ^ b[i]); return r; }
};
```

**Sparse Table 變形**：把 `min` 換成 `gcd`、`max`、`&`、`|` 也能 O(1) 查詢（只要 `f(x, x) = x`）。

**線段樹變形**：區間翻轉 0/1 → `sm = len − sm; lz ^= 1`；區間賦值 → 另存 `bool has` 與賦值 `val`，下推時覆蓋子節點且清掉子節點的加值懶標。

<!-- id:subgcd -->
```cpp
// 以 i 為右端點的子陣列 gcd 最多只有 O(log V) 種值
// 回傳每個 gcd 值對應的子陣列個數，O(n log^2 V)
map<ll, ll> count_subarray_gcd(const vector<ll>& a) {
    map<ll, ll> res;
    vector<pair<ll, ll>> cur;  // {gcd 值, 以 i 結尾且 gcd 為此值的子陣列數}
    for (ll x : a) {
        vector<pair<ll, ll>> nxt = {{x, 1}};
        for (auto [g, c] : cur) {
            ll ng = gcd(g, x);
            if (nxt.back().first == ng) nxt.back().second += c;
            else nxt.push_back({ng, c});
        }
        cur = nxt;
        for (auto [g, c] : cur) res[g] += c;
    }
    return res;
}
```

<!-- id:lichao -->
```cpp
// 李超線段樹：插入直線 y = kx + m，查詢整數 x 處的最小值（求最大值：k, m 取負）
// 用於斜率優化 DP：dp[i] = min_j (k_j * x_i + m_j) + c_i
struct LiChao {
    static constexpr ll INF = 4e18;
    struct Line { ll k, m; ll f(ll x) const { return k * x + m; } };
    struct Node { Line ln; int l = -1, r = -1; };
    vector<Node> t; ll lo, hi;
    LiChao(ll lo, ll hi) : lo(lo), hi(hi) { t.push_back({{0, INF}}); }
    int child(int o, bool right) {  // 不可回傳 t[o] 的參考：push_back 會使其失效
        int c = right ? t[o].r : t[o].l;
        if (c < 0) { c = t.size(); t.push_back({{0, INF}}); (right ? t[o].r : t[o].l) = c; }
        return c;
    }
    void add(Line nw, int o, ll l, ll r) {
        ll m = l + (r - l) / 2;
        bool lef = nw.f(l) < t[o].ln.f(l), mid = nw.f(m) < t[o].ln.f(m);
        if (mid) swap(t[o].ln, nw);
        if (l == r) return;
        if (lef != mid) add(nw, child(o, false), l, m);
        else add(nw, child(o, true), m + 1, r);
    }
    void add(ll k, ll m) { add({k, m}, 0, lo, hi); }
    ll query(ll x) {
        ll res = INF, l = lo, r = hi; int o = 0;
        while (o >= 0) {
            res = min(res, t[o].ln.f(x));
            if (l == r) break;
            ll m = l + (r - l) / 2;
            if (x <= m) { o = t[o].l; r = m; } else { o = t[o].r; l = m + 1; }
        }
        return res;
    }
};
```

---

## 4. 圖論

<!-- id:grid_bfs -->
```cpp
const int dx[] = {1, -1, 0, 0, 1, 1, -1, -1};
const int dy[] = {0, 0, 1, -1, 1, -1, 1, -1};  // 前 4 個為四方向
// 網格 BFS：'#' 為牆，回傳從 (sx, sy) 到各格的最短步數（-1 表示到不了）
vector<vector<int>> grid_bfs(const vector<string>& g, int sx, int sy) {
    int n = g.size(), m = g[0].size();
    vector<vector<int>> d(n, vector<int>(m, -1));
    queue<pii> q; q.push({sx, sy}); d[sx][sy] = 0;
    while (!q.empty()) {
        auto [x, y] = q.front(); q.pop();
        for (int k = 0; k < 4; k++) {
            int nx = x + dx[k], ny = y + dy[k];
            if (nx < 0 || ny < 0 || nx >= n || ny >= m) continue;
            if (g[nx][ny] == '#' || d[nx][ny] != -1) continue;
            d[nx][ny] = d[x][y] + 1; q.push({nx, ny});
        }
    }
    return d;
}
```

**BFS 加狀態**：例如「同方向最多連走 k 步」→ 狀態為 `(x, y, 方向, 已連走步數)`，`dist` 開成多維陣列。多源 BFS：一開始把所有起點都放進 queue。

<!-- id:shortest -->
```cpp
using Graph = vector<vector<pair<int, ll>>>;  // g[u] = {(v, w)}
// Dijkstra（邊權非負）
vector<ll> dijkstra(const Graph& g, int s) {
    vector<ll> d(g.size(), LLONG_MAX);
    priority_queue<pair<ll, int>, vector<pair<ll, int>>, greater<>> pq;
    d[s] = 0; pq.push({0, s});
    while (!pq.empty()) {
        auto [du, u] = pq.top(); pq.pop();
        if (du != d[u]) continue;
        for (auto [v, w] : g[u])
            if (d[u] + w < d[v]) { d[v] = d[u] + w; pq.push({d[v], v}); }
    }
    return d;
}
// 0-1 BFS（邊權只有 0 或 1）
vector<ll> bfs01(const Graph& g, int s) {
    vector<ll> d(g.size(), LLONG_MAX); deque<int> dq;
    d[s] = 0; dq.push_back(s);
    while (!dq.empty()) {
        int u = dq.front(); dq.pop_front();
        for (auto [v, w] : g[u]) if (d[u] + w < d[v]) {
            d[v] = d[u] + w;
            if (w == 0) dq.push_front(v); else dq.push_back(v);
        }
    }
    return d;
}
// Bellman-Ford：可處理負邊；回傳 false 表示從 s 可走到負環
bool bellman_ford(int n, const vector<array<ll, 3>>& edges, int s, vector<ll>& d) {
    const ll INF = LLONG_MAX / 4;
    d.assign(n, INF); d[s] = 0;
    for (int it = 0; it < n; it++) {
        bool changed = false;
        for (auto [u, v, w] : edges)
            if (d[u] < INF && d[u] + w < d[v]) { d[v] = d[u] + w; changed = true; }
        if (!changed) return true;
        if (it == n - 1) return false;
    }
    return true;
}
// Floyd-Warshall：d[i][i] = 0，無邊為 INF；d[i][i] < 0 表示 i 在負環上
void floyd(vector<vector<ll>>& d) {
    int n = d.size(); const ll INF = LLONG_MAX / 4;
    for (int k = 0; k < n; k++) for (int i = 0; i < n; i++) if (d[i][k] < INF)
        for (int j = 0; j < n; j++) if (d[k][j] < INF)
            d[i][j] = min(d[i][j], d[i][k] + d[k][j]);
}
```

<!-- id:dcount -->
```cpp
// 最短路計數（邊權須 > 0）：cnt[v] = s→v 最短路條數 mod M；比大小用原始距離，計數才取模
// 邊 (u, v, w) 落在某條 s→t 最短路上 ⇔ ds[u] + w + dt[v] == ds[t]（dt 在反向圖上跑）
using WG = vector<vector<pair<int, ll>>>;
pair<vector<ll>, vector<ll>> dijkstra_count(const WG& g, int s, ll M) {
    int n = g.size(); vector<ll> d(n, LLONG_MAX), cnt(n, 0);
    priority_queue<pair<ll, int>, vector<pair<ll, int>>, greater<>> pq;
    d[s] = 0; cnt[s] = 1 % M; pq.push({0, s});
    while (!pq.empty()) {
        auto [du, u] = pq.top(); pq.pop();
        if (du != d[u]) continue;
        for (auto [v, w] : g[u]) {
            if (d[u] + w < d[v]) { d[v] = d[u] + w; cnt[v] = cnt[u]; pq.push({d[v], v}); }
            else if (d[u] + w == d[v]) cnt[v] = (cnt[v] + cnt[u]) % M;
        }
    }
    return {d, cnt};
}
```

<!-- id:topo_mst -->
```cpp
// 拓樸排序（Kahn）；回傳大小 < n 表示有環
vector<int> topo_sort(const vector<vector<int>>& g) {
    int n = g.size(); vector<int> indeg(n), order;
    for (int u = 0; u < n; u++) for (int v : g[u]) indeg[v]++;
    queue<int> q;
    for (int i = 0; i < n; i++) if (!indeg[i]) q.push(i);
    while (!q.empty()) {
        int u = q.front(); q.pop(); order.push_back(u);
        for (int v : g[u]) if (--indeg[v] == 0) q.push(v);
    }
    return order;
}
// Kruskal 最小生成樹：edges = {w, u, v}；回傳總權重（不連通時回傳 -1）
ll kruskal(int n, vector<array<ll, 3>> edges) {
    sort(all(edges));
    vector<int> p(n); iota(all(p), 0);
    function<int(int)> f = [&](int x) { return p[x] == x ? x : p[x] = f(p[x]); };
    ll total = 0; int used = 0;
    for (auto [w, u, v] : edges) {
        int a = f(u), b = f(v);
        if (a != b) { p[a] = b; total += w; used++; }
    }
    return used == n - 1 ? total : -1;
}
```

**DAG 最長路 / 關鍵路徑**：依拓樸序做 `dp[v] = max(dp[u] + w)`；要判斷最長路是否唯一，另外記 `cnt[v]`（相等時累加、更大時覆蓋），並記 `prv[v]` 重建路徑。

<!-- id:prim -->
```cpp
// Prim O(n^2)：稠密圖 / 完全圖（n ≤ 5000）用，w[i][j] 無邊時設 INF；不連通回傳 -1
ll prim(const vector<vector<ll>>& w) {
    int n = w.size(); const ll INF = LLONG_MAX / 4;
    vector<ll> d(n, INF); vector<bool> in(n, false);
    d[0] = 0; ll total = 0;
    for (int it = 0; it < n; it++) {
        int u = -1;
        for (int v = 0; v < n; v++) if (!in[v] && (u < 0 || d[v] < d[u])) u = v;
        if (d[u] >= INF) return -1;
        in[u] = true; total += d[u];
        for (int v = 0; v < n; v++) if (!in[v]) d[v] = min(d[v], w[u][v]);
    }
    return total;
}
```

<!-- id:euler -->
```cpp
// 尤拉路徑（Hierholzer）：回傳經過的點序列（長度 = 邊數 + 1），不存在回傳空 vector
// 無向：奇度點 0 或 2 個
// 有向：所有點 out = in，或恰一點 out = in + 1（起點）、一點 in = out + 1
// 另外所有「有邊的點」必須連通（程式最後以路徑長度檢查）
vector<int> euler_path(int n, const vector<pii>& edges, bool directed) {
    int m = edges.size();
    vector<vector<pii>> g(n); vector<int> deg(n, 0);
    for (int i = 0; i < m; i++) {
        auto [u, v] = edges[i];
        g[u].push_back({v, i});
        if (directed) { deg[u]++; deg[v]--; }
        else { g[v].push_back({u, i}); deg[u]++; deg[v]++; }
    }
    int start = m ? edges[0].first : 0, odd = 0, plus = 0, minus = 0;
    for (int i = 0; i < n; i++) {
        if (directed) {
            if (deg[i] == 1) { plus++; start = i; }
            else if (deg[i] == -1) minus++;
            else if (deg[i] != 0) return {};
        } else if (deg[i] % 2) { odd++; start = i; }
    }
    if (directed ? (plus > 1 || plus != minus) : (odd != 0 && odd != 2)) return {};
    vector<int> it(n, 0), path, st = {start}; vector<char> used(m, 0);
    while (!st.empty()) {
        int u = st.back();
        while (it[u] < (int)g[u].size() && used[g[u][it[u]].second]) it[u]++;
        if (it[u] == (int)g[u].size()) { path.push_back(u); st.pop_back(); }
        else { auto [v, id] = g[u][it[u]]; used[id] = 1; st.push_back(v); }
    }
    if ((int)path.size() != m + 1) return {};
    reverse(all(path));
    return path;
}
```

**樹的技巧**：樹直徑 = 從任一點 BFS 到最遠點 A，再從 A BFS 到最遠點 B，dist(A, B) 即為直徑。子樹查詢 → Euler tour（進入時間 `tin`、離開時間 `tout`），子樹 = 區間 `[tin, tout]`，再套 BIT / 線段樹。

<!-- id:reroot -->
```cpp
// 換根 DP 範例：對每個點 u 求 Σ_v dist(u, v)，O(n)，迭代不怕深樹
// 套路：先由下往上算子樹答案 down，再由上往下用「父親答案扣掉此子樹的貢獻」推出每個點
// 運算不可逆（例如 max）時，對每個點的子節點預處理前綴 / 後綴合併
vector<ll> sum_dist_all(const vector<vector<int>>& g) {
    int n = g.size();
    vector<int> order = {0}, par(n, -1); vector<ll> sz(n, 1), down(n, 0), ans(n, 0);
    for (size_t i = 0; i < order.size(); i++)
        for (int v : g[order[i]])
            if (v != par[order[i]]) { par[v] = order[i]; order.push_back(v); }
    for (int i = n - 1; i > 0; i--) {
        int u = order[i];
        sz[par[u]] += sz[u]; down[par[u]] += down[u] + sz[u];
    }
    ans[0] = down[0];
    for (int i = 1; i < n; i++) {
        int u = order[i];
        ans[u] = ans[par[u]] - sz[u] + (n - sz[u]);
    }
    return ans;
}
```

<!-- id:lca -->
```cpp
// LCA（倍增），用 BFS 建表避免遞迴過深
struct LCA {
    int n, LOG; vector<vector<int>> up, g; vector<int> dep;
    LCA(int n) : n(n), LOG(__lg(max(n, 1)) + 1), up(LOG, vector<int>(n)), g(n), dep(n) {}
    void add(int u, int v) { g[u].push_back(v); g[v].push_back(u); }
    void build(int root = 0) {
        vector<int> q = {root}; vector<bool> vis(n); vis[root] = true; up[0][root] = root;
        for (size_t i = 0; i < q.size(); i++) {
            int u = q[i];
            for (int v : g[u]) if (!vis[v]) {
                vis[v] = true; dep[v] = dep[u] + 1; up[0][v] = u; q.push_back(v);
            }
        }
        for (int k = 1; k < LOG; k++)
            for (int v = 0; v < n; v++) up[k][v] = up[k-1][up[k-1][v]];
    }
    int lca(int a, int b) {
        if (dep[a] < dep[b]) swap(a, b);
        int d = dep[a] - dep[b];
        for (int k = 0; k < LOG; k++) if (d >> k & 1) a = up[k][a];
        if (a == b) return a;
        for (int k = LOG - 1; k >= 0; k--)
            if (up[k][a] != up[k][b]) { a = up[k][a]; b = up[k][b]; }
        return up[0][a];
    }
    int dist(int a, int b) { return dep[a] + dep[b] - 2 * dep[lca(a, b)]; }
};
```

<!-- id:hld -->
```cpp
// 樹鏈剖分：路徑拆成 O(log n) 段連續 pos 區間，再套 BIT / 線段樹
struct HLD {
    int n, cur = 0; vector<vector<int>> g;
    vector<int> par, dep, heavy, head, pos, sz;
    HLD(int n) : n(n), g(n), par(n, -1), dep(n, 0), heavy(n, -1), head(n), pos(n), sz(n, 1) {}
    void add(int u, int v) { g[u].push_back(v); g[v].push_back(u); }
    void build(int root = 0) {  // 全部迭代，不怕遞迴過深
        vector<int> order = {root};
        for (size_t i = 0; i < order.size(); i++) {
            int u = order[i];
            for (int v : g[u]) if (v != par[u]) {
                par[v] = u; dep[v] = dep[u] + 1; order.push_back(v);
            }
        }
        for (int i = n - 1; i > 0; i--) sz[par[order[i]]] += sz[order[i]];
        for (int u : order)
            for (int v : g[u])
                if (v != par[u] && (heavy[u] < 0 || sz[v] > sz[heavy[u]])) heavy[u] = v;
        vector<int> st = {root}; head[root] = root;
        while (!st.empty()) {
            int u = st.back(); st.pop_back(); pos[u] = cur++;
            for (int v : g[u])
                if (v != par[u] && v != heavy[u]) { head[v] = v; st.push_back(v); }
            if (heavy[u] >= 0) { head[heavy[u]] = head[u]; st.push_back(heavy[u]); }
        }
    }
    // 點權：回傳路徑 u–v 上所有 [l, r] 區間
    // 邊權：把邊權存在較深的點，並把最後一段改成 [pos[u]+1, pos[v]]
    vector<pii> path(int u, int v) {
        vector<pii> res;
        while (head[u] != head[v]) {
            if (dep[head[u]] < dep[head[v]]) swap(u, v);
            res.push_back({pos[head[u]], pos[u]}); u = par[head[u]];
        }
        if (dep[u] > dep[v]) swap(u, v);
        res.push_back({pos[u], pos[v]});
        return res;
    }
    pii subtree(int u) { return {pos[u], pos[u] + sz[u] - 1}; }
    int lca(int u, int v) {
        while (head[u] != head[v]) {
            if (dep[head[u]] < dep[head[v]]) swap(u, v);
            u = par[head[u]];
        }
        return dep[u] < dep[v] ? u : v;
    }
};
```

<!-- id:scc -->
```cpp
// Tarjan SCC；comp 編號為「反拓樸序」（comp 0 是沒有出邊的 sink）
struct SCC {
    int n, t = 0, cnt = 0; vector<vector<int>> g;
    vector<int> dfn, low, comp, stk; vector<bool> ins;
    SCC(int n) : n(n), g(n), dfn(n, -1), low(n), comp(n, -1), ins(n) {}
    void add(int u, int v) { g[u].push_back(v); }
    void dfs(int u) {
        dfn[u] = low[u] = t++; stk.push_back(u); ins[u] = true;
        for (int v : g[u]) {
            if (dfn[v] < 0) { dfs(v); low[u] = min(low[u], low[v]); }
            else if (ins[v]) low[u] = min(low[u], dfn[v]);
        }
        if (low[u] == dfn[u]) {
            while (true) {
                int v = stk.back(); stk.pop_back(); ins[v] = false; comp[v] = cnt;
                if (v == u) break;
            }
            cnt++;
        }
    }
    int run() { for (int i = 0; i < n; i++) if (dfn[i] < 0) dfs(i); return cnt; }
};
// 2-SAT：變數 x 為真 = 節點 2x，為假 = 節點 2x+1
struct TwoSAT {
    int n; SCC s;
    TwoSAT(int n) : n(n), s(2 * n) {}
    void either(int a, int b) { s.add(a ^ 1, b); s.add(b ^ 1, a); }  // a 或 b 至少一個成立
    void must(int a) { either(a, a); }
    bool solve(vector<int>& val) {
        s.run(); val.assign(n, 0);
        for (int i = 0; i < n; i++) {
            if (s.comp[2*i] == s.comp[2*i+1]) return false;
            val[i] = s.comp[2*i] < s.comp[2*i+1];
        }
        return true;
    }
};
```

<!-- id:bridges -->
```cpp
// 無向圖的橋與割點（可處理重邊）
struct BCC {
    int n, t = 0, m = 0; vector<vector<pii>> g;  // g[u] = {(v, edge id)}
    vector<int> dfn, low; vector<bool> isAP, isBridge;
    BCC(int n) : n(n), g(n), dfn(n, -1), low(n), isAP(n) {}
    void add(int u, int v) {
        g[u].push_back({v, m}); g[v].push_back({u, m}); m++; isBridge.push_back(false);
    }
    void dfs(int u, int pe) {
        dfn[u] = low[u] = t++; int child = 0;
        for (auto [v, id] : g[u]) {
            if (id == pe) continue;
            if (dfn[v] < 0) {
                child++; dfs(v, id); low[u] = min(low[u], low[v]);
                if (low[v] > dfn[u]) isBridge[id] = true;
                if (pe != -1 && low[v] >= dfn[u]) isAP[u] = true;
            } else low[u] = min(low[u], dfn[v]);
        }
        if (pe == -1 && child > 1) isAP[u] = true;
    }
    void run() { for (int i = 0; i < n; i++) if (dfn[i] < 0) dfs(i, -1); }
};
```

<!-- id:flow -->
```cpp
// Dinic 最大流 O(V^2 E)，二分圖為 O(E sqrt V)
struct Dinic {
    struct E { int to; ll cap; };
    int n; vector<E> e; vector<vector<int>> g; vector<int> lv, it;
    Dinic(int n) : n(n), g(n), lv(n), it(n) {}
    void add(int u, int v, ll c) {
        g[u].push_back(e.size()); e.push_back({v, c});
        g[v].push_back(e.size()); e.push_back({u, 0});
    }
    bool bfs(int s, int t) {
        fill(all(lv), -1); lv[s] = 0; queue<int> q; q.push(s);
        while (!q.empty()) {
            int u = q.front(); q.pop();
            for (int id : g[u]) if (e[id].cap > 0 && lv[e[id].to] < 0) {
                lv[e[id].to] = lv[u] + 1; q.push(e[id].to);
            }
        }
        return lv[t] >= 0;
    }
    ll dfs(int u, int t, ll f) {
        if (u == t) return f;
        for (int& i = it[u]; i < (int)g[u].size(); i++) {
            int id = g[u][i], v = e[id].to;
            if (e[id].cap > 0 && lv[v] == lv[u] + 1) {
                ll d = dfs(v, t, min(f, e[id].cap));
                if (d > 0) { e[id].cap -= d; e[id ^ 1].cap += d; return d; }
            }
        }
        return 0;
    }
    ll maxflow(int s, int t) {
        ll flow = 0;
        while (bfs(s, t)) { fill(all(it), 0); while (ll f = dfs(s, t, LLONG_MAX)) flow += f; }
        return flow;
    }
};
// 最小割：maxflow 後，從 s 沿 cap>0 的邊可到達的點集合即為 S 側
// 二分圖最大匹配 = 最小點覆蓋；最大獨立集 = 點數 - 最大匹配
// DAG 最小路徑覆蓋（點不相交）= n - 拆點後的最大匹配
```

<!-- id:kuhn -->
```cpp
// 二分圖匹配（Kuhn），左 n 點、右 m 點，O(VE)
struct Kuhn {
    int n, m; vector<vector<int>> g; vector<int> mt; vector<char> vis;
    Kuhn(int n, int m) : n(n), m(m), g(n), mt(m, -1) {}
    void add(int u, int v) { g[u].push_back(v); }
    bool dfs(int u) {
        for (int v : g[u]) if (!vis[v]) {
            vis[v] = 1;
            if (mt[v] < 0 || dfs(mt[v])) { mt[v] = u; return true; }
        }
        return false;
    }
    int solve() {
        int r = 0;
        for (int u = 0; u < n; u++) { vis.assign(m, 0); if (dfs(u)) r++; }
        return r;
    }
};
```

<!-- id:mcmf -->
```cpp
// 最小費用最大流（SPFA），回傳 {flow, cost}
struct MCMF {
    struct E { int to; ll cap, cost; };
    int n; vector<E> e; vector<vector<int>> g;
    vector<ll> dist; vector<int> pe; vector<bool> inq;
    MCMF(int n) : n(n), g(n) {}
    void add(int u, int v, ll cap, ll cost) {
        g[u].push_back(e.size()); e.push_back({v, cap, cost});
        g[v].push_back(e.size()); e.push_back({u, 0, -cost});
    }
    bool spfa(int s, int t) {
        dist.assign(n, LLONG_MAX); pe.assign(n, -1); inq.assign(n, false);
        queue<int> q; dist[s] = 0; q.push(s);
        while (!q.empty()) {
            int u = q.front(); q.pop(); inq[u] = false;
            for (int id : g[u]) {
                auto& ed = e[id];
                if (ed.cap > 0 && dist[u] + ed.cost < dist[ed.to]) {
                    dist[ed.to] = dist[u] + ed.cost; pe[ed.to] = id;
                    if (!inq[ed.to]) { inq[ed.to] = true; q.push(ed.to); }
                }
            }
        }
        return dist[t] != LLONG_MAX;
    }
    pair<ll, ll> run(int s, int t) {
        ll flow = 0, cost = 0;
        while (spfa(s, t)) {
            ll f = LLONG_MAX;
            for (int v = t; v != s; v = e[pe[v] ^ 1].to) f = min(f, e[pe[v]].cap);
            for (int v = t; v != s; v = e[pe[v] ^ 1].to) {
                e[pe[v]].cap -= f; e[pe[v] ^ 1].cap += f;
            }
            flow += f; cost += f * dist[t];
        }
        return {flow, cost};
    }
};
```

**圖論定理備忘**

- Dilworth：DAG 的最小鏈覆蓋（可重複經過點）= 最大反鏈 = n − 遞移閉包上的最大匹配。點不相交路徑覆蓋 = n − 原圖拆點後的最大匹配。
- König：二分圖最小點覆蓋 = 最大匹配。Hall：左側每個子集 S 都滿足 |N(S)| ≥ |S| ⇔ 存在完美匹配。
- 樹上啟發式合併（small-to-large）：每次把小集合併進大集合，總共 O(n log n) 次插入。
- 有向圖先縮點（SCC）變成 DAG，再做 DP / 拓樸。
- §4 的 MCMF 用 SPFA，有負費用邊（但沒有負環）也能直接用。

---

## 5. 動態規劃

<!-- id:dp -->
```cpp
// LIS 長度 O(n log n)；嚴格遞增用 lower_bound，非嚴格用 upper_bound
int lis(const vector<ll>& a) {
    vector<ll> d;
    for (ll x : a) {
        auto it = lower_bound(all(d), x);
        if (it == d.end()) d.push_back(x); else *it = x;
    }
    return d.size();
}
// 0/1 背包：容量倒序；無限背包：容量正序
ll knapsack01(int W, const vector<int>& w, const vector<ll>& v) {
    vector<ll> dp(W + 1, 0);
    for (size_t i = 0; i < w.size(); i++)
        for (int c = W; c >= w[i]; c--) dp[c] = max(dp[c], dp[c - w[i]] + v[i]);
    return dp[W];
}
ll knapsack_unbounded(int W, const vector<int>& w, const vector<ll>& v) {
    vector<ll> dp(W + 1, 0);
    for (size_t i = 0; i < w.size(); i++)
        for (int c = w[i]; c <= W; c++) dp[c] = max(dp[c], dp[c - w[i]] + v[i]);
    return dp[W];
}
// LCS
int lcs(const string& a, const string& b) {
    int n = a.size(), m = b.size();
    vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));
    for (int i = 1; i <= n; i++) for (int j = 1; j <= m; j++)
        dp[i][j] = a[i-1] == b[j-1] ? dp[i-1][j-1] + 1 : max(dp[i-1][j], dp[i][j-1]);
    return dp[n][m];
}
// 位元 DP：TSP，從 0 出發走完所有點回到 0，n <= 20
ll tsp(const vector<vector<ll>>& w) {
    int n = w.size(); const ll INF = LLONG_MAX / 4;
    vector<vector<ll>> dp(1 << n, vector<ll>(n, INF)); dp[1][0] = 0;
    for (int m = 1; m < (1 << n); m++) for (int v = 0; v < n; v++) {
        if (!(m >> v & 1) || dp[m][v] >= INF) continue;
        for (int u = 0; u < n; u++) if (!(m >> u & 1))
            dp[m | 1 << u][u] = min(dp[m | 1 << u][u], dp[m][v] + w[v][u]);
    }
    ll ans = INF;
    for (int v = 0; v < n; v++) ans = min(ans, dp[(1 << n) - 1][v] + w[v][0]);
    return ans;
}
// SOS DP：f[mask] = sum of a[sub]，sub 為 mask 的子集，O(B * 2^B)
vector<ll> sos(vector<ll> f, int B) {
    for (int i = 0; i < B; i++)
        for (int m = 0; m < (1 << B); m++) if (m >> i & 1) f[m] += f[m ^ (1 << i)];
    return f;
}
```

<!-- id:wis -->
```cpp
// 帶權區間排程：選互不重疊的半開區間 [s, e)，最大化權重和，O(n log n)
// 同分還要比其他條件（例如門數最少）時，dp 改存 pair 一起比較
ll weighted_interval(vector<array<ll, 3>> iv) {  // {s, e, w}
    sort(all(iv), [](const auto& a, const auto& b) { return a[1] < b[1]; });
    int n = iv.size(); vector<ll> ends(n), dp(n + 1, 0);
    for (int i = 0; i < n; i++) ends[i] = iv[i][1];
    for (int i = 0; i < n; i++) {
        int j = upper_bound(ends.begin(), ends.begin() + i, iv[i][0]) - ends.begin();
        dp[i + 1] = max(dp[i], dp[j] + iv[i][2]);
    }
    return dp[n];
}
// 不帶權（最多選幾個）：依結束時間排序後貪心；最少用幾個房間：端點事件掃描求最大重疊數
```

<!-- id:digitdp -->
```cpp
// 數位 DP 範例：[0, N] 中「各位數字和 == S」的個數
// 換題時只要改 state（這裡是 sum）與轉移；需要前導零時多加一個 started 狀態
string dg; ll memo[20][200]; int S;
ll go(int pos, int sum, bool tight) {
    if (sum > S) return 0;
    if (pos == (int)dg.size()) return sum == S;
    if (!tight && memo[pos][sum] >= 0) return memo[pos][sum];
    int lim = tight ? dg[pos] - '0' : 9; ll r = 0;
    for (int d = 0; d <= lim; d++) r += go(pos + 1, sum + d, tight && d == lim);
    if (!tight) memo[pos][sum] = r;
    return r;
}
ll count_upto(ll N) {  // 區間 [L, R] = count_upto(R) - count_upto(L - 1)
    if (N < 0) return 0;
    dg = to_string(N); memset(memo, -1, sizeof memo);
    return go(0, 0, true);
}
```

**常見 DP 模式**

- 區間 DP：`dp[l][r]`，枚舉長度 `len`，再枚舉切點 `k`，O(n^3)。
- 樹 DP：`dp[u][0/1]` 表示 u 選或不選，由子節點合併（後序）。
- 計數 DP 記得每步取模；狀態太大時想「只保留上一層」（滾動陣列）。
- 期望值 DP：通常從終點往回推，`E[x] = 1 + Σ p * E[y]`。

---

## 6. 數學

<!-- id:modmath -->
```cpp
const ll MOD = 1'000'000'007;  // 或 998244353
ll power(ll b, ll e, ll m = MOD) {
    ll r = 1; b %= m; if (b < 0) b += m;
    while (e) { if (e & 1) r = r * b % m; b = b * b % m; e >>= 1; }
    return r;
}
ll inv(ll a) { return power(a, MOD - 2); }  // MOD 必須是質數
// 組合數：先呼叫 initC()
const int NC = 2'000'005;
ll fac[NC], ifac[NC];
void initC() {
    fac[0] = 1;
    for (int i = 1; i < NC; i++) fac[i] = fac[i - 1] * i % MOD;
    ifac[NC - 1] = power(fac[NC - 1], MOD - 2);
    for (int i = NC - 1; i > 0; i--) ifac[i - 1] = ifac[i] * i % MOD;
}
ll C(int n, int k) {
    if (k < 0 || k > n) return 0;
    return fac[n] * ifac[k] % MOD * ifac[n - k] % MOD;
}
// 矩陣快速冪（線性遞迴，例如費氏數列 n 到 1e18）
using Mat = vector<vector<ll>>;
Mat mul(const Mat& A, const Mat& B) {
    int n = A.size(), k = B.size(), m = B[0].size();
    Mat Cm(n, vector<ll>(m, 0));
    for (int i = 0; i < n; i++) for (int t = 0; t < k; t++) if (A[i][t])
        for (int j = 0; j < m; j++) Cm[i][j] = (Cm[i][j] + A[i][t] * B[t][j]) % MOD;
    return Cm;
}
Mat mpow(Mat A, ll e) {
    int n = A.size(); Mat R(n, vector<ll>(n, 0));
    for (int i = 0; i < n; i++) R[i][i] = 1;
    while (e) { if (e & 1) R = mul(R, A); A = mul(A, A); e >>= 1; }
    return R;
}
// 費氏：[[1,1],[1,0]]^n 的 [0][1] = F(n)
```

<!-- id:numtheory -->
```cpp
// 擴展歐幾里得：ax + by = gcd(a, b)
ll exgcd(ll a, ll b, ll& x, ll& y) {
    if (!b) { x = 1; y = 0; return a; }
    ll g = exgcd(b, a % b, y, x); y -= a / b * x; return g;
}
// 模反元素（m 不必是質數），不存在回傳 -1
ll inv_mod(ll a, ll m) {
    ll x, y; ll g = exgcd(((a % m) + m) % m, m, x, y);
    if (g != 1) return -1;
    return (x % m + m) % m;
}
// 中國剩餘定理：x ≡ r1 (mod m1), x ≡ r2 (mod m2) → {r, lcm}，無解回傳 {-1, -1}
pair<ll, ll> crt(ll r1, ll m1, ll r2, ll m2) {
    ll x, y; ll g = exgcd(m1, m2, x, y);
    if ((r2 - r1) % g) return {-1, -1};
    __int128 l = (__int128)m1 / g * m2;
    __int128 t = (__int128)(r2 - r1) / g * x % (m2 / g);
    __int128 r = ((__int128)r1 + (__int128)m1 * t) % l;
    if (r < 0) r += l;
    return {(ll)r, (ll)l};
}
// 線性篩：spf[i] 為 i 的最小質因數（MX 依題目調整）
const int MX = 1'000'001;
int spf[MX]; vector<int> primes;
void sieve() {
    for (int i = 2; i < MX; i++) {
        if (!spf[i]) { spf[i] = i; primes.push_back(i); }
        for (int p : primes) {
            if (p > spf[i] || (ll)i * p >= MX) break;
            spf[i * p] = p;
        }
    }
}
// 質因數分解（試除法，O(sqrt n)），回傳 {質數, 次方}
vector<pair<ll, int>> factorize(ll n) {
    vector<pair<ll, int>> f;
    for (ll p = 2; p * p <= n; p++) if (n % p == 0) {
        int c = 0; while (n % p == 0) { n /= p; c++; }
        f.push_back({p, c});
    }
    if (n > 1) f.push_back({n, 1});
    return f;
}
ll phi(ll n) {  // 歐拉函數
    ll r = n;
    for (auto [p, c] : factorize(n)) r = r / p * (p - 1);
    return r;
}
vector<ll> divisors(ll n) {
    vector<ll> d;
    for (ll i = 1; i * i <= n; i++) if (n % i == 0) {
        d.push_back(i); if (i != n / i) d.push_back(n / i);
    }
    sort(all(d)); return d;
}
```

<!-- id:coprime -->
```cpp
// [1, x] 中與 M 互質的個數：ps 為 M 的相異質因數（§6 factorize），排容 O(2^k · k)
ll coprime_count(ll x, const vector<ll>& ps) {
    int k = ps.size(); ll res = 0;
    for (int mask = 0; mask < (1 << k); mask++) {
        ll prod = 1; bool over = false;
        for (int i = 0; i < k && !over; i++) if (mask >> i & 1) {
            if (prod > x / ps[i]) over = true; else prod *= ps[i];
        }
        if (!over) res += (__builtin_popcount(mask) & 1 ? -1 : 1) * (x / prod);
    }
    return res;
}
// 第 K 個與 M 互質的數：二分最小的 x 使 coprime_count(x) ≥ K（§2 first_true）
// 「被任一 a_i 整除的個數」：prod 改成 lcm，超過 x 就提早停
```

<!-- id:millerrabin -->
```cpp
// 64-bit 質數判定（Miller-Rabin，確定性）與 Pollard Rho 分解
using u64 = unsigned long long; using u128 = __uint128_t;
u64 mulmod(u64 a, u64 b, u64 m) { return (u128)a * b % m; }
u64 powmod(u64 a, u64 e, u64 m) {
    u64 r = 1; a %= m;
    while (e) { if (e & 1) r = mulmod(r, a, m); a = mulmod(a, a, m); e >>= 1; }
    return r;
}
bool isPrime(u64 n) {
    if (n < 2) return false;
    for (u64 p : {2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37}) if (n % p == 0) return n == p;
    u64 d = n - 1; int s = 0;
    while (d % 2 == 0) { d /= 2; s++; }
    for (u64 a : {2, 325, 9375, 28178, 450775, 9780504, 1795265022}) {
        u64 x = powmod(a % n, d, n);
        if (x == 0 || x == 1 || x == n - 1) continue;
        bool composite = true;
        for (int r = 1; r < s; r++) {
            x = mulmod(x, x, n);
            if (x == n - 1) { composite = false; break; }
        }
        if (composite) return false;
    }
    return true;
}
mt19937_64 rng64(1234567);
u64 rho(u64 n) {
    if (n % 2 == 0) return 2;
    while (true) {
        u64 c = rng64() % (n - 1) + 1, x = rng64() % n, y = x, d = 1;
        auto f = [&](u64 v) { return (mulmod(v, v, n) + c) % n; };
        while (d == 1) { x = f(x); y = f(f(y)); d = gcd(x > y ? x - y : y - x, n); }
        if (d != n) return d;
    }
}
void factor(u64 n, vector<u64>& fs) {  // fs 為質因數（含重複，未排序）
    if (n == 1) return;
    if (isPrime(n)) { fs.push_back(n); return; }
    u64 d = rho(n); factor(d, fs); factor(n / d, fs);
}
```

<!-- id:segsieve -->
```cpp
// 區間篩：找出 [L, R] 內所有質數（R ≤ 1e12、R − L ≤ 1e7 左右）
vector<ll> segmented_sieve(ll L, ll R) {
    L = max(L, 2LL);
    if (L > R) return {};
    ll lim = sqrtl((long double)R);
    while (lim * lim > R) lim--;
    while ((lim + 1) * (lim + 1) <= R) lim++;
    vector<bool> small(lim + 1, true); vector<ll> ps;
    for (ll i = 2; i <= lim; i++) if (small[i]) {
        ps.push_back(i);
        for (ll j = i * i; j <= lim; j += i) small[j] = false;
    }
    vector<bool> isP(R - L + 1, true);
    for (ll p : ps)
        for (ll j = max(p * p, (L + p - 1) / p * p); j <= R; j += p) isP[j - L] = false;
    vector<ll> res;
    for (ll i = L; i <= R; i++) if (isP[i - L]) res.push_back(i);
    return res;
}
```

<!-- id:mobius -->
```cpp
// 莫比烏斯函數 μ（線性篩）
// 應用：1 ≤ i, j ≤ n 中 gcd(i, j) = 1 的對數 = Σ_d μ(d) · ⌊n/d⌋²
//       gcd(i, j) = k 的對數 → 把 n 換成 ⌊n/k⌋
const int MUN = 1'000'001;
int mu[MUN];
void mobius() {
    vector<int> pr; vector<bool> comp(MUN, false); mu[1] = 1;
    for (int i = 2; i < MUN; i++) {
        if (!comp[i]) { pr.push_back(i); mu[i] = -1; }
        for (int p : pr) {
            if ((ll)i * p >= MUN) break;
            comp[i * p] = true;
            if (i % p == 0) { mu[i * p] = 0; break; }
            mu[i * p] = -mu[i];
        }
    }
}
// 數論分塊：⌊n/i⌋ 只有 O(√n) 種值
ll sum_floor(ll n) {  // Σ_{i=1}^{n} ⌊n/i⌋
    ll s = 0;
    for (ll l = 1, r; l <= n; l = r + 1) { r = n / (n / l); s += (r - l + 1) * (n / l); }
    return s;
}
```

<!-- id:ntt -->
```cpp
// NTT 多項式乘法 mod 998244353，O(n log n)（計數題的卷積 / 生成函數相乘）
const ll NMOD = 998244353, NG = 3;
ll npow(ll b, ll e) {
    ll r = 1; b %= NMOD;
    while (e) { if (e & 1) r = r * b % NMOD; b = b * b % NMOD; e >>= 1; }
    return r;
}
void ntt(vector<ll>& a, bool invert) {
    int n = a.size();
    for (int i = 1, j = 0; i < n; i++) {
        int bit = n >> 1;
        for (; j & bit; bit >>= 1) j ^= bit;
        j ^= bit;
        if (i < j) swap(a[i], a[j]);
    }
    for (int len = 2; len <= n; len <<= 1) {
        ll w = npow(NG, (NMOD - 1) / len);
        if (invert) w = npow(w, NMOD - 2);
        for (int i = 0; i < n; i += len) {
            ll wn = 1;
            for (int j = 0; j < len / 2; j++) {
                ll u = a[i + j], v = a[i + j + len / 2] * wn % NMOD;
                a[i + j] = (u + v) % NMOD;
                a[i + j + len / 2] = (u - v + NMOD) % NMOD;
                wn = wn * w % NMOD;
            }
        }
    }
    if (invert) { ll inv_n = npow(n, NMOD - 2); for (auto& x : a) x = x * inv_n % NMOD; }
}
vector<ll> multiply(vector<ll> a, vector<ll> b) {
    if (a.empty() || b.empty()) return {};
    int need = a.size() + b.size() - 1, n = 1;
    while (n < need) n <<= 1;
    a.resize(n); b.resize(n);
    ntt(a, false); ntt(b, false);
    for (int i = 0; i < n; i++) a[i] = a[i] * b[i] % NMOD;
    ntt(a, true); a.resize(need);
    return a;
}
```

<!-- id:gauss -->
```cpp
// 高斯消去 mod 質數 p：a 為 n × (m+1) 增廣矩陣
// 回傳 -1 無解、0 唯一解、1 無限多解；x 為其中一組解（自由變數設 0）
ll gpow(ll b, ll e, ll p) {
    ll r = 1; b %= p;
    while (e) { if (e & 1) r = r * b % p; b = b * b % p; e >>= 1; }
    return r;
}
int gauss_mod(vector<vector<ll>> a, vector<ll>& x, ll p) {
    int n = a.size(), m = a[0].size() - 1;
    for (auto& row : a) for (auto& v : row) v = (v % p + p) % p;
    vector<int> where(m, -1);
    for (int col = 0, row = 0; col < m && row < n; col++) {
        int sel = -1;
        for (int i = row; i < n; i++) if (a[i][col]) { sel = i; break; }
        if (sel < 0) continue;
        swap(a[sel], a[row]); where[col] = row;
        ll iv = gpow(a[row][col], p - 2, p);
        for (int j = col; j <= m; j++) a[row][j] = a[row][j] * iv % p;
        for (int i = 0; i < n; i++) if (i != row && a[i][col]) {
            ll f = a[i][col];
            for (int j = col; j <= m; j++) a[i][j] = ((a[i][j] - f * a[row][j]) % p + p) % p;
        }
        row++;
    }
    x.assign(m, 0);
    for (int j = 0; j < m; j++) if (where[j] >= 0) x[j] = a[where[j]][m];
    for (int i = 0; i < n; i++) {
        ll s = 0;
        for (int j = 0; j < m; j++) s = (s + a[i][j] * x[j]) % p;
        if (s != a[i][m]) return -1;
    }
    for (int j = 0; j < m; j++) if (where[j] < 0) return 1;
    return 0;
}
// XOR 方程組：同樣流程，把乘除改成 XOR、用 bitset<N> 存每一列
```

<!-- id:perm -->
```cpp
// 排列 p（i → p[i]，0-indexed）套用 k 次：回傳 q，q[i] = p^k(i)，O(n)
vector<int> perm_pow(const vector<int>& p, ll k) {
    int n = p.size(); vector<int> q(n), cyc; vector<bool> vis(n, false);
    for (int i = 0; i < n; i++) if (!vis[i]) {
        cyc.clear();
        for (int j = i; !vis[j]; j = p[j]) { vis[j] = true; cyc.push_back(j); }
        int L = cyc.size(); ll s = k % L;
        for (int t = 0; t < L; t++) q[cyc[t]] = cyc[(t + s) % L];
    }
    return q;
}
// 排列回到原狀的次數 = 所有循環長度的 lcm
// 交換相鄰元素排序的最少次數 = 逆序數；任意交換兩元素的最少次數 = n − 循環數
// 洗牌類題目：先寫出「位置 i 的牌下一步到哪」的排列，再用 perm_pow
```

<!-- id:jump -->
```cpp
// 函數圖（每點恰一條出邊 nxt[v]）：從 v 走 k 步（k < 2^60）的位置，倍增
// 傳送門、每天的移動規則、狀態轉移重複 10^18 次的題目都可用
struct Jump {
    vector<vector<int>> up;
    Jump(const vector<int>& nxt, int LOG = 60) : up(LOG, nxt) {
        for (int k = 1; k < LOG; k++)
            for (size_t v = 0; v < nxt.size(); v++) up[k][v] = up[k - 1][up[k - 1][v]];
    }
    int go(int v, ll k) { for (int b = 0; k; b++, k >>= 1) if (k & 1) v = up[b][v]; return v; }
};
// 找環：從起點走，記錄第一次到達每個點的步數，再次碰到時即得「進入環前的長度」與「環長」
```

**公式備忘**

- 等差：`1+2+…+n = n(n+1)/2`；平方和：`n(n+1)(2n+1)/6`；立方和：`(n(n+1)/2)^2`。
- 等比：`1+r+…+r^(n-1) = (r^n − 1)/(r − 1)`，取模時乘 `inv(r−1)`（r ≡ 1 時答案為 n）。
- 費馬小定理：p 為質數時 `a^(p−1) ≡ 1`，所以 `a^e ≡ a^(e mod (p−1))`（a 不為 p 的倍數）。
- 隔板法：n 個相同球放 k 個箱子（可空）= `C(n+k−1, k−1)`；不可空 = `C(n−1, k−1)`。
- Catalan：`C_n = C(2n, n)/(n+1)` → 1, 1, 2, 5, 14, 42, 132, 429…（合法括號、二元樹個數、不跨越對角線的路徑）。
- 錯排：`D(n) = (n−1)(D(n−1) + D(n−2))`，D(1)=0、D(2)=1。
- 第二類 Stirling：`S(n,k) = k·S(n−1,k) + S(n−1,k−1)`（n 個相異物分成 k 個非空集合）。
- 排容原理：`|A∪B∪C| = Σ|A| − Σ|A∩B| + |A∩B∩C|`；常配合位元枚舉子集，奇數個加、偶數個減。
- Lucas：p 為小質數時 `C(n,k) ≡ Π C(n_i, k_i) (mod p)`，n_i、k_i 為 p 進位的各位。
- Burnside：相異著色數 = 所有對稱操作的「不動著色數」平均。轉 n 格項鍊、k 色：`(1/n) Σ_{i=0}^{n−1} k^gcd(i,n)`。
- 調和級數：`Σ n/i ≈ n ln n`（枚舉倍數的總複雜度為 O(n log n)）。
- 因數個數上限：n ≤ 10^9 最多 1344 個；n ≤ 10^18 最多 103680 個。
- 質數：`1e9+7`、`998244353`（= 119·2^23 + 1，原根 3）、`1e9+9`。

**賽局備忘**

- Nim：所有堆 XOR 不為 0 則先手必勝。
- Sprague-Grundy：`SG(x) = mex{SG(y) : x → y}`；多個獨立遊戲的 SG 取 XOR，非 0 則先手勝。
- 先暴力算小 n 的 SG 或勝負表，再找規律（週期、與某數取模）。
- 每次取 1～k 個：`n % (k+1) != 0` 先手勝。

**其他數學備忘**

- 循環小數轉分數：`0.a(b)` = `(ab − a) / (10^|a| · (10^|b| − 1))`，ab 為兩段數字接起來的整數，最後約分（除以 gcd）。
- 著色多項式：樹 `λ(λ−1)^(n−1)`；環 `(λ−1)^n + (−1)^n (λ−1)`；完全圖 `λ(λ−1)…(λ−n+1)`；兩圖共用一條邊黏合 → `P(G1)·P(G2) / (λ(λ−1))`。
- 交換論證（排程貪心）：比較 i 在 j 前與 j 在 i 前的代價，得出排序條件，例如 `t_i · w_j < t_j · w_i`（用交叉相乘，不要除法）。

---

## 7. 字串

<!-- id:kmp_z -->
```cpp
// 前綴函數：pi[i] = s[0..i] 最長的真前綴且同時為後綴的長度
vector<int> prefix_function(const string& s) {
    int n = s.size(); vector<int> pi(n, 0);
    for (int i = 1; i < n; i++) {
        int j = pi[i - 1];
        while (j > 0 && s[i] != s[j]) j = pi[j - 1];
        if (s[i] == s[j]) j++;
        pi[i] = j;
    }
    return pi;
}
// 在 txt 中找 pat 所有出現的起始位置
vector<int> kmp_search(const string& txt, const string& pat) {
    vector<int> pi = prefix_function(pat), res;
    for (int i = 0, j = 0; i < (int)txt.size(); i++) {
        while (j > 0 && txt[i] != pat[j]) j = pi[j - 1];
        if (txt[i] == pat[j]) j++;
        if (j == (int)pat.size()) { res.push_back(i - j + 1); j = pi[j - 1]; }
    }
    return res;
}
// 最小循環節長度：p = n - pi[n-1]，若 n % p == 0 則 s 由長 p 的字串重複組成
// Z 函數：z[i] = s 與 s[i..] 的最長共同前綴長度
vector<int> z_function(const string& s) {
    int n = s.size(); vector<int> z(n, 0);
    if (n) z[0] = n;
    for (int i = 1, l = 0, r = 0; i < n; i++) {
        if (i < r) z[i] = min(r - i, z[i - l]);
        while (i + z[i] < n && s[z[i]] == s[i + z[i]]) z[i]++;
        if (i + z[i] > r) { l = i; r = i + z[i]; }
    }
    return z;
}
```

<!-- id:hash -->
```cpp
// 字串雜湊（mod 2^61 - 1，隨機底數，碰撞機率極低）
using ull = unsigned long long;
const ull HM = (1ULL << 61) - 1;
ull hmul(ull a, ull b) { return (ull)((__uint128_t)a * b % HM); }
mt19937_64 hrng(chrono::steady_clock::now().time_since_epoch().count());
const ull HB = hrng() % (HM - 1000) + 500;
struct StrHash {
    vector<ull> h, pw;
    StrHash(const string& s) : h(s.size() + 1, 0), pw(s.size() + 1, 1) {
        for (size_t i = 0; i < s.size(); i++) {
            h[i + 1] = (hmul(h[i], HB) + (unsigned char)s[i]) % HM;
            pw[i + 1] = hmul(pw[i], HB);
        }
    }
    ull get(int l, int r) { return (h[r] + HM - hmul(h[l], pw[r - l])) % HM; }  // [l, r)
};
// 應用：二分 + 雜湊求 LCP；比較兩子字串字典序 = 先求 LCP 再比下一個字元
```

<!-- id:manacher -->
```cpp
// Manacher：p[i] 為 t = "#s0#s1#...#" 中以 i 為中心的回文半徑（含中心）
// 原字串中對應回文長度 = p[i] - 1；起點 = (i - p[i] + 1) / 2
vector<int> manacher(const string& s) {
    string t = "#";
    for (char c : s) { t += c; t += '#'; }
    int n = t.size(); vector<int> p(n, 0);
    for (int i = 0, l = 0, r = -1; i < n; i++) {
        int k = (i > r) ? 1 : min(p[l + r - i], r - i + 1);
        while (i - k >= 0 && i + k < n && t[i - k] == t[i + k]) k++;
        p[i] = k;
        if (i + k - 1 > r) { l = i - k + 1; r = i + k - 1; }
    }
    return p;
}
```

<!-- id:trie_ac -->
```cpp
// Aho-Corasick（小寫字母）：多模式字串匹配；也可當 Trie 使用
struct AC {
    vector<array<int, 26>> nx; vector<int> fail, cnt, order;
    AC() { newNode(); }
    int newNode() {
        nx.push_back({}); fail.push_back(0); cnt.push_back(0);
        return nx.size() - 1;
    }
    void insert(const string& s) {
        int u = 0;
        for (char ch : s) {
            int c = ch - 'a';
            if (!nx[u][c]) { int v = newNode(); nx[u][c] = v; }
            u = nx[u][c];
        }
        cnt[u]++;
    }
    void build() {
        queue<int> q;
        for (int c = 0; c < 26; c++) if (nx[0][c]) q.push(nx[0][c]);
        while (!q.empty()) {
            int u = q.front(); q.pop(); order.push_back(u);
            for (int c = 0; c < 26; c++) {
                int v = nx[u][c];
                if (v) { fail[v] = nx[fail[u]][c]; q.push(v); }
                else nx[u][c] = nx[fail[u]][c];
            }
        }
        for (int u : order) cnt[u] += cnt[fail[u]];  // 累加後綴上的模式數
    }
    ll count_matches(const string& text) {  // 所有模式在 text 中出現的總次數
        ll res = 0; int u = 0;
        for (char ch : text) { u = nx[u][ch - 'a']; res += cnt[u]; }
        return res;
    }
};
```

**AC 自動機 + DP**：計算「長度 L、不含任何禁用字串」的字串數 → 狀態為自動機節點（`cnt[u] == 0` 才合法）；L 到 1e18 時把轉移寫成矩陣，套 §6 `mpow`。

<!-- id:sa -->
```cpp
// 後綴陣列 O(n log n) + LCP（Kasai）。sa[i] = 字典序第 i 小的後綴起點
vector<int> suffix_array(string s) {
    s += '\0';
    int n = s.size(); const int A = 256;
    vector<int> p(n), c(n), cnt(max(A, n), 0);
    for (char ch : s) cnt[(unsigned char)ch]++;
    for (int i = 1; i < A; i++) cnt[i] += cnt[i - 1];
    for (int i = 0; i < n; i++) p[--cnt[(unsigned char)s[i]]] = i;
    c[p[0]] = 0; int cls = 1;
    for (int i = 1; i < n; i++) { if (s[p[i]] != s[p[i - 1]]) cls++; c[p[i]] = cls - 1; }
    vector<int> pn(n), cn(n);
    for (int h = 0; (1 << h) < n; h++) {
        for (int i = 0; i < n; i++) { pn[i] = p[i] - (1 << h); if (pn[i] < 0) pn[i] += n; }
        fill(cnt.begin(), cnt.begin() + cls, 0);
        for (int i = 0; i < n; i++) cnt[c[pn[i]]]++;
        for (int i = 1; i < cls; i++) cnt[i] += cnt[i - 1];
        for (int i = n - 1; i >= 0; i--) p[--cnt[c[pn[i]]]] = pn[i];
        cn[p[0]] = 0; cls = 1;
        for (int i = 1; i < n; i++) {
            pii cur = {c[p[i]], c[(p[i] + (1 << h)) % n]};
            pii prv = {c[p[i - 1]], c[(p[i - 1] + (1 << h)) % n]};
            if (cur != prv) cls++;
            cn[p[i]] = cls - 1;
        }
        c.swap(cn);
    }
    p.erase(p.begin());
    return p;
}
// lcp[i] = LCP(sa[i], sa[i+1])；相異子字串個數 = n(n+1)/2 - Σ lcp
vector<int> lcp_array(const string& s, const vector<int>& sa) {
    int n = s.size(); vector<int> rk(n), lcp(max(n - 1, 0));
    for (int i = 0; i < n; i++) rk[sa[i]] = i;
    for (int i = 0, k = 0; i < n; i++) {
        if (rk[i] == n - 1) { k = 0; continue; }
        int j = sa[rk[i] + 1];
        while (i + k < n && j + k < n && s[i + k] == s[j + k]) k++;
        lcp[rk[i]] = k;
        if (k) k--;
    }
    return lcp;
}
```

---

## 8. 計算幾何

<!-- id:geometry -->
```cpp
using T = long long;  // 需要小數座標時改成 long double，並把 sgn 改成 eps 比較
struct P {
    T x, y;
    P operator+(P o) const { return {x + o.x, y + o.y}; }
    P operator-(P o) const { return {x - o.x, y - o.y}; }
    P operator*(T k) const { return {x * k, y * k}; }
    bool operator<(P o) const { return tie(x, y) < tie(o.x, o.y); }
    bool operator==(P o) const { return x == o.x && y == o.y; }
};
T dot(P a, P b) { return a.x * b.x + a.y * b.y; }
T cross(P a, P b) { return a.x * b.y - a.y * b.x; }
T cross(P o, P a, P b) { return cross(a - o, b - o); }  // >0：o→a→b 逆時針
int sgn(T v) { return (v > 0) - (v < 0); }
bool onSeg(P p, P a, P b) { return cross(p, a, b) == 0 && dot(a - p, b - p) <= 0; }
bool segInter(P a, P b, P c, P d) {  // 線段 ab 與 cd 是否相交（含端點）
    int d1 = sgn(cross(a, b, c)), d2 = sgn(cross(a, b, d));
    int d3 = sgn(cross(c, d, a)), d4 = sgn(cross(c, d, b));
    if (d1 * d2 < 0 && d3 * d4 < 0) return true;
    return onSeg(c, a, b) || onSeg(d, a, b) || onSeg(a, c, d) || onSeg(b, c, d);
}
// 多邊形有號面積的兩倍（逆時針為正），真正面積 = |area2| / 2
T area2(const vector<P>& poly) {
    T s = 0; int n = poly.size();
    for (int i = 0; i < n; i++) s += cross(poly[i], poly[(i + 1) % n]);
    return s;
}
// 點在多邊形內：1 內部、0 邊上、-1 外部
int inPoly(P p, const vector<P>& poly) {
    int n = poly.size(); bool in = false;
    for (int i = 0; i < n; i++) {
        P a = poly[i], b = poly[(i + 1) % n];
        if (onSeg(p, a, b)) return 0;
        if ((a.y > p.y) != (b.y > p.y) && ((cross(a, b, p) > 0) == (b.y > a.y))) in = !in;
    }
    return in ? 1 : -1;
}
// 凸包（Andrew monotone chain），回傳逆時針、不含共線點
vector<P> convex_hull(vector<P> p) {
    sort(all(p)); p.erase(unique(all(p)), p.end());
    int n = p.size(); if (n < 3) return p;
    vector<P> h(2 * n); int k = 0;
    for (int i = 0; i < n; i++) {
        while (k >= 2 && cross(h[k - 2], h[k - 1], p[i]) <= 0) k--;
        h[k++] = p[i];
    }
    for (int i = n - 2, t = k + 1; i >= 0; i--) {
        while (k >= t && cross(h[k - 2], h[k - 1], p[i]) <= 0) k--;
        h[k++] = p[i];
    }
    h.resize(k - 1);
    return h;
}
// 旋轉卡尺：凸包直徑（最遠點對）距離的平方
T diameter2(const vector<P>& h) {
    int n = h.size();
    if (n == 1) return 0;
    if (n == 2) return dot(h[0] - h[1], h[0] - h[1]);
    T best = 0;
    for (int i = 0, j = 1; i < n; i++) {
        int ni = (i + 1) % n;
        while (cross(h[i], h[ni], h[(j + 1) % n]) > cross(h[i], h[ni], h[j])) j = (j + 1) % n;
        best = max({best, dot(h[i] - h[j], h[i] - h[j]), dot(h[ni] - h[j], h[ni] - h[j])});
    }
    return best;
}
// 直線 ab 與 cd 交點（先確認 cross(b-a, d-c) != 0）
pair<long double, long double> lineInter(P a, P b, P c, P d) {
    long double t = (long double)cross(c - a, d - c) / cross(b - a, d - c);
    return {a.x + (b.x - a.x) * t, a.y + (b.y - a.y) * t};
}
// 點到線段距離
long double distPointSeg(P p, P a, P b) {
    if (a == b) return sqrtl((long double)dot(p - a, p - a));
    if (dot(p - a, b - a) <= 0) return sqrtl((long double)dot(p - a, p - a));
    if (dot(p - b, a - b) <= 0) return sqrtl((long double)dot(p - b, p - b));
    return fabsl((long double)cross(a, b, p)) / sqrtl((long double)dot(b - a, b - a));
}
```

**幾何備忘**

- Pick 定理（格點多邊形）：`A = I + B/2 − 1`，邊上格點數 `B = Σ gcd(|dx|, |dy|)`。
- 三角形面積 = `|cross(b−a, c−a)| / 2`。整數座標時一律用「兩倍面積」避免小數。
- 極角排序：用 `atan2l(y, x)`，或先依象限再用 cross 比較（精確）。
- 浮點比較：`const long double eps = 1e-9;`，`a < b` 寫成 `a < b - eps`。
- 座標到 1e9 且點數很多時，`area2` 的累加可能超過 `long long`，把 `T` 改成 `__int128`。

<!-- id:geo_real -->
```cpp
// 浮點幾何：圓、最小包覆圓、半平面交、凸多邊形切割
using ld = long double;
const ld EPS = 1e-9, PI = acosl(-1);
struct PD {
    ld x, y;
    PD operator+(PD o) const { return {x + o.x, y + o.y}; }
    PD operator-(PD o) const { return {x - o.x, y - o.y}; }
    PD operator*(ld k) const { return {x * k, y * k}; }
    PD operator/(ld k) const { return {x / k, y / k}; }
};
ld dot(PD a, PD b) { return a.x * b.x + a.y * b.y; }
ld cross(PD a, PD b) { return a.x * b.y - a.y * b.x; }
ld len(PD a) { return sqrtl(dot(a, a)); }
PD rot(PD a, ld t) { return {a.x * cosl(t) - a.y * sinl(t), a.x * sinl(t) + a.y * cosl(t)}; }
ld area(const vector<PD>& p) {  // 有號面積（逆時針為正）
    ld s = 0; for (size_t i = 0; i < p.size(); i++) s += cross(p[i], p[(i + 1) % p.size()]);
    return s / 2;
}
// 圓 (c, r) 與直線 ab 的交點（相切時回傳兩個相同點）
vector<PD> circle_line(PD c, ld r, PD a, PD b) {
    PD d = b - a;
    ld A = dot(d, d), B = dot(a - c, d), C = dot(a - c, a - c) - r * r, D = B * B - A * C;
    if (D < -EPS) return {};
    ld s = sqrtl(max(D, (ld)0));
    return {a + d * ((-B - s) / A), a + d * ((-B + s) / A)};
}
// 兩圓交點（同心或不相交回傳空）
vector<PD> circle_circle(PD c1, ld r1, PD c2, ld r2) {
    PD d = c2 - c1; ld dd = dot(d, d);
    if (dd < EPS) return {};
    ld a = (r1 * r1 - r2 * r2 + dd) / (2 * dd), h2 = r1 * r1 - a * a * dd;
    if (h2 < -EPS) return {};
    PD p = c1 + d * a, perp{-d.y, d.x};
    ld h = sqrtl(max(h2, (ld)0) / dd);
    return {p + perp * h, p - perp * h};
}
// 弓形面積：圓心到弦的距離為 d（0 ≤ d ≤ r）時，較小那塊的面積
ld segment_area(ld r, ld d) {
    return r * r * acosl(d / r) - d * sqrtl(max((ld)0, r * r - d * d));
}
// 最小包覆圓（隨機增量法，期望 O(n)）
PD circumcenter(PD a, PD b, PD c) {
    PD B = b - a, C = c - a; ld D = 2 * cross(B, C);
    return a + PD{C.y * dot(B, B) - B.y * dot(C, C), B.x * dot(C, C) - C.x * dot(B, B)} / D;
}
pair<PD, ld> min_enclosing_circle(vector<PD> p) {
    shuffle(all(p), mt19937(712));
    PD c = p[0]; ld r = 0;
    for (size_t i = 1; i < p.size(); i++) if (len(p[i] - c) > r + EPS) {
        c = p[i]; r = 0;
        for (size_t j = 0; j < i; j++) if (len(p[j] - c) > r + EPS) {
            c = (p[i] + p[j]) / 2; r = len(p[i] - c);
            for (size_t k = 0; k < j; k++) if (len(p[k] - c) > r + EPS) {
                c = circumcenter(p[i], p[j], p[k]); r = len(p[i] - c);
            }
        }
    }
    return {c, r};
}
// 凸多邊形（逆時針）被有向直線 a→b 切割，保留左側；兩凸多邊形交集 = 用 B 的每條邊切 A，O(nm)
vector<PD> cut_polygon(const vector<PD>& poly, PD a, PD b) {
    vector<PD> res; int n = poly.size();
    for (int i = 0; i < n; i++) {
        PD p = poly[i], q = poly[(i + 1) % n];
        ld cp = cross(b - a, p - a), cq = cross(b - a, q - a);
        if (cp >= -EPS) res.push_back(p);
        if ((cp > EPS && cq < -EPS) || (cp < -EPS && cq > EPS))
            res.push_back(p + (q - p) * (cp / (cp - cq)));
    }
    return res;
}
// 半平面交 O(n log n)：保留每條有向直線 p→p+d 的左側；回傳逆時針凸多邊形，空集合回傳空
// 可能無界時，先加入一個大方框的四條邊
struct HP {
    PD p, d; ld ang;
    HP(PD p, PD d) : p(p), d(d), ang(atan2l(d.y, d.x)) {}
    bool out(PD q) const { return cross(d, q - p) < -EPS; }
};
PD hp_inter(const HP& a, const HP& b) {
    return a.p + a.d * (cross(b.p - a.p, b.d) / cross(a.d, b.d));
}
vector<PD> half_plane_intersection(vector<HP> H) {
    sort(all(H), [](const HP& a, const HP& b) { return a.ang < b.ang; });
    deque<HP> dq;
    for (auto& h : H) {
        while (dq.size() > 1 && h.out(hp_inter(dq.back(), dq[dq.size() - 2]))) dq.pop_back();
        while (dq.size() > 1 && h.out(hp_inter(dq[0], dq[1]))) dq.pop_front();
        if (!dq.empty() && fabsl(cross(h.d, dq.back().d)) < EPS) {
            if (dot(h.d, dq.back().d) < 0) return {};
            if (h.out(dq.back().p)) dq.pop_back(); else continue;
        }
        dq.push_back(h);
    }
    while (dq.size() > 2 && dq[0].out(hp_inter(dq.back(), dq[dq.size() - 2]))) dq.pop_back();
    while (dq.size() > 2 && dq.back().out(hp_inter(dq[0], dq[1]))) dq.pop_front();
    if (dq.size() < 3) return {};
    vector<PD> res;
    for (size_t i = 0; i < dq.size(); i++)
        res.push_back(hp_inter(dq[i], dq[(i + 1) % dq.size()]));
    return res;
}
```

**圓與浮點備忘**

- 點到圓的切線：距離 `d = |P − C|`，切點方向為 `C→P` 旋轉 `±acos(r / d)`，切點 = `C + 單位向量 · r`。
- 圓面積交（兩圓距離 d）：分別用 `segment_area` 算兩個弓形再相加（注意圓心在另一側時要用大弓形 = 圓面積 − 小弓形）。
- 求「最大化最小值」的幾何題常用：二分答案 + 判斷可行（半平面交非空 / 圓覆蓋）。
- 輸出前把 `-0.0000` 修正：`if (fabsl(x) < 5e-10) x = 0;`。

---

## 9. 雜項

**常用 STL**

- `sort(all(v), greater<>())`；自訂比較要符合「嚴格弱序」（不可寫 `<=`）。
- `lower_bound`：第一個 `>= x`；`upper_bound`：第一個 `> x`。
- `nth_element(v.begin(), v.begin() + k, v.end())`：O(n) 找第 k 小。
- `priority_queue` 預設大根堆；小根堆：`priority_queue<T, vector<T>, greater<T>>`。
- `accumulate(all(v), 0LL)`：初值寫 `0LL`，不然會用 `int` 累加而溢位。
- `iota`、`unique`（要先排序）、`next_permutation`（要先排序才能枚舉全部）。
- `bitset<N>`：大量布林運算加速 64 倍，可做子集和 `b |= b << w`。

**輸入輸出**

- 整行輸入：`getline(cin, s)`；混用 `cin >>` 之後要先 `cin.ignore()`。
- 小數輸出：`cout << fixed << setprecision(10) << x;`。
- 讀到 EOF：`while (cin >> x) { ... }`。

<!-- id:dates -->
```cpp
// 日期（公曆）：閏年、每月天數、日期轉流水號（0001-01-01 為 1）、星期（0 = 星期日）
bool leap(int y) { return (y % 4 == 0 && y % 100 != 0) || y % 400 == 0; }
int mdays(int y, int m) {
    static const int d[] = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
    return d[m - 1] + (m == 2 && leap(y));
}
ll day_number(ll y, ll m, ll d) {  // 兩日期相差天數 = 兩個流水號相減
    if (m < 3) { y--; m += 12; }
    return 365 * y + y / 4 - y / 100 + y / 400 + (153 * (m - 3) + 2) / 5 + d - 306;
}
int weekday(int y, int m, int d) { return day_number(y, m, d) % 7; }
// 時刻：HH:MM:SS → h*3600 + m*60 + s；跨午夜的經過時間 = (end − start + 86400) % 86400
```

---

## 10. 複雜度與數值表

| n 上限 | 可接受的複雜度 | 常見解法 |
|---|---|---|
| ≤ 10 | O(n!) | 全排列暴力 |
| ≤ 20 | O(2^n · n) | 位元 DP、枚舉子集 |
| ≤ 40 | O(2^(n/2)) | 折半枚舉 |
| ≤ 500 | O(n^3) | Floyd、區間 DP |
| ≤ 5000 | O(n^2) | 二維 DP |
| ≤ 2·10^5 | O(n log n) / O(n √n) | 排序、線段樹、二分 |
| ≤ 10^6 | O(n) / O(n log n) 小常數 | 雙指標、BIT、線性篩 |
| ≤ 10^9 | O(√n) | 試除法、數論分塊 |
| ≤ 10^18 | O(log n) | 快速冪、矩陣冪、二分 |

約略估計：C++ 每秒可跑 **10^8～3·10^8** 次簡單運算。

| 型別 | 範圍 |
|---|---|
| `int` | ±2.1·10^9（2^31 − 1 = 2147483647） |
| `long long` | ±9.2·10^18（2^63 − 1） |
| `__int128` | ±1.7·10^38 |
| `double` | 有效位數約 15～16 位 |
| `long double` | 有效位數約 18～19 位 |

- 2^10 = 1024；2^20 ≈ 1.05·10^6；2^30 ≈ 1.07·10^9；2^60 ≈ 1.15·10^18。
- 10! = 3628800；13! ≈ 6.2·10^9；20! ≈ 2.4·10^18。

---

## 11. 歷屆題型分析與今年預測

**2022～2025 台灣站共 54 題的解法分布**（2022～2024 依官方題解；2025 沒有書面題解，依題目敘述推測；一題可能同時算進兩類）

| 類型 | 題數 | 代表題 |
|------|----|----------------------|
| 實作 / 模擬 / 字串處理 | 約 10 | 22A 密碼子對照表、22L 直譯器、23A 除以 13 判斷、23D 網格鄰居計數、23M 串列插入、25A、25J、25K 八方向找算式 |
| 數學 / 數論 / 組合 | 約 10 | 22B 著色多項式 + 快速冪、23B 循環小數 → gcd 約分、24B 三角形數、24F **區間篩**、24H 計數 DP + 組合數 mod 998244353、25D 因數、25E xAyB 計數、25H 洗牌排列 |
| 圖論 | 約 17 | BFS/DFS（22D、22F、24D 加狀態、25M）、DSU（22M、24G）、MST（24N、25F gcd 邊權）、最大流 / 匹配（22E、22I）、DAG 最長路（23E、23J 關鍵路徑）、SCC + Dilworth（24K）、尤拉圖構造（25N） |
| 動態規劃 | 約 6 | 22G 類 LCS、22H 分段 DP + 最小包覆圓、23H 背包、24C 位元 DP、24H 計數 DP |
| 資料結構 | 約 4 | 22J 前綴和 + 平衡樹、23C 懶標線段樹（區間翻轉）、24I Trie、24J 單調堆疊 + 線段樹 |
| 幾何 | 約 4 | 22H 最小包覆圓、24L 半平面交 + 三分搜、25C 圓的擺放、25I 圓與直線切割 |
| 貪心 / 排序 | 約 4 | 23F 交換論證排序、24M 排序前後綴、25B、25L |

**觀察**

- 每年 13～14 題，題號不照難度排；每年都有 1～2 題幾乎是送分題（24A、24E）。
- 圖論占比最高，但多半是 BFS、DSU、MST 這類基礎工具的變形，不是冷門演算法。
- 取模常用 **998244353**；計數題常是「組合數 + 簡單 DP」。
- 幾何每年 1～2 題，近兩年偏向**圓**與**凸多邊形交集**，需要 `long double`。
- 今年換到雲林、由新的主辦學校出題，風格可能和前幾年不同，以下預測僅供參考。

**今年較可能出現的題型 → 對應章節**

| 機率 | 題型 | 看到這種題就翻 |
|--|----------|----------|
| 高 | 網格 / 字串模擬、8 方向搜尋 | §4 grid_bfs 的 `dx/dy`、§7 雜湊 |
| 高 | BFS 加狀態、多源 BFS | §4 BFS 加狀態 |
| 高 | gcd、因數、篩法（含區間篩） | §6 numtheory、segsieve、mobius、subgcd |
| 高 | 組合計數 mod 998244353 | §6 modmath（`C(n,k)`）、§5 dp、NTT |
| 高 | DSU / MST 變形 | §3 DSU、§4 Kruskal、Prim |
| 中 | 懶標線段樹、單調堆疊 | §3 segtree（含變形）、§2 單調堆疊 |
| 中 | 位元 DP（n ≤ 12～20） | §5 tsp、sos |
| 中 | DAG / 拓樸 / SCC 縮點 | §4 topo、SCC、DAG 最長路 |
| 中 | 圓、凸多邊形、最小包覆圓 | §8 geo_real |
| 中 | 排列循環、洗牌、置換 | §6 perm |
| 中 | Trie / 前綴查詢 | §7 trie_ac |
| 低 | 最大流 / 匹配、尤拉路徑、HLD、半平面交 | §4 flow、euler、hld、§8 半平面交 |

**模擬出題的共同重點**（從理論派、應用派兩種老師的角度各出一套題）

- 兩套都出的題型：帶權區間排程（§5 wis）、BFS / Dijkstra 加狀態（§4）、MST 或離線 DSU（§3、§4）、懶標線段樹變形（§3）、排容 + 數論（§6 coprime）。
- 決勝通常不在演算法，而在細節：最短路計數只能用原始距離比大小、排容的乘積溢位、凸包遇到共線或重複點、時間跨午夜、樹退化成長鏈造成遞迴過深。
- 應用型故事（雲林在地題材）要先抽象成經典模型再寫，例如「曬場時段」就是區間排程、「通訊半徑」就是 MST 的最大邊。

**解題時的判斷順序**

1. 先看資料範圍（§10）決定複雜度，再回頭想做法。
2. 能不能二分答案？能不能排序後貪心？能不能用前綴和 / 差分？
3. 「計數 + 取模」→ 組合數或 DP；「最小化最大值」→ 二分答案。
4. 圖的題目先問：有沒有環？是不是樹？邊權是否非負？
5. 小範圍先寫暴力找規律，特別是數學題與賽局題。