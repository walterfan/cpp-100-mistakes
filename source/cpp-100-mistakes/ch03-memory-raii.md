# 第 3 章 内存管理与 RAII

[返回目录](README.md)

C++ 把内存控制权完全交给开发者,强大但危险。本章的错误直接对应线上最难查的一类缺陷:泄漏、崩溃、内存损坏。核心解药只有一个词——RAII(Resource Acquisition Is Initialization,资源获取即初始化)。本章讲「裸内存」层面的问题,所有权与智能指针的选择见 [第 4 章](ch04-ownership.md)。

---

### #16 `new` 后忘记 `delete` 造成泄漏

**现象 / 错误示例**

```cpp
void f() {
    int* p = new int(42);
    // ... 使用 p ...
    // 忘记 delete p; —— 内存泄漏
}
```

**为什么错**

`new` 分配的堆内存必须显式 `delete`,否则这块内存永远无法归还。长期运行的服务里,泄漏会累积直至耗尽内存而崩溃。手动配对 `new/delete` 极易在早退、异常等路径上漏掉。

**正确做法**

```cpp
#include <memory>
void f() {
    auto p = std::make_unique<int>(42);   // 离开作用域自动释放
    // ... 使用 *p ...
}                                          // 无需手动 delete
```

用 `std::unique_ptr`/`std::make_unique` 让释放随作用域自动发生。应用代码里几乎不该再出现裸 `new`。

**适用标准**：`unique_ptr` 为 C++11;`make_unique` 为 C++14。

**相关准则**：R.11、C.149

---

### #17 `new[]` 用 `delete` 释放是未定义行为

**现象 / 错误示例**

```cpp
void f() {
    int* arr = new int[10];
    delete arr;         // 未定义行为(UB)：new[] 必须配 delete[]
}
```

**为什么错**

`new[]` 与 `new`、`delete[]` 与 `delete` 是两套配对机制。用 `delete` 释放数组(或反之)是**未定义行为(UB)**,可能只释放首元素、破坏堆结构或崩溃。

**正确做法**

```cpp
#include <vector>
#include <memory>
void f() {
    std::vector<int> arr(10);              // 首选：容器管理动态数组
    auto p = std::make_unique<int[]>(10);  // 需要裸数组语义时用数组版 unique_ptr
}
```

优先用 `std::vector`;确需动态数组用 `std::unique_ptr<T[]>`。基本不要手写 `new[]`/`delete[]`。

**适用标准**：`unique_ptr<T[]>` 为 C++11;`make_unique<T[]>` 为 C++14。

**相关准则**：R.13、ES.65

---

### #18 重复 `delete` 造成双重释放

**现象 / 错误示例**

```cpp
void f() {
    int* p = new int(1);
    delete p;
    delete p;   // 双重释放(double free)，未定义行为，常导致堆损坏/崩溃
}
```

**为什么错**

对同一块已释放的内存再次 `delete` 是**未定义行为(UB)**,破坏堆管理结构,是可被利用的安全漏洞来源。常发生在多处持有同一裸指针、所有权不清时。

**正确做法**

```cpp
#include <memory>
void f() {
    auto p = std::make_unique<int>(1);   // 独占所有权，释放责任唯一且自动
}                                         // 只会释放一次
```

用智能指针明确唯一所有权,从根源杜绝多次释放。参见 [#25](ch03-memory-raii.md#25-delete-后不置空指针)。

**适用标准**：C++11/14。

**相关准则**：R.11

---

### #19 悬垂指针 use-after-free

**现象 / 错误示例**

```cpp
#include <vector>
int* g_ptr = nullptr;
void f() {
    std::vector<int> v{1, 2, 3};
    g_ptr = &v[0];         // 指向 v 的内部存储
}                          // v 析构，g_ptr 悬垂
void use() {
    *g_ptr = 5;            // use-after-free，未定义行为
}
```

**为什么错**

对象释放后,指向它的指针成为**悬垂指针(dangling pointer)**,再访问即 use-after-free,是**未定义行为(UB)**,也是最常见的安全漏洞类别之一。

**正确做法**

```cpp
#include <vector>
// 让指针的生命周期不超过被指对象；需要跨作用域持有时，改为持有所有权
struct Holder {
    std::vector<int> data;         // 持有对象本身，而非它的地址
};
```

不要保存比被指对象活得更久的裸指针/引用;需要延长生命周期时,持有对象(或用 `shared_ptr` 共享所有权),而不是持有地址。参见 [#81](ch09-concurrency.md#81-线程按引用捕获局部变量导致悬垂)、[#94](ch11-standard-library.md#94-string_view--span-悬垂)。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：ES.65、Lifetime 规则

---

### #20 使用未初始化的指针

**现象 / 错误示例**

```cpp
void f() {
    int* p;          // 未初始化，值不确定（野指针）
    if (some_cond()) p = new int(1);
    *p = 5;          // 若 some_cond() 为假，p 是垃圾值，解引用是 UB
    delete p;
}
```

**为什么错**

未初始化的局部指针含有不确定值,解引用是**未定义行为(UB)**。同理未初始化的普通变量读取也是 UB。

**正确做法**

```cpp
#include <memory>
void f() {
    std::unique_ptr<int> p;          // 默认构造为空，状态确定
    if (some_cond()) p = std::make_unique<int>(1);
    if (p) *p = 5;                   // 使用前判空
}
```

声明即初始化(至少置 `nullptr`);优先用默认构造为空的智能指针,使用前判空。

**适用标准**：C++11/14。

**相关准则**：ES.20、ES.21

---

### #21 返回栈上对象的地址或引用

**现象 / 错误示例**

```cpp
const int& f() {
    int local = 42;
    return local;      // 返回局部变量引用；函数返回后 local 销毁
}                      // 调用者拿到悬垂引用，读取是 UB

const char* name() {
    char buf[] = "hello";
    return buf;        // 同理，返回栈数组指针
}
```

**为什么错**

局部对象在函数返回时销毁,返回其地址/引用会得到**悬垂引用/指针**,访问是**未定义行为(UB)**。编译器通常会警告(`-Wreturn-local-addr`),但不总是。

**正确做法**

```cpp
#include <string>
std::string name() {
    return "hello";    // 按值返回；移动/NRVO 保证高效
}

int f() {
    int local = 42;
    return local;      // 按值返回基本类型，安全
}
```

按值返回(依赖移动语义与返回值优化,几乎无额外成本);需要长期存在的对象由调用方持有所有权。

**适用标准**：C++98 遗留(移动语义为 C++11)。

**相关准则**：F.43

---

### #22 异常路径下手动 `delete` 泄漏

**现象 / 错误示例**

```cpp
void process() {
    int* p = new int[100];
    do_work(p);        // 若 do_work 抛异常，下面的 delete[] 被跳过 —— 泄漏
    delete[] p;
}
```

**为什么错**

手动 `new`/`delete` 之间若发生异常(或提前 `return`),释放语句被跳过,造成泄漏。异常安全下,手写清理几乎不可能覆盖所有退出路径。

**正确做法**

```cpp
#include <vector>
#include <memory>
void process() {
    std::vector<int> buf(100);        // 异常时析构自动释放
    do_work(buf.data());
    // 或 auto p = std::make_unique<int[]>(100);
}
```

用 RAII 对象(容器/智能指针)持有资源,任何退出路径(包括异常)都会触发析构清理。参见 [第 10 章](ch10-error-handling.md)异常安全。

**适用标准**：C++11/14。

**相关准则**：E.6、R.1

---

### #23 用裸 `new/delete` 而非 RAII

**现象 / 错误示例**

```cpp
class Connection {
    Socket* sock_;
public:
    Connection() { sock_ = new Socket(); }
    ~Connection() { delete sock_; }        // 需手动管理，且要自己处理拷贝语义
    // 忘了禁用/正确实现拷贝 → 双重释放（见 #26）
};
```

**为什么错**

裸指针成员迫使你手写析构、拷贝、移动,任何一处遗漏都会泄漏或双重释放。这是「Rule of 3/5」问题的根源(见 [#26](ch04-ownership.md#26-违反-rule-of-035))。

**正确做法**

```cpp
#include <memory>
class Connection {
    std::unique_ptr<Socket> sock_ = std::make_unique<Socket>();
public:
    // 无需写析构；拷贝被自动禁用、移动自动生成（Rule of Zero）
};
```

用智能指针/容器作为成员,遵循「Rule of Zero」:不写任何特殊成员函数,让编译器与 RAII 类型代劳。

**适用标准**：C++11/14。

**相关准则**：C.20(Rule of Zero)、R.1

---

### #24 过度堆分配与内存碎片

**现象 / 错误示例**

```cpp
#include <memory>
#include <vector>
void hot_loop() {
    std::vector<std::unique_ptr<int>> v;
    for (int i = 0; i < 1'000'000; ++i)
        v.push_back(std::make_unique<int>(i));  // 每个 int 单独堆分配，缓存不友好
}
```

**为什么错**

对大量小对象各自堆分配,既有分配器开销,又造成内存碎片、破坏缓存局部性,性能远差于连续存储。堆分配不是「免费」的。

**正确做法**

```cpp
#include <vector>
void hot_loop() {
    std::vector<int> v;
    v.reserve(1'000'000);          // 一次分配连续内存
    for (int i = 0; i < 1'000'000; ++i)
        v.push_back(i);            // 值内联存储，缓存友好
}
```

优先值语义与连续容器;能栈分配就别堆分配。参见 [#101](ch12-performance.md#101-忽视缓存局部性与数据布局)。

**适用标准**：C++11(`vector::reserve` 为 C++98,数字分隔符字面量为 C++14)。

**相关准则**：Per.11、R.5

---

### #25 `delete` 后不置空指针

**现象 / 错误示例**

```cpp
void f(bool again) {
    int* p = new int(1);
    delete p;              // p 现在悬垂，但值仍指向原地址
    if (again) {
        delete p;          // 双重释放（若被再次触达）
    }
    // 或后续误 *p —— use-after-free
}
```

**为什么错**

`delete` 只释放内存,不改变指针值。悬垂的裸指针若被再次 `delete` 或解引用,都是**未定义行为(UB)**。「`delete` 后置 `nullptr`」是缓解手段(对 `nullptr` 再 `delete` 是安全的空操作),但治标不治本。

**正确做法**

```cpp
#include <memory>
void f() {
    auto p = std::make_unique<int>(1);
    p.reset();             // 释放并把内部指针置空，再用即为空
    if (p) { /* 不会进入 */ }
}
// 若不得不用裸指针：delete p; p = nullptr;
```

根治办法是用智能指针(`reset()` 释放后自动置空);万不得已用裸指针时,`delete` 后立即 `= nullptr`。

**适用标准**：C++11/14。

**相关准则**：ES.65、R.11
