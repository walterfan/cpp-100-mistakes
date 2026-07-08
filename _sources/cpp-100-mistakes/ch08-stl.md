# 第 8 章 标准库容器与算法

[返回目录](README.md)

STL 容器和算法极大提升了生产力,但也埋着一批「用法正确才安全」的陷阱:迭代器失效、越界不检查、算法误用。本章逐一拆解。

---

### #65 迭代器失效后继续使用

**现象 / 错误示例**

```cpp
#include <vector>
void f() {
    std::vector<int> v{1, 2, 3, 4};
    for (auto it = v.begin(); it != v.end(); ++it) {
        if (*it % 2 == 0)
            v.erase(it);      // erase 后 it 失效，++it 是未定义行为
    }
}
```

**为什么错**

`vector::erase` 会使被删元素及其之后的迭代器**失效**。继续 `++it` 或解引用失效迭代器是**未定义行为(UB)**。不同容器的失效规则各异,但「失效后继续用」一律是错。

**正确做法**

```cpp
#include <vector>
void f() {
    std::vector<int> v{1, 2, 3, 4};
    for (auto it = v.begin(); it != v.end(); ) {
        if (*it % 2 == 0) it = v.erase(it);   // erase 返回下一个有效迭代器
        else ++it;
    }
    // 或直接用 std::erase(v, ...)（C++20）见 #69
}
```

`erase` 会返回下一个有效迭代器,用它更新循环变量;或使用 C++20 的 `std::erase`/`std::erase_if`。

**适用标准**：C++98 遗留(`erase` 返回迭代器对关联容器为 C++11)。

**相关准则**：ES.107、SL.con.2

---

### #66 遍历 `vector` 时改变其大小

**现象 / 错误示例**

```cpp
#include <vector>
void f() {
    std::vector<int> v{1, 2, 3};
    for (int x : v) {
        if (x == 2) v.push_back(x);   // push_back 可能触发重分配 → 所有迭代器失效
    }                                  // 范围 for 底层的迭代器随之失效 → UB
}
```

**为什么错**

范围 `for` 在开始时缓存了 `begin()`/`end()`。循环体内 `push_back` 若引发容量增长(重分配),整个底层缓冲区搬家,缓存的迭代器全部失效,后续访问是**未定义行为(UB)**。

**正确做法**

```cpp
#include <vector>
void f() {
    std::vector<int> v{1, 2, 3};
    std::vector<int> toAdd;
    for (int x : v)
        if (x == 2) toAdd.push_back(x);   // 收集要新增的，遍历中不改 v
    v.insert(v.end(), toAdd.begin(), toAdd.end());
}
```

遍历期间不要改变容器大小;把新增/删除项先收集起来,遍历结束后统一处理。或预先 `reserve` 并用索引遍历(仍需谨慎)。

**适用标准**：C++11(范围 for)。

**相关准则**：ES.107

---

### #67 `operator[]` 越界不做边界检查

**现象 / 错误示例**

```cpp
#include <vector>
int f(const std::vector<int>& v) {
    return v[v.size()];   // 越界访问，未定义行为（不抛异常、不检查）
}
```

**为什么错**

`std::vector`/`std::array` 的 `operator[]` **不做边界检查**,越界访问是**未定义行为(UB)**,可能读到垃圾、崩溃或成为安全漏洞。它不像某些语言那样抛异常。

**正确做法**

```cpp
#include <vector>
#include <stdexcept>
int f(const std::vector<int>& v, std::size_t i) {
    return v.at(i);       // at() 越界时抛 std::out_of_range，可控
    // 或在访问前显式检查 i < v.size()
}
```

需要边界安全时用 `at()`(越界抛异常);或在 `operator[]` 前自行确保索引有效。调试期可用带检查的标准库实现(如 `_GLIBCXX_ASSERTIONS`)。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：ES.107、SL.con.3

---

### #68 `map::operator[]` 意外插入默认值

**现象 / 错误示例**

```cpp
#include <map>
#include <string>
int getCount(std::map<std::string, int>& m, const std::string& key) {
    return m[key];        // 若 key 不存在，会「插入」一个默认值 0，并返回它
}                          // 只是想查询，却悄悄改了 map；且对 const map 无法编译
```

**为什么错**

`std::map::operator[]` 在键不存在时会**默认构造并插入**一个值。用它做「查询」会产生意外的插入(改变容器、增大内存、破坏统计),而且不能用于 `const map`。

**正确做法**

```cpp
#include <map>
#include <string>
int getCount(const std::map<std::string, int>& m, const std::string& key) {
    auto it = m.find(key);
    return it != m.end() ? it->second : 0;   // 只查询，不插入
}
// C++20：m.contains(key) 判断是否存在
```

只读查询用 `find`/`contains`;只有确实想「不存在则插入」时才用 `operator[]`。

**适用标准**：`contains` 为 C++20;其余 C++98 遗留。

**相关准则**：SL.con.3

---

### #69 `erase-remove` 惯用法误用

**现象 / 错误示例**

```cpp
#include <vector>
#include <algorithm>
void f(std::vector<int>& v) {
    std::remove(v.begin(), v.end(), 42);   // remove 不真正删除元素！
    // 只是把「保留的元素」前移，返回新逻辑末尾；容器 size 不变，尾部是残留值
}
```

**为什么错**

`std::remove` 不能改变容器大小(算法不持有容器),它只把要保留的元素移到前面并返回新的逻辑末尾迭代器,尾部残留旧值。只调 `remove` 不 `erase`,元素并未真正删除。

**正确做法**

```cpp
#include <vector>
#include <algorithm>
void f(std::vector<int>& v) {
    // C++98/11/14/17：erase-remove 惯用法
    v.erase(std::remove(v.begin(), v.end(), 42), v.end());

    // C++20：一步到位
    std::erase(v, 42);
}
```

`remove` 必须配合容器的 `erase` 才能真正删除(erase-remove 惯用法);C++20 起直接用 `std::erase`/`std::erase_if`。

**适用标准**：erase-remove 为 C++98 遗留;`std::erase` 为 C++20。

**相关准则**：SL.con.2

---

### #70 `std::vector<bool>` 特化陷阱

**现象 / 错误示例**

```cpp
#include <vector>
void f() {
    std::vector<bool> v{true, false, true};
    auto& ref = v[0];       // 错误：v[0] 返回的是代理对象，不是真正的 bool&
    bool* p = &v[0];        // 错误：无法取到 bool 的地址（元素是位压缩存储）
}
```

**为什么错**

`std::vector<bool>` 是一个**特化**,为省空间按位压缩存储,`operator[]` 返回的是**代理对象(proxy)**而非 `bool&`。因此不能取地址、不能绑定 `bool&`,与普通容器行为不一致,常令泛型代码出错。

**正确做法**

```cpp
#include <vector>
#include <deque>
#include <cstdint>
void f() {
    std::deque<bool> d{true, false};        // 或用 vector<char>/vector<uint8_t>
    std::vector<std::uint8_t> flags{1, 0};  // 需要真正的元素引用/地址时
    bool val = flags[0];
}
```

需要正常的元素语义(引用、取地址、泛型一致性)时,改用 `std::deque<bool>`、`std::vector<char>` 或 `std::vector<std::uint8_t>`。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：SL.con.1

---

### #71 传递失效的 `end()`

**现象 / 错误示例**

```cpp
#include <vector>
#include <algorithm>
void f(std::vector<int>& v) {
    auto last = v.end();
    v.push_back(99);                 // 可能重分配 → last 失效
    std::find(v.begin(), last, 5);   // 用了失效的 last，UB
}
```

**为什么错**

保存下来的 `end()`(或任何迭代器)在容器被修改(尤其是重分配)后可能失效,之后再用于算法是**未定义行为(UB)**。

**正确做法**

```cpp
#include <vector>
#include <algorithm>
void f(std::vector<int>& v) {
    v.push_back(99);
    std::find(v.begin(), v.end(), 5);   // 每次都取最新的 begin()/end()
}
```

不要缓存跨越「可能修改容器」操作的迭代器;在算法调用点现取 `begin()`/`end()`。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：ES.107

---

### #72 算法谓词有副作用

**现象 / 错误示例**

```cpp
#include <vector>
#include <algorithm>
int counter = 0;
void f(std::vector<int>& v) {
    // 谓词修改外部状态：std::remove_if 可能多次调用/拷贝谓词，副作用次数不可靠
    std::remove_if(v.begin(), v.end(), [](int x) { ++counter; return x < 0; });
}
```

**为什么错**

标准算法可能**多次拷贝**谓词对象、以未指定的次数/顺序调用它。带副作用(修改外部状态、依赖调用次数)的谓词会产生不可靠的结果。

**正确做法**

```cpp
#include <vector>
#include <algorithm>
void f(std::vector<int>& v) {
    // 谓词保持无副作用、纯函数
    auto isNeg = [](int x) { return x < 0; };
    long removed = std::count_if(v.begin(), v.end(), isNeg);  // 需要计数就单独算
    std::erase_if(v, isNeg);                                   // C++20
    (void)removed;
}
```

传给算法的谓词应为**无副作用的纯函数**;需要副作用(如计数)时用专门的算法(`count_if`)或显式循环。

**适用标准**：`erase_if` 为 C++20;其余 C++98 遗留。

**相关准则**：SL.con、F.10

---

### #73 缺少 `reserve` 导致多次重分配

**现象 / 错误示例**

```cpp
#include <vector>
std::vector<int> build(int n) {
    std::vector<int> v;
    for (int i = 0; i < n; ++i)
        v.push_back(i);        // 已知总量却不 reserve → 多次重分配 + 元素搬移
    return v;
}
```

**为什么错**

`vector` 容量不足时按倍数增长并搬移全部元素。已知最终大小却不预留容量,会产生多次重分配和拷贝/移动,浪费时间且可能引发不必要的迭代器失效。

**正确做法**

```cpp
#include <vector>
std::vector<int> build(int n) {
    std::vector<int> v;
    v.reserve(n);              // 一次分配足够容量
    for (int i = 0; i < n; ++i)
        v.push_back(i);
    return v;
}
```

已知或可估算元素数量时,先 `reserve`。参见 [#100](ch12-performance.md#100-循环内-string--重复分配)。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：Per.7、SL.con

---

### #74 `emplace_back` 与 `push_back` 误用

**现象 / 错误示例**

```cpp
#include <vector>
#include <string>
void f() {
    std::vector<std::string> v;
    v.emplace_back("hello");        // 好：原地构造，避免临时对象
    std::string s = "world";
    v.emplace_back(std::move(s));   // 好

    std::vector<int> nums;
    nums.emplace_back(3);           // 与 push_back(3) 无差别，别迷信 emplace 更快

    // 误区：emplace_back 会绕过 explicit 构造，可能引入本不该允许的构造
}
```

**为什么错**

`emplace_back` 用参数**原地构造**元素,对「需要构造临时对象再拷贝」的场景更省;但对已是目标类型的值,它与 `push_back` 无差别。此外 `emplace_back` 会调用可能是 `explicit` 的构造函数,偶尔引入不期望的隐式构造。盲目全用 `emplace_back` 并非总更优、也可能降低可读性。

**正确做法**

```cpp
#include <vector>
#include <string>
void f() {
    std::vector<std::string> v;
    v.emplace_back("hello");        // 从构造参数建元素：用 emplace_back
    std::string s = "world";
    v.push_back(std::move(s));      // 已有对象、语义清晰：用 push_back + move
}
```

「用构造参数就地建对象」时用 `emplace_back`;「已有一个对象要放进去」时用 `push_back`,可读性更好。不要因为「听说 emplace 更快」就无脑替换。

**适用标准**：`emplace_back` 为 C++11。

**相关准则**：SL.con
