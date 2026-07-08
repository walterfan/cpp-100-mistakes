# 第 13 章 系统编程与 Linux I/O（平台相关）

[返回目录](README.md)

> **本章为 Linux 平台相关内容,并非可移植的标准 C++。** 本章代码依赖 `<sys/epoll.h>` 等 Linux 系统头文件与内核接口(`epoll` 需 Linux 2.6+)。之所以纳入本书,是因为 `epoll` 误用是 Linux 网络服务中极高频、极难查的 bug 来源。若你的代码需要跨平台,请使用抽象层(如 libevent、Boost.Asio)而非直接调用这些接口。

`epoll` 是 Linux 高性能 I/O 多路复用的核心。它的边缘触发模式、fd 生命周期、以及 `data.ptr` 的手工管理,都是踩坑重灾区。

---

### #103 epoll ET 模式未循环读到 `EAGAIN`

**现象 / 错误示例**

```cpp
#include <sys/epoll.h>
#include <unistd.h>
// 以边缘触发(EPOLLET)注册 fd
void on_readable(int fd) {
    char buf[4096];
    ssize_t n = read(fd, buf, sizeof(buf));   // 只读一次
    handle(buf, n);
    // 若内核缓冲区里还有更多数据，ET 模式下不会再次通知 →
    // 剩余数据「卡」在缓冲区，事件丢失 / 连接看起来「假死」
}
```

**为什么错**

**边缘触发(edge-triggered, `EPOLLET`)** 只在状态**发生变化**时通知一次。若一次 `read` 没把内核缓冲区读空,ET 不会再次触发该 fd 的可读事件,剩余数据将一直滞留,表现为请求处理不完整、连接饥饿或假死。

**正确做法**

```cpp
#include <sys/epoll.h>
#include <unistd.h>
#include <cerrno>
void on_readable(int fd) {
    char buf[4096];
    while (true) {
        ssize_t n = read(fd, buf, sizeof(buf));
        if (n > 0) {
            handle(buf, n);
        } else if (n == 0) {
            close_connection(fd);        // 对端关闭
            break;
        } else {  // n < 0
            if (errno == EAGAIN || errno == EWOULDBLOCK) break;  // 已读空，正常退出
            if (errno == EINTR) continue;                        // 被信号打断，重试
            handle_error(fd);
            break;
        }
    }
}
```

ET 模式下必须**循环读取直到 `read` 返回 `EAGAIN`/`EWOULDBLOCK`**(表示缓冲区已读空);写事件同理循环写到 `EAGAIN`。前提是 fd 设为非阻塞(`O_NONBLOCK`),否则循环会阻塞。水平触发(level-triggered)模式则无此要求,但需注意及时处理以免反复通知。

**适用标准**：C++11 及以上语法;**Linux 平台相关**(`<sys/epoll.h>`,epoll 需 Linux 2.6+,`EPOLLET`)。

**相关准则**：无(平台 API 使用)

---

### #104 `epoll_ctl` 与 `close(fd)` 的竞态

**现象 / 错误示例**

```cpp
#include <sys/epoll.h>
#include <unistd.h>
void drop_connection(int epfd, int fd) {
    close(fd);          // 先关闭 fd
    // 忘记（或来不及）从 epoll 删除；且 fd 号可能立即被新连接复用
    // 此后 epoll 仍关联着这个 fd 号，事件被投递到「错误的对象」
}
```

**为什么错**

`close(fd)` 会把该 fd 号释放回系统,可能**立即被新打开的 fd 复用**。若在 `close` 之前没有 `epoll_ctl(EPOLL_CTL_DEL)`,epoll 内部仍关联着这个 fd 号;当号被复用后,针对旧连接的事件会被错误地投递到新连接对象上,造成数据错乱、崩溃或安全问题。(注意:epoll 关联的是底层「文件描述」,`dup` 出的副本仍在时行为更复杂。)

**正确做法**

```cpp
#include <sys/epoll.h>
#include <unistd.h>
void drop_connection(int epfd, int fd) {
    epoll_ctl(epfd, EPOLL_CTL_DEL, fd, nullptr);   // 先从 epoll 注销
    close(fd);                                      // 再关闭 fd
}
```

**顺序至关重要:先 `EPOLL_CTL_DEL`,再 `close(fd)`。** 单线程下这样即可;多线程(一个线程 `epoll_wait`、另一个关 fd)还需额外同步,避免 `epoll_wait` 已返回旧 fd 的事件后、你才处理时 fd 已被复用——常见做法是用「关闭意图标记 + 由事件循环线程统一关闭」。

**适用标准**：C++11 及以上语法;**Linux 平台相关**(`<sys/epoll.h>`、`<unistd.h>`)。

**相关准则**：无(平台 API 使用)

---

### #105 `epoll_event.data.ptr` 悬垂

**现象 / 错误示例**

```cpp
#include <sys/epoll.h>
struct Conn { int fd; /* ... */ };

void add(int epfd, Conn* c) {
    epoll_event ev{};
    ev.events = EPOLLIN;
    ev.data.ptr = c;                       // 关联裸指针
    epoll_ctl(epfd, EPOLL_CTL_ADD, c->fd, &ev);
}
void loop(int epfd, epoll_event* events, int n) {
    for (int i = 0; i < n; ++i) {
        auto* c = static_cast<Conn*>(events[i].data.ptr);
        c->handle();       // 若这个 Conn 早已被 delete，则悬垂指针 → use-after-free
    }
}
```

**为什么错**

`epoll_event.data.ptr` 常用来关联「连接对象」的指针。但 epoll 只是原样保存这个裸指针,**不管理其生命周期**。若对象在事件到达前已被销毁(如连接在别处被关闭并 `delete`),事件循环拿到的就是**悬垂指针**,解引用是 use-after-free、未定义行为。这与 [#19](ch03-memory-raii.md#19-悬垂指针-use-after-free)、[#82](ch09-concurrency.md#82-逃逸的-lambda-按引用--this-捕获导致悬垂) 是同一类生命周期问题。

**正确做法**

```cpp
#include <sys/epoll.h>
#include <unordered_map>
#include <memory>

// 方式一：用「所有者容器」持有对象，data.ptr/data.fd 只作索引，
//         删除时保证「先 EPOLL_CTL_DEL 再销毁对象」（见 #104）
struct Reactor {
    int epfd;
    std::unordered_map<int, std::unique_ptr<Conn>> conns;   // fd -> 拥有的连接

    void remove(int fd) {
        epoll_ctl(epfd, EPOLL_CTL_DEL, fd, nullptr);   // 先注销事件
        conns.erase(fd);                                // 再销毁对象
    }
    void loop(epoll_event* events, int n) {
        for (int i = 0; i < n; ++i) {
            int fd = events[i].data.fd;                 // 用 fd 作索引，而非裸指针
            auto it = conns.find(fd);
            if (it != conns.end()) it->second->handle(); // 存活才处理
        }
    }
};
```

明确 `data.ptr` 指向对象的所有权与销毁时机:让一个「所有者容器」持有对象,`data`(存 fd 或索引)只做查找;销毁对象前**先 `EPOLL_CTL_DEL`**(见 [#104](#104-epoll_ctl-与-closefd-的竞态)),并在事件循环里查表确认对象仍存活后再访问。切勿把裸指针存进 `data.ptr` 后又在别处随意 `delete`。

**适用标准**：C++11 及以上语法;**Linux 平台相关**(`<sys/epoll.h>`)。

**相关准则**：无(平台 API 使用),生命周期原则参见 R.3、F.7
