# 第 6 章 类、对象与继承

[返回目录](README.md)

类的设计涉及构造、析构、拷贝、多态等一系列规则,任何一处误解都可能导致资源泄漏、切片、UB 或意外的隐式转换。本章聚焦面向对象层面的经典陷阱。

---

### #46 基类缺少虚析构函数

**现象 / 错误示例**

```cpp
struct Base {
    ~Base() {}                       // 非虚析构
};
struct Derived : Base {
    int* p = new int[100];
    ~Derived() { delete[] p; }
};
void f() {
    Base* b = new Derived();
    delete b;                        // 只调用 ~Base()，~Derived() 不执行 → 泄漏/UB
}
```

**为什么错**

通过基类指针 `delete` 派生对象时,若基类析构函数**非虚**,只会调用基类析构,派生类的析构被跳过——这是**未定义行为(UB)**,并导致派生类资源泄漏。

**正确做法**

```cpp
struct Base {
    virtual ~Base() = default;       // 多态基类必须有虚析构
};
struct Derived : Base {
    // ...
    ~Derived() override = default;
};
```

**打算通过基类指针多态删除的基类,析构函数必须为 `virtual`。** 若不打算多态删除,则考虑用 `protected` 非虚析构禁止之。

**适用标准**：C++98 遗留(`= default` 为 C++11)。

**相关准则**：C.35、C.127

---

### #47 在构造 / 析构中调用虚函数

**现象 / 错误示例**

```cpp
#include <iostream>
struct Base {
    Base() { init(); }               // 构造期调用虚函数
    virtual void init() { std::cout << "Base::init\n"; }
};
struct Derived : Base {
    void init() override { std::cout << "Derived::init\n"; }
};
// Derived d; 输出的是 "Base::init"，而非期望的 "Derived::init"
```

**为什么错**

在基类构造/析构期间,对象的**动态类型还是基类**(派生部分尚未构造/已析构)。此时调用虚函数**只会解析到当前类的版本**,不会分派到派生类,常与直觉相悖。

**正确做法**

```cpp
#include <iostream>
struct Base {
    Base() = default;
    void start() { init(); }         // 构造完成后，由外部显式调用
    virtual void init() { std::cout << "Base::init\n"; }
};
struct Derived : Base {
    void init() override { std::cout << "Derived::init\n"; }
};
// Derived d; d.start();  → "Derived::init"
```

不要在构造/析构里依赖虚分派;把这类初始化挪到构造完成后的独立函数中调用(两阶段初始化)。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：C.82

---

### #48 对象切片（object slicing）

**现象 / 错误示例**

```cpp
struct Shape { virtual double area() const { return 0; } };
struct Circle : Shape {
    double r;
    double area() const override { return 3.14159 * r * r; }
};
void f() {
    Circle c{ {}, 2.0 };
    Shape s = c;            // 切片：只拷贝 Shape 部分，Circle 的 r 与虚表信息丢失
    s.area();               // 调用 Shape::area()，返回 0，而非圆面积
}
```

**为什么错**

把派生对象**按值**赋给基类对象,只会拷贝基类子对象部分,派生部分被「切掉」(**object slicing**),多态行为也随之丢失。

**正确做法**

```cpp
#include <memory>
void byRef(const Shape& s) { s.area(); }      // 按引用/指针保留多态

void f() {
    Circle c{ {}, 2.0 };
    byRef(c);                                  // 正确多态
    std::unique_ptr<Shape> p = std::make_unique<Circle>();  // 或用指针容器
}
```

多态对象一律通过**引用或指针**(含智能指针)传递和存储,绝不按值。

**适用标准**：C++98 遗留(智能指针为 C++11)。

**相关准则**：C.145、ES.63

---

### #49 在构造 / 析构中调用纯虚函数是 UB

**现象 / 错误示例**

```cpp
struct Base {
    Base() { compute(); }            // 构造期调用纯虚函数 → 未定义行为
    virtual void compute() = 0;      // 纯虚
};
```

**为什么错**

在构造/析构期间,虚分派只会解析到当前(基)类的版本;而纯虚函数在基类中**没有实现**,此时调用它是**未定义行为(UB)**,通常表现为运行时崩溃(pure virtual method called)。

**正确做法**

```cpp
struct Base {
    Base() = default;                // 构造函数不调用纯虚
    void run() { compute(); }        // 构造完成后再调用
    virtual void compute() = 0;
    virtual ~Base() = default;
};
```

绝不在构造/析构中调用纯虚函数;把依赖派生实现的逻辑放到对象完全构造后。参见 [#47](ch06-classes-inheritance.md#47-在构造--析构中调用虚函数)。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：C.82

---

### #50 隐藏而非重写（缺 `override`）

**现象 / 错误示例**

```cpp
struct Base {
    virtual void draw(int layer) const {}
};
struct Derived : Base {
    void draw(int layer) {}          // 漏了 const：这是「隐藏」不是「重写」
};
// 通过 Base& 调用 draw 时，走的是 Base::draw，而非期望的 Derived::draw
```

**为什么错**

派生类函数若签名与基类虚函数**不完全一致**(const 限定、参数类型等),不会构成重写(override),而是**隐藏(hiding)**了基类函数或另立新函数。没有 `override` 关键字时编译器不会报错,多态失效。

**正确做法**

```cpp
struct Base {
    virtual void draw(int layer) const {}
};
struct Derived : Base {
    void draw(int layer) const override {}  // override 让签名不匹配时编译报错
};
```

所有意图重写的函数都加 `override`;编译器会在签名不匹配时报错,把隐蔽的运行期 bug 变成编译错误。

**适用标准**：`override` 为 C++11。

**相关准则**：C.128

---

### #51 拷贝构造中的浅拷贝

**现象 / 错误示例**

```cpp
struct Buffer {
    char* data_;
    std::size_t n_;
    Buffer(std::size_t n) : data_(new char[n]), n_(n) {}
    ~Buffer() { delete[] data_; }
    // 使用默认拷贝构造 → 浅拷贝：两个对象共享同一 data_
};
void f() {
    Buffer a(10);
    Buffer b = a;    // b.data_ == a.data_ → 析构时双重释放
}
```

**为什么错**

管理裸资源的类若使用默认(浅)拷贝,多个对象会共享同一资源指针,析构时各释放一次,造成双重释放。这是 Rule of Three 的经典触发场景。

**正确做法**

```cpp
#include <vector>
struct Buffer {
    std::vector<char> data_;         // Rule of Zero：vector 自带正确的深拷贝
    explicit Buffer(std::size_t n) : data_(n) {}
};
// 若必须手写：实现深拷贝的拷贝构造与拷贝赋值（并考虑移动）
```

优先用能正确深拷贝的 RAII 成员(Rule of Zero);必须手写时实现深拷贝并配齐 Rule of Three/Five。参见 [#26](ch04-ownership.md#26-违反-rule-of-035)。

**适用标准**：C++98 遗留(`vector` 所有版本)。

**相关准则**：C.20、C.60

---

### #52 成员初始化顺序与声明顺序不一致

**现象 / 错误示例**

```cpp
struct Widget {
    int b_;
    int a_;
    Widget(int x) : a_(x), b_(a_ + 1) {}  // 初始化列表写的顺序是 a_、b_
    // 但成员按「声明顺序」初始化：先 b_（此时 a_ 尚未初始化！）再 a_
    // b_ 被一个未初始化的 a_ 计算，结果是垃圾值
};
```

**为什么错**

成员的初始化顺序**由声明顺序决定**,而非初始化列表中书写的顺序。若初始化列表顺序与声明顺序不一致且存在依赖,就会用到尚未初始化的成员。

**正确做法**

```cpp
struct Widget {
    int a_;
    int b_;
    Widget(int x) : a_(x), b_(a_ + 1) {}  // 声明顺序 a_、b_，与依赖一致，正确
};
```

让**初始化列表的顺序与成员声明顺序一致**;开启 `-Wreorder` 让编译器提醒。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：C.47

---

### #53 未处理自赋值

**现象 / 错误示例**

```cpp
struct Buffer {
    char* data_;
    std::size_t n_;
    Buffer& operator=(const Buffer& o) {
        delete[] data_;                    // 若 &o == this，这里已把自己的数据删了
        data_ = new char[o.n_];
        std::copy(o.data_, o.data_ + o.n_, data_);  // 读的是已释放的内存 → UB
        n_ = o.n_;
        return *this;
    }
};
```

**为什么错**

手写拷贝赋值若不处理 `a = a` 这种自赋值,可能先释放自身资源,再从(其实是同一块)已释放的资源里拷贝,导致 use-after-free。

**正确做法**

```cpp
#include <algorithm>
struct Buffer {
    char* data_;
    std::size_t n_;
    // copy-and-swap：天然自赋值安全且异常安全
    Buffer& operator=(Buffer o) {          // 按值接收（拷贝或移动）
        std::swap(data_, o.data_);
        std::swap(n_, o.n_);
        return *this;
    }
};
```

优先用 **copy-and-swap** 惯用法(天然自赋值安全、异常安全);或最好用 Rule of Zero 让编译器生成正确的赋值。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：C.62、C.65

---

### #54 单参数构造函数未加 `explicit`

**现象 / 错误示例**

```cpp
struct Meters {
    double v;
    Meters(double x) : v(x) {}       // 非 explicit → 允许隐式转换
};
void travel(Meters m);
void f() {
    travel(3.0);                     // double 被隐式转成 Meters，可能并非本意
}
```

**为什么错**

单参数(或可用单参数调用)的构造函数会成为**隐式转换**通道,让类型安全形同虚设,产生意料之外的转换和重载解析。

**正确做法**

```cpp
struct Meters {
    double v;
    explicit Meters(double x) : v(x) {}  // 禁止隐式转换
};
void travel(Meters m);
void f() {
    // travel(3.0);          // 现在编译错误，暴露了本意不清的调用
    travel(Meters{3.0});     // 必须显式构造
}
```

给单参数构造函数(以及可能歧义的转换运算符)加 `explicit`,除非你确实想要隐式转换。

**适用标准**：C++98 遗留(`explicit` 对转换运算符为 C++11)。

**相关准则**：C.46

---

### #55 以值方式按基类传递派生对象

**现象 / 错误示例**

```cpp
struct Animal { virtual const char* sound() const { return "?"; } };
struct Dog : Animal { const char* sound() const override { return "woof"; } };

void describe(Animal a) {            // 按值接收基类 → 切片
    a.sound();                       // 永远是 Animal::sound()
}
void f() {
    Dog d;
    describe(d);                     // d 被切片成 Animal
}
```

**为什么错**

按值传基类参数会触发对象切片(见 [#48](ch06-classes-inheritance.md#48-对象切片object-slicing)),丢失派生部分与多态。这是切片最常见的诱因——函数签名写错了。

**正确做法**

```cpp
struct Animal { virtual const char* sound() const { return "?"; } };
struct Dog : Animal { const char* sound() const override { return "woof"; } };

void describe(const Animal& a) {     // 按 const 引用接收，保留多态
    a.sound();                       // 正确分派到 Dog::sound()
}
```

多态类型的函数参数一律用 `const T&` 或指针,绝不按值。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：C.145、F.16

