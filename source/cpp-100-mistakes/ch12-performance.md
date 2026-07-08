# 第 12 章 性能与优化

[返回目录](README.md)

C++ 以性能著称,但「写得快」需要理解拷贝、分配、缓存等成本。本章的原则是:先保证正确与清晰,再基于**测量**做优化——但同时避免那些无谓的、随手就能消除的浪费。

---

### #99 不必要的拷贝

**现象 / 错误示例**

```cpp
#include <vector>
#include <string>
void process(std::vector<std::string> data) {   // 按值传大对象 → 每次调用都整体拷贝
    for (std::string s : data) {                 // 逐元素拷贝
        use(s);
    }
}
```

**为什么错**

按值传递大对象(容器、字符串)会触发昂贵的深拷贝;在循环里按值取元素同样逐个拷贝。这些拷贝往往完全没必要,是最常见的性能浪费。

**正确做法**

```cpp
#include <vector>
#include <string>
void process(const std::vector<std::string>& data) {   // 只读入参用 const 引用
    for (const std::string& s : data) {                 // 引用遍历，零拷贝
        use(s);
    }
}
```

只读的大对象参数用 `const T&`;遍历用 `const auto&`/`const T&`。只有确实需要独立副本(会修改、要存起来)时才按值。参见 [#15](ch02-fundamental-types.md#15-误用-auto-丢失引用--const)、[#43](ch05-move-semantics.md#43-按值传参与完美转发混淆)。

**适用标准**：C++98 遗留(范围 for 为 C++11)。

**相关准则**：F.16、Per.11

---

### #100 循环内 `string +=` 重复分配

**现象 / 错误示例**

```cpp
#include <string>
#include <vector>
std::string join(const std::vector<std::string>& parts) {
    std::string result;
    for (const auto& p : parts)
        result += p;         // 每次 += 可能触发重分配 + 拷贝已有内容 → O(n²) 最坏
    return result;
}
```

**为什么错**

字符串/容器在容量不足时按倍数增长并搬移已有内容。在循环里不断追加而不预留容量,可能反复重分配,最坏退化为二次方复杂度。

**正确做法**

```cpp
#include <string>
#include <vector>
#include <numeric>
std::string join(const std::vector<std::string>& parts) {
    std::size_t total = 0;
    for (const auto& p : parts) total += p.size();
    std::string result;
    result.reserve(total);          // 一次预留足够容量
    for (const auto& p : parts) result += p;   // 不再重分配
    return result;
}
```

已知或可估算最终大小时先 `reserve`。参见 [#73](ch08-stl.md#73-缺少-reserve-导致多次重分配)。

**适用标准**：C++98 遗留(所有版本)。

**相关准则**：Per.7、Per.19

---

### #101 忽视缓存局部性与数据布局

**现象 / 错误示例**

```cpp
#include <vector>
#include <memory>
struct Particle { float x, y, z; /* ...更多字段... */ };

// 指针数组：每个元素散落在堆各处，遍历时缓存频繁未命中
std::vector<std::unique_ptr<Particle>> particles;
void update() {
    for (auto& p : particles) p->x += 1.0f;   // 每次跳到不同的堆地址
}
```

**为什么错**

现代 CPU 的性能高度依赖缓存。数据分散在堆各处(指针间接、链式结构)会导致大量缓存未命中,遍历性能远低于连续存储。这类问题在数据密集的热点循环里尤为明显。

**正确做法**

```cpp
#include <vector>
struct Particle { float x, y, z; };

std::vector<Particle> particles;      // 连续存储，遍历缓存友好
void update() {
    for (auto& p : particles) p.x += 1.0f;   // 顺序访问，命中缓存
}
// 更进一步：热点场景可考虑 SoA（结构体数组 → 数组的结构体）提升向量化
```

热点数据用连续容器(`std::vector`)按值存储;避免不必要的指针间接;必要时按访问模式重新组织数据布局(如 SoA)。但——先测量再优化(见 [#102](#102-未-profiling-的过早优化))。

**适用标准**：C++11(智能指针示例);原则与版本无关。

**相关准则**：Per.11、Per.19

---

### #102 未 profiling 的过早优化

**现象 / 错误示例**

```cpp
// 凭直觉「优化」：把清晰的代码改写成晦涩的位运算/手工展开循环，
// 却没有测量证明这里是瓶颈，也没验证优化真的更快
int slow_but_clear(int x) { return x * 2; }
int "optimized"(int x) { return x << 1; }   // 编译器本就会做，改写只降低可读性
```

**为什么错**

在没有 profiling 数据的情况下凭猜测优化,往往:优化了非瓶颈(无收益)、牺牲了可读性和正确性、甚至比编译器自动优化更差。「过早优化是万恶之源」。

**正确做法**

```cpp
// 1. 先写清晰、正确的代码
// 2. 用 profiler（perf、Instruments、VTune 等）测量，找到真正的热点
// 3. 只针对热点、基于基准测试（如 Google Benchmark）优化，并验证收益
// 4. 保留可读版本作为对照
int compute(int x) { return x * 2; }   // 清晰即可，交给编译器 -O2 优化
```

流程:**先正确清晰 → 测量定位热点 → 针对性优化并用基准验证收益**。相信编译器的常规优化,不要用可读性换取想象中的性能。

**适用标准**：与版本无关(工程实践)。

**相关准则**：Per.1、Per.2、Per.3
