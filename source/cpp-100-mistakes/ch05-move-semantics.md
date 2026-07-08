# 第 5 章 移动语义与值类别

[返回目录](README.md)

移动语义(move semantics)是现代 C++ 性能的基石,但它引入了 rvalue、lvalue、转发引用、moved-from 状态等一系列微妙概念。用错不会立刻崩溃,却会带来性能倒退、逻辑错误或悬垂。

---

### #37 使用已被 move 的对象

**现象 / 错误示例**

```cpp
#include <string>
#include <utility>
void f() {
    std::string s = "hello";
    std::string t = std::move(s);   // s 的内容被「窃取」到 t
    std::cout << s.size();          // s 处于「有效但未指定」状态，值不可依赖
}
```

**为什么错**

`std::move` 只是把对象转成 rvalue,允许其资源被窃取。被移动后的对象处于**有效但未指定(valid but unspecified)**状态:它能被安全析构或重新赋值,但**读取其值是逻辑错误**(不是 UB,但结果不可依赖)。

**正确做法**

```cpp
#include <string>
#include <utility>
void f() {
    std::string s = "hello";
    std::string t = std::move(s);   // move 之后
    s = "reused";                   // 只能重新赋值或析构
    std::cout << s.size();          // 现在 s 有确定的值
}
```

move 之后,对 moved-from 对象只做「重新赋值」或「销毁」,不要读取其原值。

**适用标准**：C++11。

**相关准则**：ES.56、C.64

---

### #38 move 构造 / 赋值未标 `noexcept`

**现象 / 错误示例**

```cpp
#include <vector>
struct Widget {
    std::vector<int> data;
    Widget(Widget&& other) : data(std::move(other.data)) {}  // 没标 noexcept
};
// std::vector<Widget> 扩容时，因为移动可能抛异常，会退化为「拷贝」而非「移动」
```

**为什么错**

`std::vector` 等容器在扩容时,只有当元素的移动构造为 `noexcept` 才会用移动(否则为保证强异常安全会退化为拷贝)。漏标 `noexcept` 会让本该高效的移动**静默变成昂贵的拷贝**,且没有任何警告。

**正确做法**

```cpp
#include <vector>
struct Widget {
    std::vector<int> data;
    Widget(Widget&& other) noexcept : data(std::move(other.data)) {}
    Widget& operator=(Widget&& other) noexcept {
        data = std::move(other.data);
        return *this;
    }
};
```

移动构造和移动赋值应**始终标 `noexcept`**(它们本就不该抛异常)。参见 [#87](ch10-error-handling.md#87-从-move-操作抛异常)。

**适用标准**：C++11。

**相关准则**：C.66、E.16

---

### #39 对返回值滥用 `std::move` 抑制 NRVO

**现象 / 错误示例**

```cpp
#include <vector>
#include <utility>
std::vector<int> make() {
    std::vector<int> v(1000);
    return std::move(v);   // 画蛇添足：反而阻止了具名返回值优化(NRVO)
}
```

**为什么错**

对返回的**局部具名变量**,编译器可以做具名返回值优化(NRVO),直接在调用方的位置构造,连移动都省了。而显式 `std::move` 会把返回表达式变成 rvalue 引用,**抑制 NRVO**,退化为一次移动,反而更慢。

**正确做法**

```cpp
#include <vector>
std::vector<int> make() {
    std::vector<int> v(1000);
    return v;          // 直接返回具名变量：NRVO 生效，零拷贝零移动
}
```

返回局部变量时**直接 `return v;`**,让编译器做 (N)RVO。仅当返回类型与变量类型不同、或返回的是只能移动的形参时才需要显式 move。

**适用标准**：C++11(RVO/NRVO,C++17 起部分 RVO 强制)。

**相关准则**：F.48

---

### #40 对 `const` 对象 `std::move` 静默退化为拷贝

**现象 / 错误示例**

```cpp
#include <string>
#include <vector>
#include <utility>
void f(const std::string s) {
    std::vector<std::string> v;
    v.push_back(std::move(s));   // s 是 const，move 后仍匹配拷贝构造 → 悄悄拷贝
}
```

**为什么错**

移动需要修改源对象(窃取其资源),但 `const` 对象不可修改。对 `const` 对象 `std::move` 得到的是 `const T&&`,无法匹配移动构造(其参数是 `T&&`),于是**静默回退到拷贝构造**,且不报错。

**正确做法**

```cpp
#include <string>
#include <vector>
#include <utility>
void f(std::string s) {          // 去掉 const，或直接按值接收
    std::vector<std::string> v;
    v.push_back(std::move(s));    // 真正的移动
}
```

想要移动的对象不要声明为 `const`。若参数确实需要 const,那就接受它只能被拷贝的事实。

**适用标准**：C++11。

**相关准则**：ES.56、F.18

---

### #41 实现了移动构造却漏了移动赋值

**现象 / 错误示例**

```cpp
#include <utility>
struct Widget {
    int* p;
    Widget(Widget&& o) noexcept : p(o.p) { o.p = nullptr; }  // 只写了移动构造
    // 漏了 operator=(Widget&&)
};
void f(Widget& a, Widget&& b) {
    a = std::move(b);   // 没有移动赋值 → 若拷贝赋值也未定义/被隐式删除，行为出错
}
```

**为什么错**

移动构造与移动赋值是两个独立的特殊成员函数。只实现其一,另一个可能被隐式删除或退化,导致 `a = std::move(b)` 走了非预期路径。Rule of Five 要求一起考虑。

**正确做法**

```cpp
#include <vector>
struct Widget {
    std::vector<int> data;      // Rule of Zero：移动构造与移动赋值都自动正确生成
};
// 若必须手写，则五个特殊成员一起提供（或 = default / = delete）
```

优先 Rule of Zero;必须手写时,移动构造与移动赋值成对出现,并考虑其余特殊成员。参见 [#26](ch04-ownership.md#26-违反-rule-of-035)。

**适用标准**：C++11。

**相关准则**：C.21、C.66

---

### #42 移动后未重置源对象状态

**现象 / 错误示例**

```cpp
struct Buffer {
    char* data_;
    Buffer(Buffer&& o) noexcept : data_(o.data_) {
        // 忘记把 o.data_ 置空
    }
    ~Buffer() { delete[] data_; }
};
// 移动后源对象和目标对象持有同一指针 → 双重释放
```

**为什么错**

手写移动构造时,若只「复制」了资源句柄却没把源对象的句柄置为空/无害值,源对象析构时会再次释放同一资源,造成双重释放或 use-after-free。

**正确做法**

```cpp
#include <utility>
struct Buffer {
    char* data_ = nullptr;
    Buffer(Buffer&& o) noexcept : data_(std::exchange(o.data_, nullptr)) {}
    ~Buffer() { delete[] data_; }
};
```

窃取资源后必须把源对象置于**可安全析构**的状态;`std::exchange` 能一步完成「取值 + 置空」。当然,最好还是用 RAII 成员避免手写。

**适用标准**：`std::exchange` 为 C++14;移动语义为 C++11。

**相关准则**：C.64

---

### #43 按值传参与完美转发混淆

**现象 / 错误示例**

```cpp
#include <string>
#include <vector>
#include <utility>
class Widget {
    std::vector<std::string> names_;
public:
    void addName(const std::string& n) { names_.push_back(n); }        // 总是拷贝
    void addName(std::string&& n) { names_.push_back(std::move(n)); }  // 重复实现
};
```

**为什么错**

为了同时高效处理左值和右值而写两个重载,代码重复;而误用「万能引用/转发引用」又可能吞掉不该匹配的类型。很多人分不清「按值 + move」与「转发引用」各自的适用场景。

**正确做法**

```cpp
#include <string>
#include <vector>
#include <utility>
class Widget {
    std::vector<std::string> names_;
public:
    void addName(std::string n) {         // 按值接收：左值触发拷贝，右值触发移动
        names_.push_back(std::move(n));   // 之后统一 move 进容器
    }
};
```

对「拿来存起来」的参数,**按值接收再 `std::move`** 通常最简洁高效;只有在需要保持参数的精确类型(泛型转发)时才用转发引用 + `std::forward`。参见 [#44](ch05-move-semantics.md#44-stdmove-与-stdforward-误用)。

**适用标准**：C++11。

**相关准则**：F.15、F.18

---

### #44 `std::move` 与 `std::forward` 误用

**现象 / 错误示例**

```cpp
#include <utility>
template <typename T>
void wrapper(T&& arg) {           // T&& 是转发引用
    process(std::move(arg));      // 错误：无条件 move，会把左值也「窃取」掉
}
```

**为什么错**

在转发引用上下文中,`arg` 可能绑定到左值。用 `std::move` 会无条件把它当右值,可能意外窃取调用方仍要使用的左值。`std::forward` 才能**按原值类别**转发。反之,对确定的右值/局部值用 `forward` 也是概念混乱。

**正确做法**

```cpp
#include <utility>
template <typename T>
void wrapper(T&& arg) {
    process(std::forward<T>(arg));  // 左值转发为左值，右值转发为右值
}
```

记忆口诀:**转发引用(`T&&` 模板)用 `std::forward`;确定的右值引用/局部对象用 `std::move`。**

**适用标准**：C++11。

**相关准则**：F.19、ES.56

---

### #45 对 moved-from 状态假设过强

**现象 / 错误示例**

```cpp
#include <string>
#include <utility>
std::string take(std::string s) {
    std::string result = std::move(s);
    // 假设 s 一定变成空字符串 —— 标准不保证具体值！
    if (s.empty()) { /* 依赖这个假设写逻辑 */ }
    return result;
}
```

**为什么错**

标准只保证 moved-from 对象「有效但未指定」,**不保证具体值**(如 `std::string` 被移动后不一定是空串)。依赖某个特定的 moved-from 值来写逻辑,在不同实现/优化下会出错。

**正确做法**

```cpp
#include <string>
#include <utility>
std::string take(std::string s) {
    std::string result = std::move(s);
    // 不读取 moved-from 的 s；如需复用，先明确赋值
    s.clear();                      // 想要空串就显式清空
    return result;
}
```

不要假设 moved-from 对象的具体值;若后续要用它,先显式赋一个确定值。若你自己的类型对 moved-from 状态有约定,务必写进注释。

**适用标准**：C++11。

**相关准则**：C.64、ES.56
