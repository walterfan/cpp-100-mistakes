# 第 4 章 资源与所有权

[返回目录](README.md)

内存管理的本质是**所有权(ownership)**问题:谁负责释放、何时释放、能否共享。裸指针本身不区分「拥有」还是「借用」,一切混乱由此而来。本章讲如何用智能指针和值语义把所有权表达清楚。

---

### #26 违反 Rule of 0/3/5

**现象 / 错误示例**

```cpp
class Buffer {
    char* data_;
    std::size_t size_;
public:
    Buffer(std::size_t n) : data_(new char[n]), size_(n) {}
    ~Buffer() { delete[] data_; }
    // 定义了析构却没定义拷贝构造/赋值：
    // 默认拷贝是浅拷贝 → 两个对象持有同一指针 → 双重释放
};
```

**为什么错**

若一个类自定义了析构、拷贝或移动中的任意一个,通常意味着它管理资源,那么其余几个也需要正确处理(**Rule of Three/Five**)。只写析构却依赖默认拷贝,会得到浅拷贝 + 双重释放。

**正确做法**

```cpp
#include <vector>
class Buffer {
    std::vector<char> data_;        // 让成员自己管理资源
public:
    explicit Buffer(std::size_t n) : data_(n) {}
    // 不写析构/拷贝/移动：Rule of Zero，全部由 vector 正确提供
};
```

首选 **Rule of Zero**:用 RAII 成员,不写任何特殊函数。若必须管理原始资源,则完整实现五个特殊成员(或显式 `= default`/`= delete`)。

**适用标准**：C++11(移动语义引入 Rule of Five)。

**相关准则**：C.20、C.21

---

### #27 拷贝 `unique_ptr`

**现象 / 错误示例**

```cpp
#include <memory>
void sink(std::unique_ptr<int> p);

void f() {
    auto p = std::make_unique<int>(1);
    sink(p);          // 编译错误：unique_ptr 不可拷贝（独占所有权）
}
```

**为什么错**

`unique_ptr` 表达**独占所有权**,故意禁用拷贝。想把它传给别处,你需要的是**转移所有权**,而不是复制。

**正确做法**

```cpp
#include <memory>
#include <utility>
void sink(std::unique_ptr<int> p);
void observe(int* p);          // 借用：用裸指针/引用表达「不拥有」

void f() {
    auto p = std::make_unique<int>(1);
    observe(p.get());          // 只借用，不转移
    sink(std::move(p));        // 显式转移所有权，之后 p 为空
}
```

用 `std::move` 转移所有权;只是「借用」时传裸指针或引用。

**适用标准**：C++11/14。

**相关准则**：R.32、R.33

---

### #28 裸指针与智能指针混用所有权

**现象 / 错误示例**

```cpp
#include <memory>
void f() {
    int* raw = new int(1);
    std::shared_ptr<int> sp1(raw);
    std::shared_ptr<int> sp2(raw);   // 两个独立控制块，各自以为独占 → 双重释放
}
```

**为什么错**

从**同一个裸指针**分别构造多个 `shared_ptr`,会创建各自独立的引用计数(控制块),互不知晓,最终各自释放一次,造成双重释放。

**正确做法**

```cpp
#include <memory>
void f() {
    auto sp1 = std::make_shared<int>(1);   // 一次创建，唯一控制块
    std::shared_ptr<int> sp2 = sp1;         // 共享同一控制块，引用计数变 2
}
```

用 `make_shared` 创建,并通过**拷贝已有的 shared_ptr** 来共享,绝不从裸指针二次构造。

**适用标准**：C++11。

**相关准则**：R.22、R.24

---

### #29 把 `shared_ptr` 当默认指针类型

**现象 / 错误示例**

```cpp
#include <memory>
// 明明是独占/局部所有权，却处处 shared_ptr
std::shared_ptr<int> compute() {
    return std::make_shared<int>(42);   // 引用计数原子操作开销、语义含糊
}
```

**为什么错**

`shared_ptr` 带来引用计数(且计数是原子操作,有并发开销)和「共享所有权」的语义。把它当默认指针会掩盖真实的所有权关系,还平白增加开销。多数场景其实是独占或借用。

**正确做法**

```cpp
#include <memory>
std::unique_ptr<int> compute() {          // 独占所有权用 unique_ptr
    return std::make_unique<int>(42);
}
// 只有确实需要多方共享生命周期时，才用 shared_ptr
```

默认用 `unique_ptr` 表达独占;裸指针/引用表达借用;仅在真正共享生命周期时才用 `shared_ptr`。

**适用标准**：C++11/14。

**相关准则**：R.20、R.21

---

### #30 `shared_ptr` 循环引用未用 `weak_ptr`

**现象 / 错误示例**

```cpp
#include <memory>
struct Node {
    std::shared_ptr<Node> next;
    std::shared_ptr<Node> prev;   // 双向都 shared → 互相持有 → 引用计数永不归零
};
void f() {
    auto a = std::make_shared<Node>();
    auto b = std::make_shared<Node>();
    a->next = b;
    b->prev = a;                  // a、b 互相强引用，离开作用域后都不会析构 → 泄漏
}
```

**为什么错**

两个对象通过 `shared_ptr` 互相强引用时,引用计数无法归零,谁都不会被释放,形成**引用环导致的泄漏**。

**正确做法**

```cpp
#include <memory>
struct Node {
    std::shared_ptr<Node> next;   // 一个方向强引用（拥有）
    std::weak_ptr<Node> prev;     // 反向用 weak_ptr（不增加计数）
};
```

打破环:把其中一个方向改为 `weak_ptr`(表达「观察但不拥有」),使用时 `lock()` 提升为 `shared_ptr` 并判空。

**适用标准**：C++11。

**相关准则**：R.24

---

### #31 工厂函数返回裸拥有指针

**现象 / 错误示例**

```cpp
Widget* createWidget() {         // 返回裸指针，调用者不知是否要负责 delete
    return new Widget();
}
void f() {
    Widget* w = createWidget();
    // 忘记 delete → 泄漏；或误 delete 两次 → 崩溃
}
```

**为什么错**

返回裸的「拥有指针」把释放责任丢给调用者,却不在类型上表达出来,极易泄漏或双重释放。

**正确做法**

```cpp
#include <memory>
std::unique_ptr<Widget> createWidget() {   // 类型即文档：所有权转移给调用者
    return std::make_unique<Widget>();
}
void f() {
    auto w = createWidget();               // 自动释放
}
```

工厂函数返回 `unique_ptr`(或 `shared_ptr`),用类型明确所有权转移。

**适用标准**：C++11/14。

**相关准则**：R.3、F.26

---

### #32 对 `unique_ptr` 管理的内存再 `delete`

**现象 / 错误示例**

```cpp
#include <memory>
void f() {
    auto p = std::make_unique<int>(1);
    delete p.get();   // 错误：手动 delete 了 unique_ptr 拥有的内存
}                     // p 析构时再次 delete → 双重释放
```

**为什么错**

`p.get()` 返回的是**借用指针**,所有权仍属于 `unique_ptr`。手动 `delete` 它之后,`unique_ptr` 析构时会再次释放,双重释放。

**正确做法**

```cpp
#include <memory>
void f() {
    auto p = std::make_unique<int>(1);
    p.reset();        // 需要提前释放就用 reset()，让智能指针自己来
}
```

永远不要 `delete` 智能指针 `get()` 出来的裸指针;需要提前释放用 `reset()`。

**适用标准**：C++11/14。

**相关准则**：R.11、R.33

---

### #33 用 `new` 动态分配 STL 容器

**现象 / 错误示例**

```cpp
#include <vector>
void f() {
    std::vector<int>* v = new std::vector<int>();  // 容器本身还要手动管理 → 多此一举
    v->push_back(1);
    delete v;                                       // 又要记得释放
}
```

**为什么错**

STL 容器自身已是 RAII 类型,内部数据在堆上自动管理。再用 `new` 把容器本身放堆上,等于给一个已经自管理的东西又套一层手动管理,徒增泄漏风险。

**正确做法**

```cpp
#include <vector>
void f() {
    std::vector<int> v;    // 直接值语义，栈上对象，内部数据在堆
    v.push_back(1);
}                          // 自动清理
```

容器直接按值使用;确需堆上共享时用 `make_shared<std::vector<int>>()`,而非裸 `new`。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：R.5、C.149

---

### #34 所有权不清晰：谁负责释放

**现象 / 错误示例**

```cpp
struct Cache {
    Widget* w;             // 这个 w 是 Cache 拥有的，还是借用别处的？无从判断
};
void register_widget(Widget* w);   // 函数会保存并接管 w 吗？看不出来
```

**为什么错**

裸指针不表达所有权。「这个指针我要不要 delete」全靠注释和口口相传,团队协作中必然出错——要么都不释放(泄漏),要么都释放(双重释放)。

**正确做法**

```cpp
#include <memory>
struct Cache {
    std::shared_ptr<Widget> owned;   // 明确：Cache 共享所有权
    Widget* observed = nullptr;      // 明确：仅借用，不负责释放
};
void register_widget(std::unique_ptr<Widget> w);   // 明确：接管所有权
void use_widget(const Widget& w);                  // 明确：只借用
```

用类型编码所有权:`unique_ptr`/`shared_ptr` = 拥有,裸指针/引用 = 借用。让「谁释放」一目了然。

**适用标准**：C++11。

**相关准则**：R.3、R.4、F.7

---

### #35 不用 `make_shared` / `make_unique`

**现象 / 错误示例**

```cpp
#include <memory>
void sink(std::shared_ptr<Widget>, int);
int may_throw();

void f() {
    // 参数求值顺序未指定：可能先 new Widget，再调 may_throw() 抛异常 → Widget 泄漏
    sink(std::shared_ptr<Widget>(new Widget()), may_throw());
}
```

**为什么错**

用 `new` 直接构造智能指针,在与其他可能抛异常的表达式并列时,存在**异常安全漏洞**(对象已 new 但还没托管给智能指针时抛异常就泄漏)。此外 `make_shared` 还能把对象与控制块一次分配,更高效。

**正确做法**

```cpp
#include <memory>
void sink(std::shared_ptr<Widget>, int);
int may_throw();

void f() {
    sink(std::make_shared<Widget>(), may_throw());   // 分配与托管原子完成，异常安全
}
```

一律用 `make_shared`/`make_unique`,既异常安全又高效。

**适用标准**：`make_shared` 为 C++11,`make_unique` 为 C++14(C++17 收紧了求值顺序但仍推荐 make 系列)。

**相关准则**：R.22、R.23

---

### #36 用 `this` 构造 shared_ptr 产生第二个控制块

**现象 / 错误示例**

```cpp
#include <memory>
#include <vector>

struct Session {
    std::shared_ptr<Session> self() {
        return std::shared_ptr<Session>(this);   // 错误：从裸 this 新建控制块
    }
};

void f() {
    auto s = std::make_shared<Session>();   // 控制块 A（管理 s）
    auto dup = s->self();                    // 控制块 B（又管理同一对象）
}   // A、B 各释放一次 → 双重释放 / 崩溃
```

**为什么错**

对象已被外部的 `shared_ptr` 管理(控制块 A)。在成员函数里用 `this` 再构造一个 `shared_ptr`,会创建**第二个独立控制块 B**,两个控制块都认为自己独占该对象,最终各释放一次,造成**双重释放**。

**正确做法**

```cpp
#include <memory>

struct Session : std::enable_shared_from_this<Session> {
    std::shared_ptr<Session> self() {
        return shared_from_this();   // 复用已有控制块，引用计数正确 +1
    }
    // 注意：不能在构造函数中调用 shared_from_this()——
    // 此刻还没有任何 shared_ptr 管理该对象，会抛 std::bad_weak_ptr。
};

void f() {
    auto s = std::make_shared<Session>();   // 必须由 shared_ptr 持有
    auto dup = s->self();                    // 与 s 共享同一控制块
}
```

让类继承 `std::enable_shared_from_this<T>`,在成员函数里用 `shared_from_this()` 获取共享同一控制块的 `shared_ptr`。前提是该对象**已经**由某个 `shared_ptr` 管理;**不要在构造函数中调用**它(此时尚无 `shared_ptr`,会抛 `std::bad_weak_ptr`)。回调/异步场景下的 lambda 捕获 `this` 悬垂问题参见 [#82](ch09-concurrency.md#82-逃逸的-lambda-按引用--this-捕获导致悬垂)。

**适用标准**：C++11。

**相关准则**：R.24、C.149
