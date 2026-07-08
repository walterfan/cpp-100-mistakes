# 第 1 章 代码与项目组织

[返回目录](README.md)

本章讨论在头文件、翻译单元(translation unit)、构建结构层面最常见的组织性错误。它们往往不会立刻报错,而是以「重复定义」「链接失败」「初始化顺序玄学 bug」的形式在后期爆发。

---

### #1 头文件缺少 include guard / `#pragma once`

**现象 / 错误示例**

```cpp
// widget.h —— 没有任何防重复包含机制
struct Widget {
    int id;
};

// a.h
#include "widget.h"
// b.h
#include "widget.h"

// main.cpp
#include "a.h"
#include "b.h"   // 报错：struct Widget 被重复定义
```

**为什么错**

同一个翻译单元里若两次展开了 `Widget` 的定义,就违反了单一定义规则(One Definition Rule, ODR),编译器直接报「redefinition」。头文件被间接包含多次是常态,因此每个头文件都必须自我保护。

**正确做法**

```cpp
// widget.h —— 方式一：include guard
#ifndef WIDGET_H
#define WIDGET_H
struct Widget {
    int id;
};
#endif  // WIDGET_H

// widget.h —— 方式二：pragma once（几乎所有主流编译器都支持）
#pragma once
struct Widget {
    int id;
};
```

`#pragma once` 更简洁且不会因宏名冲突而失效;include guard 更可移植。二选一,但每个头文件都必须有。

**适用标准**：C++98 遗留(所有版本)。`#pragma once` 是广泛支持的非标准扩展。

**相关准则**：SF.8

---

### #2 在头文件中定义非 inline 函数导致重复定义

**现象 / 错误示例**

```cpp
// util.h
int add(int a, int b) {   // 非 inline 的函数定义放在头文件里
    return a + b;
}

// a.cpp 与 b.cpp 都 #include "util.h"
// 链接时报错：multiple definition of `add(int, int)`
```

**为什么错**

头文件会被每个包含它的 .cpp 各自编译成一份 `add` 的定义,链接期出现多个同名外部符号,违反 ODR。注意这是**链接错误**而非编译错误,因此更隐蔽。

**正确做法**

```cpp
// 方式一：头文件里只放声明，定义放到某个 .cpp
// util.h
int add(int a, int b);       // 声明

// util.cpp
int add(int a, int b) { return a + b; }

// 方式二：若确实想放头文件，标为 inline（C++17 起变量也可 inline）
// util.h
inline int add(int a, int b) { return a + b; }
```

`inline` 允许同一函数在多个翻译单元出现相同定义。模板、`constexpr` 函数天然具有 inline 语义。

**适用标准**：C++98 遗留;`inline` 变量为 C++17。

**相关准则**：SF.2

---

### #3 在头文件中使用 `using namespace std;`

**现象 / 错误示例**

```cpp
// mylib.h
#include <string>
using namespace std;   // 把整个 std 注入到每个包含者的全局命名空间

// user.cpp
#include "mylib.h"
int count = 0;         // 可能与 std::count 算法产生歧义/意外
```

**为什么错**

头文件里的 `using namespace std;` 会「污染」所有包含它的翻译单元,使调用方在毫不知情的情况下引入大量名字,可能造成命名冲突或悄悄改变重载解析结果。这类 bug 极难定位。

**正确做法**

```cpp
// 头文件中始终写全限定名
// mylib.h
#include <string>
std::string greet(const std::string& name);

// using namespace 只允许出现在 .cpp 的函数作用域内，且尽量缩小范围
// user.cpp
void f() {
    using std::string;   // 只引入需要的名字
    string s = "hi";
}
```

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：SF.7

---

### #4 模板定义放在 .cpp 中导致链接错误

**现象 / 错误示例**

```cpp
// stack.h
template <typename T>
class Stack {
public:
    void push(const T& v);   // 只声明
};

// stack.cpp
template <typename T>
void Stack<T>::push(const T& v) { /* ... */ }   // 定义放在 .cpp

// main.cpp
#include "stack.h"
Stack<int> s;
s.push(1);   // 链接错误：undefined reference to Stack<int>::push
```

**为什么错**

模板不是代码,而是「生成代码的配方」。编译 `main.cpp` 时编译器需要看到 `push` 的**完整定义**才能为 `Stack<int>` 实例化;但定义在 `stack.cpp` 里,`main.cpp` 看不到,于是符号缺失。

**正确做法**

```cpp
// 方式一（最常用）：把模板定义直接写在头文件中
// stack.h
template <typename T>
class Stack {
public:
    void push(const T& v) { /* ... */ }   // 定义就在头文件
};

// 方式二：若坚持分离，在 .cpp 末尾做显式实例化（仅适合已知类型集合）
// stack.cpp
template void Stack<int>::push(const int&);
```

**适用标准**：C++98 遗留(所有版本)。参见 [#61](ch07-templates.md#61-显式实例化缺失导致链接错误)。

**相关准则**：无(属编译模型约束)

---

### #5 跨翻译单元的全局对象初始化顺序问题

**现象 / 错误示例**

```cpp
// a.cpp
#include "logger.h"
Logger g_logger;            // 全局对象 A

// b.cpp
extern Logger g_logger;
struct Registrar {
    Registrar() { g_logger.log("init"); }  // 依赖 g_logger 已构造
};
Registrar g_reg;            // 全局对象 B —— 可能先于 g_logger 构造
```

**为什么错**

不同翻译单元中的具有静态存储期的全局对象,其构造顺序是**未指定的**(static initialization order fiasco)。若 `g_reg` 先于 `g_logger` 构造,就会使用一个尚未初始化的对象,行为未定义。

**正确做法**

```cpp
// 用「首次使用时构造」的局部静态对象（Meyers Singleton）
// logger.h
inline Logger& logger() {
    static Logger instance;   // 首次调用时才构造，线程安全（C++11 起）
    return instance;
}

// b.cpp
struct Registrar {
    Registrar() { logger().log("init"); }
};
```

函数内的局部 `static` 对象在**首次执行到该声明时**才初始化,从根本上消除了跨 TU 的顺序依赖;C++11 起该初始化还是线程安全的。

**适用标准**：C++11(局部静态初始化的线程安全保证)。

**相关准则**：I.22

---

### #6 声明变量却被解析为函数（most vexing parse）

**现象 / 错误示例**

```cpp
#include <string>

struct Timer {
    Timer() {}
};

void f() {
    Timer t();   // 你以为定义了对象 t，实际声明了一个「返回 Timer 的无参函数 t」
    // t 根本不是对象，后续对 t 的成员访问都编译失败
}
```

**为什么错**

C++ 的解析规则规定:凡是**能被解析为函数声明**的语句,就优先解析为函数声明(most vexing parse)。`Timer t();` 与「函数声明」在语法上无法区分,于是被当成函数原型,而非默认构造一个对象。

**正确做法**

```cpp
void f() {
    Timer t;          // 正确：默认构造对象（无括号）
    Timer t2{};       // C++11 起：花括号初始化，绝不会被误解析为函数
    auto t3 = Timer(); // 也可行
}
```

优先使用花括号初始化 `{}`,它是消除 most vexing parse 的通用手段。

**适用标准**：花括号初始化为 C++11;问题本身是 C++98 遗留。

**相关准则**：ES.23
