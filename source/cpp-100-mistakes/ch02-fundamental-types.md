# 第 2 章 基本类型与转换

[返回目录](README.md)

C++ 的内建类型带着 C 的历史包袱:有符号/无符号、隐式转换、整型提升、未定义的溢出行为。本章的错误看似「基础」,却是安全漏洞与玄学 bug 的高发区。

---

### #7 有符号 / 无符号混用比较

**现象 / 错误示例**

```cpp
#include <vector>
void f(const std::vector<int>& v) {
    for (int i = 0; i <= v.size() - 1; ++i) {  // v.size() 是无符号
        // 当 v 为空时，v.size()-1 回绕成极大的无符号数，循环几乎无限执行
    }
}
```

**为什么错**

比较 `int` 与 `size_t` 时,有符号数被隐式转换为无符号数。`v.size() - 1` 在 `size()==0` 时不是 `-1` 而是 `SIZE_MAX`,循环条件恒真。这不是 UB,但结果几乎肯定不是你想要的。

**正确做法**

```cpp
#include <vector>
void f(const std::vector<int>& v) {
    for (std::size_t i = 0; i < v.size(); ++i) { /* ... */ }  // 统一无符号，用 <
    // 或直接用范围 for，避免索引运算
    for (int x : v) { (void)x; }
}
```

统一比较双方的符号性;能用范围 `for` 就别手写索引。开启 `-Wsign-compare` 让编译器帮你抓。

**适用标准**：C++98 遗留(范围 for 为 C++11)。

**相关准则**：ES.100、ES.102

---

### #8 有符号整型溢出是未定义行为

**现象 / 错误示例**

```cpp
#include <climits>
int f(int x) {
    return x + 1;   // 当 x == INT_MAX 时，x+1 是未定义行为(UB)
}

bool check(int a, int b) {
    return a + b > a;   // 想检测溢出，但溢出本身已是 UB，编译器可能直接优化掉
}
```

**为什么错**

**有符号整型溢出是未定义行为(UB)**,不是「回绕」。编译器可据此假设溢出永不发生,从而把 `a + b > a` 优化成 `b > 0`,让你的「溢出检测」失效。无符号溢出才有定义(按模 2ⁿ 回绕)。

**正确做法**

```cpp
#include <cstdint>
#include <limits>

// C++20：标准库直接提供安全比较/运算
// 手写溢出前检查
bool add_overflows(int a, int b) {
    if (b > 0 && a > std::numeric_limits<int>::max() - b) return true;
    if (b < 0 && a < std::numeric_limits<int>::min() - b) return true;
    return false;
}

// 或用编译器内建：__builtin_add_overflow（GCC/Clang），C++26 <numeric> 有 add_sat 等
```

**适用标准**：C++11(`numeric_limits`);饱和运算 `add_sat` 为 C++26。

**相关准则**：ES.103、ES.104

---

### #9 隐式窄化转换丢失数据

**现象 / 错误示例**

```cpp
void f() {
    double d = 3.99;
    int n = d;          // 静默截断为 3，无警告（传统初始化）

    long big = 300;
    char c = big;       // 静默窄化，值溢出 char 范围，实现定义/回绕
}
```

**为什么错**

传统的拷贝初始化允许隐式窄化转换(narrowing conversion),静默丢失精度或数值范围,是数据损坏和安全问题的常见来源。

**正确做法**

```cpp
void f() {
    double d = 3.99;
    int n{static_cast<int>(d)};   // 明确表达「我知道要截断」

    // 花括号初始化会拒绝窄化，把隐患变成编译错误
    // int m{d};   // 错误：narrowing conversion，编译不过（好事）

    int m = static_cast<int>(d);  // 需要转换时，显式 static_cast
}
```

用花括号初始化 `{}` 让窄化在编译期被拒绝;确需转换时用显式 `static_cast` 表达意图。

**适用标准**：花括号初始化的窄化检查为 C++11。

**相关准则**：ES.46、ES.23

---

### #10 用 `==` 比较浮点数

**现象 / 错误示例**

```cpp
#include <cmath>
bool f() {
    double a = 0.1 + 0.2;
    return a == 0.3;   // 返回 false！0.1+0.2 != 0.3（二进制浮点表示误差）
}
```

**为什么错**

`0.1`、`0.2`、`0.3` 都无法用二进制浮点精确表示,`0.1 + 0.2` 的结果与 `0.3` 存在微小误差,`==` 判等失败。直接比较浮点数几乎总是错的。

**正确做法**

```cpp
#include <cmath>
#include <algorithm>

bool nearly_equal(double a, double b, double eps = 1e-9) {
    // 结合绝对与相对容差，适应大小不同的数值
    double diff = std::fabs(a - b);
    if (diff <= eps) return true;
    return diff <= eps * std::max(std::fabs(a), std::fabs(b));
}
```

用带容差(epsilon)的近似比较;容差需结合场景选择,单纯的固定绝对值在大数时会失效。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：ES.100(数值一致性)

---

### #11 用浮点表示货币金额

**现象 / 错误示例**

```cpp
double price = 19.99;
double total = 0.0;
for (int i = 0; i < 100; ++i) total += price;  // 累积浮点误差
// total 可能是 1998.9999999999... 而不是 1999.00
```

**为什么错**

金额需要精确的十进制运算,而 `double` 是二进制浮点,无法精确表示大多数十进制小数。累加会放大误差,导致对账、结算出错。

**正确做法**

```cpp
#include <cstdint>
// 用最小货币单位（分）以整数存储
std::int64_t price_cents = 1999;      // 19.99 元 = 1999 分
std::int64_t total_cents = 0;
for (int i = 0; i < 100; ++i) total_cents += price_cents;  // 精确
// 展示时再格式化为「元.分」
```

用整数存最小货币单位(分),或使用定点/十进制库。永远不要用 `float`/`double` 存钱。

**适用标准**：C++11(`cstdint`)。

**相关准则**：无(领域约束)

---

### #12 假设 `char` 有符号或无符号

**现象 / 错误示例**

```cpp
char c = 0xFF;          // 在 char 为有符号的平台上，这是 -1
if (c == 0xFF) {        // 比较时 c 被提升为 int(-1)，0xFF 是 255，永不相等
    // 走不到这里
}

#include <cctype>
void bad(char c) {
    std::isspace(c);    // 若 c 为负且非 EOF，传给 isspace 是 UB
}
```

**为什么错**

`char` 是否有符号是**实现定义**的(取决于平台/编译器)。把 `char` 当作能存 0–255 的字节,或直接把可能为负的 `char` 传给 `<cctype>` 函数,会引发比较错误甚至 UB。

**正确做法**

```cpp
#include <cctype>
#include <cstdint>

std::uint8_t b = 0xFF;                 // 明确要「字节」时用 unsigned char / uint8_t

void ok(char c) {
    // 传给 cctype 函数前，先转成 unsigned char 再转 int
    if (std::isspace(static_cast<unsigned char>(c))) { /* ... */ }
}
```

需要字节语义时用 `unsigned char` / `std::uint8_t`;调用 `<cctype>` 前先 `static_cast<unsigned char>`。

**适用标准**：C++98 遗留(`cstdint` 为 C++11)。

**相关准则**：无

---

### #13 位移超过位宽是未定义行为

**现象 / 错误示例**

```cpp
unsigned f(unsigned x, int n) {
    return x << n;   // 当 n >= 32（对 32 位 unsigned）或 n < 0 时是 UB
}

int g() {
    int v = 1;
    return v << 31;  // 移入符号位/超范围，UB（对 32 位 int）
}
```

**为什么错**

移位计数 `n` 若为负、或大于等于操作数的位宽,是**未定义行为(UB)**。对有符号数,若结果无法用其类型表示也可能是 UB。这类代码在不同平台/优化等级下表现迥异。

**正确做法**

```cpp
#include <climits>
unsigned f(unsigned x, int n) {
    if (n < 0 || n >= static_cast<int>(sizeof(unsigned) * CHAR_BIT))
        return 0;               // 先约束移位计数
    return x << n;
}
// 需要循环移位时，用 C++20 <bit> 的 std::rotl / std::rotr
```

移位前确保计数在 `[0, 位宽)` 内;有符号数尽量改用无符号做位运算。

**适用标准**：C++98 遗留;`std::rotl`/`std::rotr` 为 C++20。

**相关准则**：ES.103

---

### #14 `int` 与 `size_t` 混用导致回绕

**现象 / 错误示例**

```cpp
#include <string>
int find_pos(const std::string& s, char c) {
    for (int i = 0; i < static_cast<int>(s.size()); ++i)
        if (s[i] == c) return i;
    return -1;
}

void caller(const std::string& s) {
    int pos = find_pos(s, 'x');
    std::size_t idx = pos;       // pos 为 -1 时，idx 变成 SIZE_MAX
    if (idx < s.size()) { /* 逻辑错乱 */ }
}
```

**为什么错**

`size_t` 是无符号类型。把可能为负的 `int`(如 `-1`「未找到」)赋给 `size_t` 会回绕成极大值,后续的索引/长度判断全部错乱。混用有符号与无符号是索引 bug 的重灾区。

**正确做法**

```cpp
#include <string>
// 沿用标准库约定：用 size_type 与 npos 表达「未找到」
std::string::size_type find_pos(const std::string& s, char c) {
    auto p = s.find(c);
    return p;                    // 未找到时返回 std::string::npos
}

void caller(const std::string& s) {
    if (auto p = find_pos(s, 'x'); p != std::string::npos) { /* 命中 */ }
}
```

索引/长度统一用 `size_t`(或容器的 `size_type`),用 `npos` 而非 `-1` 表示「无」。

**适用标准**：`if` 初始化语句为 C++17;其余 C++98 遗留。

**相关准则**：ES.107

---

### #15 误用 `auto` 丢失引用 / const

**现象 / 错误示例**

```cpp
#include <map>
#include <string>
void f(std::map<std::string, int>& m) {
    for (auto entry : m) {        // auto 推导为 value_type，逐个拷贝键值对
        entry.second = 0;         // 改的是副本，m 原封不动
    }

    auto& first = m.begin()->first;  // first 是 const（map 的 key 不可变），OK
    // 但下面这种：
    const int x = 42;
    auto y = x;                   // y 是 int，丢掉了 const（有时是想要的，有时不是）
}
```

**为什么错**

`auto` 默认按值推导,会**剥离引用与顶层 const**,导致本想引用/修改原对象却操作了副本;既浪费拷贝又逻辑出错。

**正确做法**

```cpp
#include <map>
#include <string>
void f(std::map<std::string, int>& m) {
    for (auto& entry : m) {       // 引用，能就地修改且避免拷贝
        entry.second = 0;
    }
    for (const auto& entry : m) { // 只读遍历，明确 const 引用
        (void)entry;
    }
}
```

遍历/绑定已有对象时,根据意图使用 `auto&` 或 `const auto&`,只在确实需要独立副本时用裸 `auto`。

**适用标准**：C++11(`auto` 与范围 for)。

**相关准则**：ES.11、ES.71
