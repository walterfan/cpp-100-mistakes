# 第 7 章 模板与泛型

[返回目录](README.md)

模板是 C++ 最强大也最容易「劝退」的特性。它的两阶段名字查找、依赖名、ADL、实例化模型都与直觉不同,错误信息更是出了名的难读。本章挑选最常见的模板陷阱。

---

### #56 忘记 `typename` / `template` 消歧

**现象 / 错误示例**

```cpp
template <typename T>
void f() {
    T::value_type x;          // 编译器不知道 T::value_type 是类型还是静态成员
    // 报错：need 'typename' before 'T::value_type'
}
```

**为什么错**

对**依赖名**(依赖模板参数的名字),编译器默认假设它是**值**而非类型。若它其实是嵌套类型,必须用 `typename` 显式告知;嵌套模板则需要 `template` 关键字消歧。

**正确做法**

```cpp
template <typename T>
void f() {
    typename T::value_type x;         // 明确 value_type 是类型
    (void)x;
}

template <typename T>
void g(T t) {
    t.template get<int>();            // 依赖的成员模板要加 template 消歧
}
```

依赖类型名前加 `typename`,依赖成员模板前加 `template`。(C++20 在部分上下文放宽了 `typename` 的要求。)

**适用标准**：C++98 遗留(C++20 放宽部分场景)。

**相关准则**：无(语言规则)

---

### #57 ADL 引入意外重载

**现象 / 错误示例**

```cpp
#include <utility>
namespace lib {
    struct Widget {};
    void swap(Widget&, Widget&);      // lib 命名空间里也有 swap
}
template <typename T>
void f(T& a, T& b) {
    std::swap(a, b);                  // 强制用 std::swap，绕过了 lib::swap 的定制
}
```

**为什么错**

参数依赖查找(Argument-Dependent Lookup, ADL)会把实参所在命名空间的函数纳入候选。全限定 `std::swap` 会**屏蔽**用户为其类型定制的 `swap`,失去优化;反之,不加限定又可能因 ADL 引入意料之外的重载。

**正确做法**

```cpp
#include <utility>
template <typename T>
void f(T& a, T& b) {
    using std::swap;      // 引入 std::swap 作为回退
    swap(a, b);           // 非限定调用：优先 ADL 找到用户定制的 swap，否则用 std::swap
}
```

对 `swap`、`begin`、`end` 等定制点,使用「`using std::swap;` + 非限定调用」的惯用法,兼顾定制与回退。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：C.83、C.165

---

### #58 该用 concepts 却硬写 `enable_if`

**现象 / 错误示例**

```cpp
#include <type_traits>
// C++20 之前的写法：晦涩、错误信息糟糕
template <typename T,
          typename = std::enable_if_t<std::is_integral<T>::value>>
void process(T v) { /* ... */ }
```

**为什么错**

`std::enable_if` 依赖 SFINAE,语法晦涩、意图不清、编译错误信息冗长难懂。在支持 C++20 的项目里仍然堆砌 `enable_if` 是一种「时代错位」。

**正确做法**

```cpp
#include <concepts>
// C++20：concepts 直接、可读、错误信息清晰
template <std::integral T>
void process(T v) { /* ... */ }

// 或用 requires 子句
template <typename T>
requires std::integral<T>
void process2(T v) { /* ... */ }
```

在 C++20 及以上,用 concepts / `requires` 表达约束;仅在必须兼容旧标准时才退回 `enable_if`。

**适用标准**：concepts 为 C++20;`enable_if` 为 C++11/14。

**相关准则**：T.10、T.20

---

### #59 转发引用与 `const&` 重载歧义

**现象 / 错误示例**

```cpp
#include <string>
void log(const std::string& s);          // 重载 1
template <typename T> void log(T&& s);   // 重载 2：转发引用，几乎匹配一切

void f() {
    std::string s = "x";
    log(s);          // 转发引用重载 2 是更精确匹配（T=std::string&），意外胜出
}
```

**为什么错**

转发引用 `T&&` 会贪婪地匹配几乎所有实参,常常比精心设计的 `const&` 重载更「精确」,从而意外胜出,劫持本应走另一重载的调用。它还会吞掉派生类到基类的转换等场景。

**正确做法**

```cpp
#include <string>
#include <type_traits>
#include <concepts>

void log(const std::string& s);

// 用约束限制转发引用重载的适用范围
template <typename T>
requires (!std::same_as<std::remove_cvref_t<T>, std::string>)
void log(T&& s);
```

给转发引用重载加约束(concepts / `enable_if`),把它限制在真正想处理的类型上;或干脆避免让转发引用与普通重载共存。

**适用标准**：转发引用为 C++11;`remove_cvref_t`、`same_as` 为 C++20。

**相关准则**：F.19、T.24

---

### #60 模板约束缺失导致错误信息难读

**现象 / 错误示例**

```cpp
template <typename It>
auto sum(It first, It last) {
    typename It::value_type total{};   // 若传入裸指针，It::value_type 不存在
    for (; first != last; ++first) total += *first;
    return total;
}
// 传裸指针时，报错发生在模板「深处」，几十行天书般的错误
```

**为什么错**

无约束的模板在传入不满足隐含要求的类型时,错误发生在实例化的深层,信息冗长、指向模糊,极难定位真正的问题(是调用方传错了类型)。

**正确做法**

```cpp
#include <iterator>
#include <concepts>

template <std::input_iterator It>
auto sum(It first, It last) {
    std::iter_value_t<It> total{};     // 用标准 traits 而非假设 It::value_type
    for (; first != last; ++first) total += *first;
    return total;
}
// 传入不满足 input_iterator 的类型时，错误信息直接指出「不满足约束」
```

用 concepts 在**接口处**表达要求,让不满足约束的调用在调用点就清晰报错;并用标准 traits(如 `iter_value_t`)代替对成员的硬假设。

**适用标准**：concepts / `iter_value_t` 为 C++20。

**相关准则**：T.10、T.48

---

### #61 显式实例化缺失导致链接错误

**现象 / 错误示例**

```cpp
// matrix.h
template <typename T> class Matrix { public: void invert(); };
// matrix.cpp
template <typename T> void Matrix<T>::invert() { /* 复杂实现 */ }
// 没有任何显式实例化
// user.cpp: Matrix<double> m; m.invert(); → 链接错误 undefined reference
```

**为什么错**

若把模板定义放在 .cpp(为了隐藏实现或加速编译),而使用处所在的 TU 看不到该定义,编译器无法实例化,链接期符号缺失。参见 [#4](ch01-organization.md#4-模板定义放在-cpp-中导致链接错误)。

**正确做法**

```cpp
// 方式一（首选）：模板定义放头文件，任何 TU 都能实例化
// 方式二：在 matrix.cpp 末尾显式实例化已知类型
template class Matrix<double>;
template class Matrix<float>;
// 只有这几种类型可用，但编译更快、实现可隐藏
```

一般把模板定义放头文件;若确需分离编译,在定义所在的 .cpp 里对**确定的类型集合**做显式实例化。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：无(编译模型)

---

### #62 误解依赖名的查找规则

**现象 / 错误示例**

```cpp
template <typename T>
struct Derived : T {
    void f() {
        helper();          // 想调用基类 T 的 helper()，但编译器找不到
        // 报错：'helper' was not declared in this scope
    }
};
```

**为什么错**

在模板中,**非依赖名**在模板定义时查找,此时基类 `T` 未知,故基类成员 `helper` 不在查找范围内(两阶段名字查找)。编译器不会自动去依赖基类里找非限定名。

**正确做法**

```cpp
template <typename T>
struct Derived : T {
    void f() {
        this->helper();        // 用 this-> 使其成为依赖名，延迟到实例化时查找
        // 或 T::helper();
    }
};
```

访问依赖基类的成员时,用 `this->` 或 `T::` 限定,把名字变成依赖名,在实例化阶段才查找。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：无(语言规则)

---

### #63 可变参数模板递归展开写错

**现象 / 错误示例**

```cpp
#include <iostream>
// 缺少递归终止的基例，或基例签名不匹配 → 无限递归/编译错误
template <typename T, typename... Rest>
void print(T first, Rest... rest) {
    std::cout << first << ' ';
    print(rest...);            // 当 rest 为空时，没有匹配的 print() 重载
}
```

**为什么错**

参数包(parameter pack)递归展开必须有**终止基例**,且基例签名要能匹配「包为空」的情况。漏写或写错基例会导致编译错误或无意义的实例化。

**正确做法**

```cpp
#include <iostream>
// 方式一：提供基例
void print() { std::cout << '\n'; }
template <typename T, typename... Rest>
void print(T first, Rest... rest) {
    std::cout << first << ' ';
    print(rest...);
}

// 方式二（C++17）：折叠表达式，无需递归和基例
template <typename... Args>
void print2(const Args&... args) {
    ((std::cout << args << ' '), ...);   // 折叠表达式
    std::cout << '\n';
}
```

递归展开务必配好终止基例;C++17 起优先用**折叠表达式(fold expression)**,更简洁且无需基例。

**适用标准**：可变参数模板为 C++11;折叠表达式为 C++17。

**相关准则**：T.100

---

### #64 模板代码膨胀

**现象 / 错误示例**

```cpp
template <typename T, int N>
class Array {
    T data_[N];
    void heavyLogic() { /* 大量与 N 无关的代码 */ }  // 每个 <T,N> 组合都复制一份
};
// Array<int,10>、Array<int,20>、Array<int,30>... 各生成一份 heavyLogic → 二进制膨胀
```

**为什么错**

每个不同的模板实参组合都会实例化出一份独立代码。若把与模板参数**无关**的逻辑也放进模板,会为每个实例复制一份,导致二进制体积膨胀、指令缓存压力增大。

**正确做法**

```cpp
namespace detail {
    void heavyLogicImpl(void* data, int n);   // 与类型无关的实现，只编译一次
}
template <typename T, int N>
class Array {
    T data_[N];
    void heavyLogic() { detail::heavyLogicImpl(data_, N); }  // 薄封装转发
};
```

把与模板参数无关的公共逻辑抽到**非模板**的实现函数中,模板只保留薄薄的类型相关封装,减少重复实例化。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：T.62、T.61
