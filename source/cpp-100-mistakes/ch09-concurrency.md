# 第 9 章 并发

[返回目录](README.md)

并发 bug 是最难复现、最难调试的一类:它们依赖时序,常在压力测试或线上才暴露。核心原则是——**并发 bug 靠设计预防,而非靠加锁事后补救**。本章覆盖数据竞争、同步、生命周期与线程管理的常见错误。其中 [#81](#81-线程按引用捕获局部变量导致悬垂)、[#82](#82-逃逸的-lambda-按引用--this-捕获导致悬垂) 是实战中极高频的悬垂问题。

---

### #75 共享数据无同步的数据竞争

**现象 / 错误示例**

```cpp
#include <thread>
int counter = 0;
void worker() {
    for (int i = 0; i < 100000; ++i) ++counter;   // 多线程无保护地读改写同一变量
}
void f() {
    std::thread t1(worker), t2(worker);
    t1.join(); t2.join();
    // counter 结果不确定，且这是数据竞争 → 未定义行为
}
```

**为什么错**

多个线程在无同步的情况下访问同一非原子对象、且至少一个是写,构成**数据竞争(data race)**,是**未定义行为(UB)**。结果不仅是「数值不对」,而是整个程序行为未定义。

**正确做法**

```cpp
#include <thread>
#include <atomic>
std::atomic<int> counter{0};
void worker() {
    for (int i = 0; i < 100000; ++i)
        counter.fetch_add(1, std::memory_order_relaxed);   // 原子递增
}
```

用 `std::atomic` 或互斥量 `std::mutex` 保护共享数据;最好的办法是**尽量不共享可变状态**。

**适用标准**：C++11。

**相关准则**：CP.2、CP.3

---

### #76 只保护写不保护读

**现象 / 错误示例**

```cpp
#include <mutex>
#include <string>
std::mutex m;
std::string shared;
void write(const std::string& s) {
    std::lock_guard<std::mutex> lk(m);
    shared = s;                 // 写有锁
}
std::string read() {
    return shared;              // 读没锁 → 与 write 并发时仍是数据竞争
}
```

**为什么错**

数据竞争的定义要求**所有**并发访问(包括只读)都被同步,只要有一个写。只锁写、不锁读,读与写并发时依然是数据竞争、依然是 UB。

**正确做法**

```cpp
#include <mutex>
#include <shared_mutex>
#include <string>
std::shared_mutex m;
std::string shared;
void write(const std::string& s) {
    std::unique_lock lk(m);            // 写：独占锁
    shared = s;
}
std::string read() {
    std::shared_lock lk(m);            // 读：共享锁（多个读可并发）
    return shared;
}
```

读也必须在锁保护下进行;读多写少时用 `std::shared_mutex`(读写锁)兼顾正确与性能。

**适用标准**：`shared_mutex` 为 C++17(`shared_timed_mutex` 为 C++14);类模板实参推导为 C++17。

**相关准则**：CP.3

---

### #77 原子变量与非原子访问混用

**现象 / 错误示例**

```cpp
#include <atomic>
std::atomic<bool> ready{false};
int data = 0;                    // 普通变量

void producer() {
    data = 42;                   // 非原子写
    ready = true;                // 原子写
}
void consumer() {
    while (!ready) {}
    // 期望这里 data 一定是 42，但默认 memory order 下，
    // 若混用不当仍可能读到旧的 data（取决于 order 语义）
}
```

**为什么错**

对同一逻辑数据,一部分用原子、一部分用普通变量访问,或对原子变量既做原子又做非原子访问,会破坏内存序保证,产生难以察觉的可见性问题。

**正确做法**

```cpp
#include <atomic>
std::atomic<bool> ready{false};
int data = 0;

void producer() {
    data = 42;
    ready.store(true, std::memory_order_release);   // release：之前的写对 acquire 可见
}
void consumer() {
    while (!ready.load(std::memory_order_acquire)) {}
    // acquire 之后，能正确看到 producer 在 release 之前的 data = 42
}
```

用配对的 acquire/release 建立「happens-before」关系;不要对同一数据混用原子与非原子访问。参见 [#78](#78-误解-memory-order)。

**适用标准**：C++11。

**相关准则**：CP.20、CP.100

---

### #78 误解 memory order

**现象 / 错误示例**

```cpp
#include <atomic>
std::atomic<int> x{0}, y{0};
void t1() {
    x.store(1, std::memory_order_relaxed);   // relaxed 不保证与其他变量的顺序
    y.store(1, std::memory_order_relaxed);
}
// 另一线程可能看到 y==1 但 x==0，与直觉相悖
```

**为什么错**

`memory_order_relaxed` 只保证单个原子变量自身的原子性,**不建立跨变量的顺序或可见性**。误以为「原子就自动有序」是并发中最常见的深坑,会导致极难复现的乱序 bug。

**正确做法**

```cpp
#include <atomic>
std::atomic<int> x{0}, y{0};
void t1() {
    x.store(1, std::memory_order_release);
    y.store(1, std::memory_order_release);
}
// 不确定时，使用默认的 memory_order_seq_cst（顺序一致），最易推理
```

除非你能证明更弱的序正确且必要,否则**使用默认的 `memory_order_seq_cst`**;`relaxed` 只用于确实不需要跨变量顺序的场景(如纯计数器)。

**适用标准**：C++11。

**相关准则**：CP.100、CP.101

---

### #79 锁顺序不一致导致死锁

**现象 / 错误示例**

```cpp
#include <mutex>
std::mutex a, b;
void t1() {
    std::lock_guard<std::mutex> la(a);
    std::lock_guard<std::mutex> lb(b);   // t1: 先 a 后 b
}
void t2() {
    std::lock_guard<std::mutex> lb(b);
    std::lock_guard<std::mutex> la(a);   // t2: 先 b 后 a → 与 t1 交叉即死锁
}
```

**为什么错**

两个线程以**相反顺序**获取两把锁时,可能各持一把、互相等待对方,形成**死锁(deadlock)**。

**正确做法**

```cpp
#include <mutex>
std::mutex a, b;
void t1() {
    std::scoped_lock lk(a, b);   // 一次性锁多把锁，内部避免死锁（C++17）
}
void t2() {
    std::scoped_lock lk(a, b);   // 顺序无所谓，scoped_lock 保证不死锁
}
```

用 `std::scoped_lock`(C++17)一次性获取多把锁(内部用免死锁算法);或在全局约定**固定的加锁顺序**。

**适用标准**：`scoped_lock` 为 C++17;`std::lock` 为 C++11。

**相关准则**：CP.20、CP.21

---

### #80 忘记 `join` / `detach` 导致 `std::terminate`

**现象 / 错误示例**

```cpp
#include <thread>
void f() {
    std::thread t([]{ /* work */ });
    // 忘记 t.join() 或 t.detach()
}   // t 析构时仍 joinable → 调用 std::terminate() 直接终止程序
```

**为什么错**

`std::thread` 析构时若仍处于 `joinable` 状态(既没 `join` 也没 `detach`),会调用 `std::terminate()` 终止整个程序。这是为了避免「线程还在跑,资源却没了」的更隐蔽错误。

**正确做法**

```cpp
#include <thread>
void f() {
    std::thread t([]{ /* work */ });
    t.join();               // 等待其结束
}

// C++20：std::jthread 析构时自动 join，无需手动管理
#include <thread>
void g() {
    std::jthread t([]{ /* work */ });   // 离开作用域自动 join
}
```

每个 `std::thread` 都必须在析构前 `join` 或 `detach`;C++20 起优先用 `std::jthread`(RAII,自动 join,还支持协作式取消)。

**适用标准**：`std::thread` 为 C++11;`std::jthread` 为 C++20。

**相关准则**：CP.25、CP.26

---

### #81 线程按引用捕获局部变量导致悬垂

**现象 / 错误示例**

```cpp
#include <thread>
#include <string>
std::thread startWork() {
    std::string local = "config";
    std::thread t([&local] {          // 按引用捕获局部变量
        use(local);                   // 线程运行时，startWork 早已返回，local 已销毁
    });
    return t;                          // t 逃逸出作用域，local 却随 startWork 销毁
}
```

**为什么错**

线程(或 `std::async` 任务)的执行与创建它的作用域**异步**。若 lambda **按引用捕获**了局部变量,而该局部在线程真正运行前就已销毁,线程读到的是**悬垂引用**,是 use-after-free、**未定义行为(UB)**。

**正确做法**

```cpp
#include <thread>
#include <string>
std::thread startWork() {
    std::string local = "config";
    std::thread t([local] {           // 按值捕获，线程持有自己的副本
        use(local);
    });
    return t;
}
```

传给线程/异步任务的 lambda **按值捕获**需要的数据(或捕获 `shared_ptr` 共享所有权),不要按引用捕获生命周期短于线程的对象。参见 [#19](ch03-memory-raii.md#19-悬垂指针-use-after-free)。

**适用标准**：C++11。

**相关准则**：CP.31、F.53

---

### #82 逃逸的 lambda 按引用 / `this` 捕获导致悬垂

**现象 / 错误示例**

```cpp
#include <functional>
#include <vector>
#include <string>

struct Button {
    std::string label = "OK";
    std::function<void()> onClick;
    void setup(std::vector<std::function<void()>>& callbacks) {
        onClick = [this] {                 // 按 this 捕获（等价于捕获裸指针）
            std::cout << label;            // 回调触发时若 Button 已析构 → 悬垂
        };
        callbacks.push_back([&] {          // [&] 按引用捕获局部/成员
            std::cout << label;            // 存入 callbacks 后逃逸出 setup 作用域
        });
    }
};
```

**为什么错**

当 lambda 被存入回调、容器、定时器、事件循环等**比它的捕获对象活得更久**的地方(即「逃逸」),按引用 `[&]` 或按 `this` 捕获都只是保存了地址/裸指针。等回调真正触发时,被捕获的对象可能已析构,访问即**悬垂引用/指针**,是 use-after-free、**未定义行为(UB)**。按 `this` 捕获尤其隐蔽——它捕获的是裸 `this` 指针,对象销毁后回调仍持有它。

**正确做法**

```cpp
#include <functional>
#include <memory>
#include <string>

struct Button : std::enable_shared_from_this<Button> {
    std::string label = "OK";
    std::function<void()> onClick;
    void setup() {
        // 方式一：按值捕获需要的数据
        std::string cap = label;
        onClick = [cap] { std::cout << cap; };

        // 方式二：捕获 weak_ptr，回调时提升并判存活（对象由 shared_ptr 管理时）
        std::weak_ptr<Button> weak = weak_from_this();
        onClick = [weak] {
            if (auto self = weak.lock()) std::cout << self->label;  // 存活才访问
        };
    }
};
```

会逃逸的 lambda:优先**按值捕获**所需数据;需要访问对象自身时捕获 `shared_ptr`/`weak_ptr`(用 `weak_ptr` + `lock()` 避免延长生命周期又能安全判活),或借助 `enable_shared_from_this`(见 [#36](ch04-ownership.md#36-用-this-构造-shared_ptr-产生第二个控制块))。C++20 可用 `[=, this]` 显式表达按值捕获 this 副本的意图。绝不在逃逸的 lambda 里用 `[&]` 捕获短命对象。

**适用标准**：C++11(`weak_from_this` 为 C++17;显式 `[=, this]` 为 C++20)。

**相关准则**：F.53、CP.31

---

### #83 条件变量虚假唤醒未循环判断

**现象 / 错误示例**

```cpp
#include <condition_variable>
#include <mutex>
std::mutex m;
std::condition_variable cv;
bool ready = false;
void wait_for_ready() {
    std::unique_lock<std::mutex> lk(m);
    if (!ready) cv.wait(lk);     // 用 if：虚假唤醒时会误以为条件已满足
    // ...
}
```

**为什么错**

条件变量可能发生**虚假唤醒(spurious wakeup)**——在条件并未满足时被唤醒。用 `if` 判断一次就往下走,会在条件仍不满足时错误地继续执行。

**正确做法**

```cpp
#include <condition_variable>
#include <mutex>
std::mutex m;
std::condition_variable cv;
bool ready = false;
void wait_for_ready() {
    std::unique_lock<std::mutex> lk(m);
    cv.wait(lk, [] { return ready; });   // 带谓词的 wait：内部循环判断，防虚假唤醒
}
```

始终用**带谓词的 `wait`**(等价于 `while (!pred()) cv.wait(lk);`),它会循环检查条件,自动处理虚假唤醒。

**适用标准**：C++11。

**相关准则**：CP.42

---

### #84 在析构中做阻塞 I/O

**现象 / 错误示例**

```cpp
struct Connection {
    ~Connection() {
        sendGoodbye();       // 析构里做网络/磁盘等阻塞 I/O
        flushToDisk();       // 可能抛异常 → 从析构抛出 → std::terminate
    }
};
```

**为什么错**

析构函数应快速、不抛异常。在析构里做阻塞 I/O 会:拖慢栈展开、在异常传播中卡住、若 I/O 抛异常还会从析构抛出而触发 `std::terminate`(见 [#86](ch10-error-handling.md#86-析构函数抛异常))。

**正确做法**

```cpp
struct Connection {
    void close() {           // 提供显式的、可失败可报告的关闭方法
        sendGoodbye();
        flushToDisk();
    }
    ~Connection() noexcept {
        try { /* 仅做无害的本地资源释放 */ } catch (...) {}   // 不抛出
    }
};
```

把可能阻塞/失败的收尾操作放到**显式的 `close()`/`shutdown()`** 方法里,让调用方能处理错误;析构只做快速、`noexcept` 的本地清理。

**适用标准**：C++11(`noexcept`)。

**相关准则**：C.36、E.16

---

### #85 试图拷贝或移动 `mutex` / `atomic`

**现象 / 错误示例**

```cpp
#include <mutex>
struct Registry {
    std::mutex m;
    // ...
};
void f(Registry r);        // 按值传参 → 试图拷贝 Registry → 拷贝其中的 mutex
// 编译错误：std::mutex 的拷贝构造被删除
```

**为什么错**

`std::mutex`、`std::atomic`、`std::condition_variable` 等同步原语**不可拷贝、不可移动**(拷贝一把「锁」在语义上毫无意义)。含有它们的类默认也变得不可拷贝/移动,按值传递会编译失败,或诱使你写出错误的手动拷贝。

**正确做法**

```cpp
#include <mutex>
struct Registry {
    std::mutex m;
};
void f(Registry& r);       // 按引用传递含同步原语的对象

// 若类确实需要可拷贝，同步原语不应作为「值」的一部分被拷贝，
// 而应在拷贝时各自持有独立的锁（自定义拷贝，锁保护数据但不拷贝锁本身）
```

含同步原语的对象按引用(或指针/智能指针)传递,不要按值;若类需要可拷贝语义,自定义拷贝操作,只拷贝被保护的数据、各自新建锁。

**适用标准**：C++11。

**相关准则**：CP.20、C.20
