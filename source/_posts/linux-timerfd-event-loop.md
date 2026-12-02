---
title: "Linux timerfd：把定时任务纳入 epoll 事件循环"
date: 2026-12-03 03:02:23
tags:
  - Linux
  - epoll
  - 系统编程
categories:
  - 工程实践
---

![timerfd 事件循环封面](/images/linux-timerfd-event-loop/cover.jpeg)

网络服务通常已经有一个 `epoll_wait` 循环：套接字可读时处理请求，写就绪时发送响应。如果超时、心跳、延迟任务另起线程或依赖信号，生命周期和并发路径就会分散。Linux `timerfd` 把定时器暴露成文件描述符，因此可以和网络 fd 使用同一套等待、唤醒和关闭逻辑。

<!-- more -->

## timerfd 的核心模型

`timerfd_create` 创建一个 fd，`timerfd_settime` 设置首次到期时间和周期。定时器到期后，内核不会把一个字节放进缓冲区，而是累计“发生了多少次到期”。对 fd 调用 `read` 会取出一个 8 字节无符号整数；如果周期内错过了多次唤醒，读到的值就大于 1。

创建时优先选择单调时钟，避免管理员改系统时间影响超时：

```c
int tfd = timerfd_create(CLOCK_MONOTONIC, TFD_NONBLOCK | TFD_CLOEXEC);
if (tfd == -1) die("timerfd_create");

struct itimerspec spec = {
    .it_interval = { .tv_sec = 5, .tv_nsec = 0 },
    .it_value    = { .tv_sec = 1, .tv_nsec = 0 },
};
timerfd_settime(tfd, 0, &spec, NULL);
```

`it_value` 是第一次到期时间，`it_interval` 是之后的周期；把后者设为零就是一次性定时器。使用 `TFD_CLOEXEC` 可以避免 fd 意外泄漏到 `exec` 出来的子进程，`TFD_NONBLOCK` 则让错误的读取路径不会卡住事件循环。

![timerfd 与 epoll 监听关系](/images/linux-timerfd-event-loop/epoll-timer.jpeg)

## 加入 epoll，统一唤醒路径

把 `timerfd` 注册为 `EPOLLIN`，事件循环只处理一种“可读”语义：

```c
struct epoll_event ev = { .events = EPOLLIN, .data.fd = tfd };
epoll_ctl(epfd, EPOLL_CTL_ADD, tfd, &ev);

for (;;) {
    int n = epoll_wait(epfd, events, MAX_EVENTS, -1);
    for (int i = 0; i < n; i++) {
        if (events[i].data.fd == tfd) {
            uint64_t expirations;
            ssize_t got = read(tfd, &expirations, sizeof expirations);
            if (got == sizeof expirations)
                run_periodic_job(expirations);
        }
    }
}
```

每次收到 `EPOLLIN` 都要读满 8 字节。只读一次后不清空计数，会让 fd 一直保持可读，造成忙循环。`read` 返回 `-1` 时要区分 `EAGAIN` 与真正的错误；非阻塞模式下，前者表示计数已经被其他路径取走。

## 一次性超时与取消

请求级超时可以为每个请求创建 timerfd，但大量短生命周期 fd 会增加管理成本。更常见的做法是维护一个小型定时器堆，只用一个 timerfd 指向堆顶，到期后批量取出已到期任务，再把下一次截止时间写回 timerfd。这样 fd 数量稳定，取消任务只需从堆中标记或删除节点。

一次性定时器可用 `timerfd_settime` 传入新的 `it_value`，传入全零结构即可停止它。关闭 fd 前应先从 epoll 删除，或确保事件处理不会继续访问已经释放的请求对象。定时器回调要设计成幂等操作，因为进程暂停、调度抖动或长时间阻塞后，一次读取可能代表多次到期。

![到期计数需要被读取并消费](/images/linux-timerfd-event-loop/expiration-count.jpeg)

## 工程检查清单

| 场景 | 建议 |
| --- | --- |
| 超时语义 | 使用 `CLOCK_MONOTONIC`，不要把墙上时间当持续时间 |
| 事件消费 | 每次 `EPOLLIN` 读取完整 `uint64_t` |
| 周期任务 | 根据到期次数决定补偿、合并还是丢弃 |
| 资源继承 | 创建时启用 `TFD_CLOEXEC`，统一关闭路径 |
| 长任务 | 回调只做短操作，重活投递到工作队列 |
| 取消 | 让取消与回调并发安全，避免使用已释放对象 |

`timerfd` 的价值不在于“更精确地睡眠”，而在于把时间也变成可观察、可取消、可测试的事件。网络连接、信号、子进程和定时任务可以由同一个 `epoll` 循环协调，服务的关闭、超时和故障处理因此更容易沿着一条生命周期路径完成。
