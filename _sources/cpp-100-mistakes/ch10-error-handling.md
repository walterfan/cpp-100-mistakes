# 第 10 章 错误处理

[返回目录](README.md)

C++ 有异常、错误码、`std::optional`/`std::expected` 等多种错误处理机制。用错机制、破坏异常安全、或在错误的地方抛异常,都会带来资源泄漏、程序终止或难以维护的代码。

---

### #86 析构函数抛异常

**现象 / 错误示例**

```cpp
struct Writer {
    ~Writer() {
        flush();          // flush 可能抛异常；析构默认 noexcept → 抛出即 std::terminate
    }
};
void f() {
    Writer w;
    throw std::runtime_error("x");   // 栈展开中若 w 析构再抛异常 → 直接终止程序
}
```

**为什么错**

C++11 起析构函数默认是 `noexcept`。从析构抛异常会调用 `std::terminate()`。更糟的是,若异常正在传播、栈展开过程中某对象析构又抛异常,同样会直接终止程序。

**正确做法**

```cpp
struct Writer {
    void close() { flush(); }        // 可能失败的收尾放到显式方法，让调用方处理
    ~Writer() noexcept {
        try { flush(); } catch (...) { /* 记录日志，绝不外抛 */ }
    }
};
```

析构函数绝不抛异常;可能失败的清理放到显式的 `close()` 方法;析构里若必须做,就 `try/catch` 吞掉并记录。参见 [#84](ch09-concurrency.md#84-在析构中做阻塞-io)。

**适用标准**：C++11(析构默认 `noexcept`)。

**相关准则**：C.36、E.16

---

### #87 从 move 操作抛异常

**现象 / 错误示例**

```cpp
#include <vector>
struct Widget {
    std::vector<int> data;
    Widget(Widget&& o) {              // 未标 noexcept，且实现里可能抛
        data = o.data;                // 用了拷贝而非移动，可能抛 bad_alloc
    }
};
// std::vector<Widget> 扩容时无法安全使用移动 → 退化为拷贝，性能大损
```

**为什么错**

若移动操作可能抛异常,标准容器在扩容等场景无法提供强异常安全保证,会**退化为拷贝**(见 [#38](ch05-move-semantics.md#38-move-构造--赋值未标-noexcept))。而一个真正的移动本不该分配/抛异常。

**正确做法**

```cpp
#include <vector>
#include <utility>
struct Widget {
    std::vector<int> data;
    Widget(Widget&& o) noexcept : data(std::move(o.data)) {}   // 真移动，不抛
    Widget& operator=(Widget&& o) noexcept {
        data = std::move(o.data);
        return *this;
    }
};
```

移动操作应实现为**真正的资源转移**(不分配、不抛)并标 `noexcept`。

**适用标准**：C++11。

**相关准则**：C.66、E.16

---

### #88 忽略返回的错误码

**现象 / 错误示例**

```cpp
#include <cstdio>
void f() {
    FILE* fp = std::fopen("data.txt", "r");
    // 没检查 fp 是否为 nullptr（打开失败）
    char buf[100];
    std::fread(buf, 1, 100, fp);   // fp 为空 → 崩溃；或忽略 fread 的返回值
}
```

**为什么错**

C 风格 API 和部分 C++ API 通过返回值/错误码报告失败。忽略这些返回值会让错误被静默吞掉,程序在错误状态下继续运行,最终以更难定位的方式崩溃。

**正确做法**

```cpp
#include <cstdio>
#include <system_error>
void f() {
    FILE* fp = std::fopen("data.txt", "r");
    if (!fp) throw std::system_error(errno, std::generic_category(), "open failed");
    // ... 检查每个 I/O 调用的返回值 ...
    std::fclose(fp);
}

// 现代做法：用 [[nodiscard]] 标注不可忽略的返回值，让编译器警告
[[nodiscard]] int compute();
```

检查每个可能失败的返回值;给重要的返回值加 `[[nodiscard]]`,让「忽略返回值」变成编译警告。优先用 RAII 封装 C 资源。

**适用标准**：`[[nodiscard]]` 为 C++17;其余 C++98 遗留。

**相关准则**：E.2、F.20

---

### #89 `catch(...)` 吞掉异常

**现象 / 错误示例**

```cpp
void f() {
    try {
        doWork();
    } catch (...) {
        // 什么都不做，异常被彻底吞掉 → 问题被掩盖，无从排查
    }
}
```

**为什么错**

`catch(...)` 捕获一切却不处理、不记录、不重抛,会把真正的错误完全隐藏,程序带着损坏的状态继续运行,是最难排查的一类 bug 来源。

**正确做法**

```cpp
#include <stdexcept>
#include <iostream>
void f() {
    try {
        doWork();
    } catch (const std::exception& e) {
        std::cerr << "error: " << e.what() << '\n';   // 至少记录
        throw;                                         // 需要时重抛，别静默吞掉
    }
}
```

只捕获你能真正处理的异常;`catch(...)` 若使用,至少要记录日志,通常还应重抛(`throw;`)。绝不空 `catch` 吞异常。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：E.15、E.17

---

### #90 非异常安全的资源获取顺序

**现象 / 错误示例**

```cpp
struct Resource { Resource(); };
struct Manager {
    Resource* a;
    Resource* b;
    Manager() {
        a = new Resource();
        b = new Resource();   // 若这里抛异常，a 已分配但 Manager 未构造完 → 析构不会调用 → 泄漏
    }
    ~Manager() { delete a; delete b; }
};
```

**为什么错**

构造函数抛异常时,该对象**未完成构造**,其析构函数**不会被调用**。因此构造中途已分配的裸资源(如 `a`)会泄漏——析构里的 `delete a` 永远执行不到。

**正确做法**

```cpp
#include <memory>
struct Resource { Resource(); };
struct Manager {
    std::unique_ptr<Resource> a = std::make_unique<Resource>();
    std::unique_ptr<Resource> b = std::make_unique<Resource>();
    // 若 b 构造抛异常，已构造的成员 a 会被自动析构（成员的逆序析构） → 不泄漏
};
```

用 RAII 成员:构造中途抛异常时,**已完成构造的成员会被自动逆序析构**,无需手写析构、天然异常安全。参见 [#22](ch03-memory-raii.md#22-异常路径下手动-delete-泄漏)。

**适用标准**：C++11/14。

**相关准则**：E.6、C.41

---

### #91 用异常处理正常控制流

**现象 / 错误示例**

```cpp
#include <stdexcept>
#include <map>
#include <string>
int lookup(const std::map<std::string, int>& m, const std::string& k) {
    try {
        return m.at(k);              // 把「键不存在」当异常处理
    } catch (const std::out_of_range&) {
        return -1;                   // 每次未命中都抛+catch，代价高
    }
}
```

**为什么错**

异常适用于**异常/罕见**情况,抛出和栈展开代价较高。把「查找未命中」这类**预期内的正常分支**用异常处理,既慢又晦涩,违背异常的设计初衷。

**正确做法**

```cpp
#include <map>
#include <optional>
#include <string>
std::optional<int> lookup(const std::map<std::string, int>& m, const std::string& k) {
    auto it = m.find(k);
    if (it == m.end()) return std::nullopt;   // 正常返回「无」，不抛异常
    return it->second;
}
```

预期内的「失败/缺失」用返回值表达(`std::optional`、`std::expected`、错误码);异常留给真正异常的情况。

**适用标准**：`optional` 为 C++17;`expected` 为 C++23。

**相关准则**：E.3

---

### #92 `noexcept` 标注不当

**现象 / 错误示例**

```cpp
#include <vector>
int compute(std::vector<int>& v) noexcept {   // 声称不抛
    v.reserve(1000000000);                     // 可能抛 std::bad_alloc / length_error
    return v.size();                           // 一旦抛出 → 直接 std::terminate
}
```

**为什么错**

`noexcept` 是一种承诺:此函数不会抛异常。若标了 `noexcept` 却实际抛出,程序直接 `std::terminate()`,没有挽回余地。给可能抛异常的函数乱标 `noexcept` 埋下了终止程序的地雷。

**正确做法**

```cpp
#include <vector>
// 只对「真正保证不抛」的函数标 noexcept：移动操作、swap、析构、简单访问器等
struct Widget {
    int x;
    int get() const noexcept { return x; }          // 确实不抛
    void swap(Widget& o) noexcept { std::swap(x, o.x); }
};

int compute(std::vector<int>& v) {                  // 可能抛就不标 noexcept
    v.reserve(1000);
    return static_cast<int>(v.size());
}
```

只给**确实不会抛**的函数(移动、`swap`、析构、平凡访问器)标 `noexcept`;不确定就不标。错误的 `noexcept` 比不标更危险。

**适用标准**：C++11。

**相关准则**：E.12、C.66

---

### #93 跨模块边界抛异常

**现象 / 错误示例**

```cpp
// 在动态库(.so/.dll)的导出边界直接抛 C++ 异常
extern "C" int plugin_process(const char* data);   // C 接口
int plugin_process(const char* data) {
    if (!data) throw std::invalid_argument("null");  // 跨 ABI/语言边界抛异常
    // 调用方是 C 或用不同编译器/运行时编译的模块 → 未定义行为/崩溃
    return 0;
}
```

**为什么错**

C++ 异常依赖具体的 ABI 和运行时。跨越 DLL/SO 边界、`extern "C"` 接口、或不同编译器/运行时构建的模块抛异常,异常无法被正确捕获或展开,导致**未定义行为**或崩溃。

**正确做法**

```cpp
#include <stdexcept>
extern "C" int plugin_process(const char* data) noexcept {   // 边界处不外抛
    try {
        if (!data) return -1;        // 用错误码跨边界报告
        // ... 内部可用异常 ...
        return 0;
    } catch (...) {
        return -2;                   // 把异常转换成错误码，绝不越过边界
    }
}
```

在模块/ABI 边界处用 `try/catch` 把异常转换成错误码或状态返回;不要让 C++ 异常穿越 `extern "C"` 或动态库边界。

**适用标准**：C++11(`noexcept`);问题本身 C++98 遗留。

**相关准则**：E.31
