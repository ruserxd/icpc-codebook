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

**樹的技巧**：樹直徑 = 從任一點 BFS 到最遠點 A，再從 A BFS 到最遠點 B，dist(A, B) 即為直徑。子樹查詢 → Euler tour（進入時間 `tin`、離開時間 `tout`），子樹 = 區間 `[tin, tout]`，再套 BIT / 線段樹。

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