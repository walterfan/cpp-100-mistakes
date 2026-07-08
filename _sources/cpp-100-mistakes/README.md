# 《100 个 C++ 语言典型错误》

> 借鉴 *100 Go Mistakes and How to Avoid Them* 的组织形式,为中文 C++ 开发者整理的一份「错误目录」。

## 前言

C++ 常被形容为「易学难精」。它的手动内存模型、无处不在的未定义行为(undefined behavior, UB)、微妙的移动语义、复杂的模板机制以及并发陷阱,共同构成了一条即使是资深工程师也会反复踩中的「长尾错误」。

本书把这些典型错误归纳为 **13 章**,逐条给出**错误示例 → 为什么错 → 正确做法**,并标注该修复所依赖的 **C++ 标准版本**与(可选的)**ISO C++ Core Guidelines** 条目。

书名取「100」是一个整数化的品牌称呼;**本书实际收录 100+ 条(约 105 条)典型错误**,编号 `#1`–`#105` 全局连续。多出来的几条(如 `shared_from_this` 误用、lambda 悬垂捕获、Linux `epoll` 误用)因实战价值高而特意保留,而非删掉较弱条目凑整。

**面向读者**:已经会写 C++、但希望系统地了解「哪些地方最容易出错」的开发者。本书不是语言教程,假设你已具备基本的 C++ 知识。

**目标标准**:现代 C++(C++11 ~ C++20/23),同时标记出那些自 C++98 起就存在、至今仍在坑人的遗留问题。

## 如何阅读:条目格式

全书每一条错误都遵循固定模板,便于扫读:

```
### #N 标题（一句话概括错误）

**现象 / 错误示例**
（一段最小化的、只演示这一个错误的坏代码）

**为什么错**
（解释原因;若为未定义行为会明确标注「未定义行为(UB)」）

**正确做法**
（一段符合惯用法的、修复后的代码）

**适用标准**：C++11 / C++14 / C++17 / C++20 / C++23；或「C++98 遗留」；平台相关条目会标注「Linux 平台相关」

**相关准则**：ISO C++ Core Guidelines 条目编号（如 C.35、ES.20；可选）
```

约定:**正文用简体中文,代码与标准库名称保持英文**。术语首次出现时给出英文原词。若一个错误与其他章节相关,采用交叉引用而非重复条目。

## 章节与编号区间

| 章 | 文件 | 主题 | 编号区间 |
|----|------|------|----------|
| 1 | [ch01-organization.md](ch01-organization.md) | 代码与项目组织 | #1–#6 |
| 2 | [ch02-fundamental-types.md](ch02-fundamental-types.md) | 基本类型与转换 | #7–#15 |
| 3 | [ch03-memory-raii.md](ch03-memory-raii.md) | 内存管理与 RAII | #16–#25 |
| 4 | [ch04-ownership.md](ch04-ownership.md) | 资源与所有权 | #26–#36 |
| 5 | [ch05-move-semantics.md](ch05-move-semantics.md) | 移动语义与值类别 | #37–#45 |
| 6 | [ch06-classes-inheritance.md](ch06-classes-inheritance.md) | 类、对象与继承 | #46–#55 |
| 7 | [ch07-templates.md](ch07-templates.md) | 模板与泛型 | #56–#64 |
| 8 | [ch08-stl.md](ch08-stl.md) | 标准库容器与算法 | #65–#74 |
| 9 | [ch09-concurrency.md](ch09-concurrency.md) | 并发 | #75–#85 |
| 10 | [ch10-error-handling.md](ch10-error-handling.md) | 错误处理 | #86–#93 |
| 11 | [ch11-standard-library.md](ch11-standard-library.md) | 标准库与 API 使用 | #94–#98 |
| 12 | [ch12-performance.md](ch12-performance.md) | 性能与优化 | #99–#102 |
| 13 | [ch13-systems-linux-io.md](ch13-systems-linux-io.md) | 系统编程与 Linux I/O(平台相关) | #103–#105 |

## 完整目录（100+ 条）

### 第 1 章 代码与项目组织
- [#1 头文件缺少 include guard / `#pragma once`](ch01-organization.md#1-头文件缺少-include-guard--pragma-once)
- [#2 在头文件中定义非 inline 函数导致重复定义](ch01-organization.md#2-在头文件中定义非-inline-函数导致重复定义)
- [#3 在头文件中使用 `using namespace std;`](ch01-organization.md#3-在头文件中使用-using-namespace-std)
- [#4 模板定义放在 .cpp 中导致链接错误](ch01-organization.md#4-模板定义放在-cpp-中导致链接错误)
- [#5 跨翻译单元的全局对象初始化顺序问题](ch01-organization.md#5-跨翻译单元的全局对象初始化顺序问题)
- [#6 声明变量却被解析为函数（most vexing parse）](ch01-organization.md#6-声明变量却被解析为函数most-vexing-parse)

### 第 2 章 基本类型与转换
- [#7 有符号 / 无符号混用比较](ch02-fundamental-types.md#7-有符号--无符号混用比较)
- [#8 有符号整型溢出是未定义行为](ch02-fundamental-types.md#8-有符号整型溢出是未定义行为)
- [#9 隐式窄化转换丢失数据](ch02-fundamental-types.md#9-隐式窄化转换丢失数据)
- [#10 用 `==` 比较浮点数](ch02-fundamental-types.md#10-用--比较浮点数)
- [#11 用浮点表示货币金额](ch02-fundamental-types.md#11-用浮点表示货币金额)
- [#12 假设 `char` 有符号或无符号](ch02-fundamental-types.md#12-假设-char-有符号或无符号)
- [#13 位移超过位宽是未定义行为](ch02-fundamental-types.md#13-位移超过位宽是未定义行为)
- [#14 `int` 与 `size_t` 混用导致回绕](ch02-fundamental-types.md#14-int-与-size_t-混用导致回绕)
- [#15 误用 `auto` 丢失引用 / const](ch02-fundamental-types.md#15-误用-auto-丢失引用--const)

### 第 3 章 内存管理与 RAII
- [#16 `new` 后忘记 `delete` 造成泄漏](ch03-memory-raii.md#16-new-后忘记-delete-造成泄漏)
- [#17 `new[]` 用 `delete` 释放是未定义行为](ch03-memory-raii.md#17-new-用-delete-释放是未定义行为)
- [#18 重复 `delete` 造成双重释放](ch03-memory-raii.md#18-重复-delete-造成双重释放)
- [#19 悬垂指针 use-after-free](ch03-memory-raii.md#19-悬垂指针-use-after-free)
- [#20 使用未初始化的指针](ch03-memory-raii.md#20-使用未初始化的指针)
- [#21 返回栈上对象的地址或引用](ch03-memory-raii.md#21-返回栈上对象的地址或引用)
- [#22 异常路径下手动 `delete` 泄漏](ch03-memory-raii.md#22-异常路径下手动-delete-泄漏)
- [#23 用裸 `new/delete` 而非 RAII](ch03-memory-raii.md#23-用裸-newdelete-而非-raii)
- [#24 过度堆分配与内存碎片](ch03-memory-raii.md#24-过度堆分配与内存碎片)
- [#25 `delete` 后不置空指针](ch03-memory-raii.md#25-delete-后不置空指针)

### 第 4 章 资源与所有权
- [#26 违反 Rule of 0/3/5](ch04-ownership.md#26-违反-rule-of-035)
- [#27 拷贝 `unique_ptr`](ch04-ownership.md#27-拷贝-unique_ptr)
- [#28 裸指针与智能指针混用所有权](ch04-ownership.md#28-裸指针与智能指针混用所有权)
- [#29 把 `shared_ptr` 当默认指针类型](ch04-ownership.md#29-把-shared_ptr-当默认指针类型)
- [#30 `shared_ptr` 循环引用未用 `weak_ptr`](ch04-ownership.md#30-shared_ptr-循环引用未用-weak_ptr)
- [#31 工厂函数返回裸拥有指针](ch04-ownership.md#31-工厂函数返回裸拥有指针)
- [#32 对 `unique_ptr` 管理的内存再 `delete`](ch04-ownership.md#32-对-unique_ptr-管理的内存再-delete)
- [#33 用 `new` 动态分配 STL 容器](ch04-ownership.md#33-用-new-动态分配-stl-容器)
- [#34 所有权不清晰：谁负责释放](ch04-ownership.md#34-所有权不清晰谁负责释放)
- [#35 不用 `make_shared` / `make_unique`](ch04-ownership.md#35-不用-make_shared--make_unique)
- [#36 用 `this` 构造 shared_ptr 产生第二个控制块](ch04-ownership.md#36-用-this-构造-shared_ptr-产生第二个控制块)

### 第 5 章 移动语义与值类别
- [#37 使用已被 move 的对象](ch05-move-semantics.md#37-使用已被-move-的对象)
- [#38 move 构造 / 赋值未标 `noexcept`](ch05-move-semantics.md#38-move-构造--赋值未标-noexcept)
- [#39 对返回值滥用 `std::move` 抑制 NRVO](ch05-move-semantics.md#39-对返回值滥用-stdmove-抑制-nrvo)
- [#40 对 `const` 对象 `std::move` 静默退化为拷贝](ch05-move-semantics.md#40-对-const-对象-stdmove-静默退化为拷贝)
- [#41 实现了移动构造却漏了移动赋值](ch05-move-semantics.md#41-实现了移动构造却漏了移动赋值)
- [#42 移动后未重置源对象状态](ch05-move-semantics.md#42-移动后未重置源对象状态)
- [#43 按值传参与完美转发混淆](ch05-move-semantics.md#43-按值传参与完美转发混淆)
- [#44 `std::move` 与 `std::forward` 误用](ch05-move-semantics.md#44-stdmove-与-stdforward-误用)
- [#45 对 moved-from 状态假设过强](ch05-move-semantics.md#45-对-moved-from-状态假设过强)

### 第 6 章 类、对象与继承
- [#46 基类缺少虚析构函数](ch06-classes-inheritance.md#46-基类缺少虚析构函数)
- [#47 在构造 / 析构中调用虚函数](ch06-classes-inheritance.md#47-在构造--析构中调用虚函数)
- [#48 对象切片（object slicing）](ch06-classes-inheritance.md#48-对象切片object-slicing)
- [#49 在构造 / 析构中调用纯虚函数是 UB](ch06-classes-inheritance.md#49-在构造--析构中调用纯虚函数是-ub)
- [#50 隐藏而非重写（缺 `override`）](ch06-classes-inheritance.md#50-隐藏而非重写缺-override)
- [#51 拷贝构造中的浅拷贝](ch06-classes-inheritance.md#51-拷贝构造中的浅拷贝)
- [#52 成员初始化顺序与声明顺序不一致](ch06-classes-inheritance.md#52-成员初始化顺序与声明顺序不一致)
- [#53 未处理自赋值](ch06-classes-inheritance.md#53-未处理自赋值)
- [#54 单参数构造函数未加 `explicit`](ch06-classes-inheritance.md#54-单参数构造函数未加-explicit)
- [#55 以值方式按基类传递派生对象](ch06-classes-inheritance.md#55-以值方式按基类传递派生对象)

### 第 7 章 模板与泛型
- [#56 忘记 `typename` / `template` 消歧](ch07-templates.md#56-忘记-typename--template-消歧)
- [#57 ADL 引入意外重载](ch07-templates.md#57-adl-引入意外重载)
- [#58 该用 concepts 却硬写 `enable_if`](ch07-templates.md#58-该用-concepts-却硬写-enable_if)
- [#59 转发引用与 `const&` 重载歧义](ch07-templates.md#59-转发引用与-const-重载歧义)
- [#60 模板约束缺失导致错误信息难读](ch07-templates.md#60-模板约束缺失导致错误信息难读)
- [#61 显式实例化缺失导致链接错误](ch07-templates.md#61-显式实例化缺失导致链接错误)
- [#62 误解依赖名的查找规则](ch07-templates.md#62-误解依赖名的查找规则)
- [#63 可变参数模板递归展开写错](ch07-templates.md#63-可变参数模板递归展开写错)
- [#64 模板代码膨胀](ch07-templates.md#64-模板代码膨胀)

### 第 8 章 标准库容器与算法
- [#65 迭代器失效后继续使用](ch08-stl.md#65-迭代器失效后继续使用)
- [#66 遍历 `vector` 时改变其大小](ch08-stl.md#66-遍历-vector-时改变其大小)
- [#67 `operator[]` 越界不做边界检查](ch08-stl.md#67-operator-越界不做边界检查)
- [#68 `map::operator[]` 意外插入默认值](ch08-stl.md#68-mapoperator-意外插入默认值)
- [#69 `erase-remove` 惯用法误用](ch08-stl.md#69-erase-remove-惯用法误用)
- [#70 `std::vector<bool>` 特化陷阱](ch08-stl.md#70-stdvectorbool-特化陷阱)
- [#71 传递失效的 `end()`](ch08-stl.md#71-传递失效的-end)
- [#72 算法谓词有副作用](ch08-stl.md#72-算法谓词有副作用)
- [#73 缺少 `reserve` 导致多次重分配](ch08-stl.md#73-缺少-reserve-导致多次重分配)
- [#74 `emplace_back` 与 `push_back` 误用](ch08-stl.md#74-emplace_back-与-push_back-误用)

### 第 9 章 并发
- [#75 共享数据无同步的数据竞争](ch09-concurrency.md#75-共享数据无同步的数据竞争)
- [#76 只保护写不保护读](ch09-concurrency.md#76-只保护写不保护读)
- [#77 原子变量与非原子访问混用](ch09-concurrency.md#77-原子变量与非原子访问混用)
- [#78 误解 memory order](ch09-concurrency.md#78-误解-memory-order)
- [#79 锁顺序不一致导致死锁](ch09-concurrency.md#79-锁顺序不一致导致死锁)
- [#80 忘记 `join` / `detach` 导致 `std::terminate`](ch09-concurrency.md#80-忘记-join--detach-导致-stdterminate)
- [#81 线程按引用捕获局部变量导致悬垂](ch09-concurrency.md#81-线程按引用捕获局部变量导致悬垂)
- [#82 逃逸的 lambda 按引用 / `this` 捕获导致悬垂](ch09-concurrency.md#82-逃逸的-lambda-按引用--this-捕获导致悬垂)
- [#83 条件变量虚假唤醒未循环判断](ch09-concurrency.md#83-条件变量虚假唤醒未循环判断)
- [#84 在析构中做阻塞 I/O](ch09-concurrency.md#84-在析构中做阻塞-io)
- [#85 试图拷贝或移动 `mutex` / `atomic`](ch09-concurrency.md#85-试图拷贝或移动-mutex--atomic)

### 第 10 章 错误处理
- [#86 析构函数抛异常](ch10-error-handling.md#86-析构函数抛异常)
- [#87 从 move 操作抛异常](ch10-error-handling.md#87-从-move-操作抛异常)
- [#88 忽略返回的错误码](ch10-error-handling.md#88-忽略返回的错误码)
- [#89 `catch(...)` 吞掉异常](ch10-error-handling.md#89-catch-吞掉异常)
- [#90 非异常安全的资源获取顺序](ch10-error-handling.md#90-非异常安全的资源获取顺序)
- [#91 用异常处理正常控制流](ch10-error-handling.md#91-用异常处理正常控制流)
- [#92 `noexcept` 标注不当](ch10-error-handling.md#92-noexcept-标注不当)
- [#93 跨模块边界抛异常](ch10-error-handling.md#93-跨模块边界抛异常)

### 第 11 章 标准库与 API 使用
- [#94 `string_view` / `span` 悬垂](ch11-standard-library.md#94-string_view--span-悬垂)
- [#95 `c_str()` 生命周期问题](ch11-standard-library.md#95-c_str-生命周期问题)
- [#96 `std::chrono` 单位混用](ch11-standard-library.md#96-stdchrono-单位混用)
- [#97 误用 C 的 `rand()`](ch11-standard-library.md#97-误用-c-的-rand)
- [#98 `std::endl` 频繁刷新](ch11-standard-library.md#98-stdendl-频繁刷新)

### 第 12 章 性能与优化
- [#99 不必要的拷贝](ch12-performance.md#99-不必要的拷贝)
- [#100 循环内 `string +=` 重复分配](ch12-performance.md#100-循环内-string--重复分配)
- [#101 忽视缓存局部性与数据布局](ch12-performance.md#101-忽视缓存局部性与数据布局)
- [#102 未 profiling 的过早优化](ch12-performance.md#102-未-profiling-的过早优化)

### 第 13 章 系统编程与 Linux I/O（平台相关）
- [#103 epoll ET 模式未循环读到 `EAGAIN`](ch13-systems-linux-io.md#103-epoll-et-模式未循环读到-eagain)
- [#104 `epoll_ctl` 与 `close(fd)` 的竞态](ch13-systems-linux-io.md#104-epoll_ctl-与-closefd-的竞态)
- [#105 `epoll_event.data.ptr` 悬垂](ch13-systems-linux-io.md#105-epoll_eventdataptr-悬垂)

## 参考与致谢

本书在**组织形式与选题**上参考了以下资料,但所有正文与代码均为原创,未逐字抄袭:

- *100 Go Mistakes and How to Avoid Them*, Teiva Harsanyi(章节组织范式)
- [ISO C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
- *Effective Modern C++*, Scott Meyers(移动语义、智能指针相关主题)
