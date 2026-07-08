# 第 11 章 标准库与 API 使用

[返回目录](README.md)

现代 C++ 标准库提供了 `string_view`、`span`、`chrono`、随机数引擎等强大工具,但它们各有「用法契约」。误用往往表现为悬垂、单位错误或性能问题。

---

### #94 `string_view` / `span` 悬垂

**现象 / 错误示例**

```cpp
#include <string_view>
#include <string>
std::string_view getName() {
    std::string name = "Alice";
    return name;              // name 是局部对象，返回后销毁 → string_view 悬垂
}                             // 调用者拿到指向已销毁存储的 view

std::string_view sv = std::string("temp");   // 绑定到临时对象 → 语句结束即悬垂
```

**为什么错**

`std::string_view` 和 `std::span` 是**非拥有(non-owning)**的视图,只保存指针 + 长度,不延长被观察对象的生命周期。若底层字符串/数组已销毁(局部变量返回、绑定临时量),视图即**悬垂**,访问是 use-after-free、**未定义行为(UB)**。

**正确做法**

```cpp
#include <string_view>
#include <string>
std::string getName() {
    return "Alice";          // 需要返回/存储时，返回拥有型 std::string
}

void use(std::string_view sv);   // 作为函数「入参」时用 string_view 很合适（只借用）
void caller() {
    std::string s = "Alice";
    use(s);                  // s 在调用期间存活，安全
}
```

`string_view`/`span` 只用作**函数参数**(生命周期短于实参);需要**存储或返回**时,持有拥有型对象(`std::string`/`std::vector`)。绝不让视图绑定临时量或局部变量。参见 [#19](ch03-memory-raii.md#19-悬垂指针-use-after-free)。

**适用标准**：`string_view` 为 C++17;`span` 为 C++20。

**相关准则**：F.24、Lifetime 规则

---

### #95 `c_str()` 生命周期问题

**现象 / 错误示例**

```cpp
#include <string>
#include <cstring>
const char* getCStr() {
    std::string s = "hello";
    return s.c_str();        // s 析构后，返回的指针悬垂
}

const char* p = (std::string("a") + "b").c_str();   // 临时 string 已销毁 → 悬垂
```

**为什么错**

`std::string::c_str()` 返回指向字符串**内部存储**的指针,其有效期不超过该字符串对象(且下次修改字符串也会失效)。把它返回、或从临时 string 上取,都会得到悬垂指针。

**正确做法**

```cpp
#include <string>
std::string getStr() {
    return "hello";          // 返回 string 本身，让调用者管理生命周期
}
void useC(const char* p);
void caller() {
    std::string s = "hello";
    useC(s.c_str());         // s 在调用期间存活，c_str() 有效
}
```

`c_str()` 的结果只在源字符串存活且未被修改期间有效;需要传给 C API 时,确保源 `std::string` 在整个调用期间存活。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：F.24、SL.str.2

---

### #96 `std::chrono` 单位混用

**现象 / 错误示例**

```cpp
#include <chrono>
#include <thread>
void wait(long timeout) {                     // timeout 到底是秒、毫秒还是微秒？
    std::this_thread::sleep_for(std::chrono::milliseconds(timeout));
    // 调用方以为传的是秒，实际按毫秒处理 → 时间差 1000 倍
}
```

**为什么错**

用裸整数表示时间,单位信息丢失,调用方和实现方对单位的理解一旦不一致,就产生数量级的时间错误。这类 bug 在超时、限速逻辑里危害极大。

**正确做法**

```cpp
#include <chrono>
#include <thread>
// 用带单位的 chrono 类型作为接口，编译期强制单位正确
void wait(std::chrono::milliseconds timeout) {
    std::this_thread::sleep_for(timeout);
}
void caller() {
    using namespace std::chrono_literals;
    wait(500ms);             // 明确 500 毫秒
    wait(2s);                // 2 秒自动转换为毫秒，类型安全
    // wait(500);            // 编译错误：裸整数不能隐式转成 milliseconds（好事）
}
```

接口用 `std::chrono::duration` 类型(如 `milliseconds`)而非裸整数;不同单位之间由 `chrono` 自动、安全地转换。C++14 起可用 `500ms`、`2s` 等字面量。

**适用标准**：`chrono` 为 C++11;时间字面量为 C++14。

**相关准则**：无(类型安全实践)

---

### #97 误用 C 的 `rand()`

**现象 / 错误示例**

```cpp
#include <cstdlib>
int roll() {
    return rand() % 6 + 1;   // 多个问题：质量差、% 引入偏差、未播种或播种不当
}
```

**为什么错**

C 的 `rand()` 随机质量差、周期短;`rand() % n` 会引入**模偏差**(分布不均匀);而且它不是线程安全的、全局状态。用它做任何需要均匀/高质量随机的场景都不合适。

**正确做法**

```cpp
#include <random>
int roll() {
    static thread_local std::mt19937 gen{std::random_device{}()};  // 每线程独立、正确播种
    std::uniform_int_distribution<int> dist(1, 6);                 // 无模偏差的均匀分布
    return dist(gen);
}
```

用 `<random>`:引擎(如 `std::mt19937`)+ 分布(如 `uniform_int_distribution`),用 `std::random_device` 播种,引擎按线程持有(`thread_local`)。不要用 `rand()` 和 `% n`。

**适用标准**：`<random>` 为 C++11。

**相关准则**：无(标准库实践)

---

### #98 `std::endl` 频繁刷新

**现象 / 错误示例**

```cpp
#include <iostream>
void dump(const int* a, int n) {
    for (int i = 0; i < n; ++i)
        std::cout << a[i] << std::endl;   // 每行都强制 flush → 大量系统调用，很慢
}
```

**为什么错**

`std::endl` 不只是换行,它还**强制刷新(flush)**输出缓冲区。在循环里频繁使用会触发大量系统调用,严重拖慢 I/O 性能,而多数场景并不需要每行都刷新。

**正确做法**

```cpp
#include <iostream>
void dump(const int* a, int n) {
    for (int i = 0; i < n; ++i)
        std::cout << a[i] << '\n';        // 只换行，不刷新，让缓冲区自然工作
    std::cout << std::flush;              // 确需刷新时，末尾显式 flush 一次
}
```

用 `'\n'` 换行;仅在确实需要保证输出落地时(如交互提示、程序退出前)显式 `std::flush` 或 `std::endl`。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：Per.1(避免不必要开销)
