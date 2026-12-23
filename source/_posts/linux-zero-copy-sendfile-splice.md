---
title: 零拷贝不是零成本：sendfile、splice 与内核数据路径边界
date: 2026-12-24 03:07:44
tags:
  - Linux
  - I/O
  - 性能优化
  - 系统编程
categories:
  - 系统编程
---

![零拷贝数据路径示意](/images/linux-zero-copy-sendfile-splice/cover.jpeg)

文件下载、日志转发和静态资源服务常被建议使用“零拷贝”。但零拷贝并不表示数据从磁盘到网卡完全没有复制，而是尽量减少 CPU 在用户态与内核态之间的搬运。只有先看清普通读写复制了哪几段，才能判断该用 `sendfile`、`splice`，还是继续使用用户态缓冲。

<!-- more -->

## 普通 read/write 复制了什么

![普通读写与内核直连路径对比](/images/linux-zero-copy-sendfile-splice/copy-paths.jpeg)

以“读文件再写到 socket”为例，冷缓存下通常有四段数据移动：

1. 磁盘通过 DMA 把数据写入页缓存。
2. `read()` 把页缓存中的内容复制到用户缓冲区。
3. `write()` 把用户缓冲区的内容复制到 socket 发送缓冲区。
4. 网卡通过 DMA 从 socket 缓冲区取走数据并发送。

这里真正多余的是第 2、3 步的 CPU 复制。若页缓存已经命中，磁盘 DMA 可以省去，但两次用户态与内核态之间的复制仍然存在。系统调用本身还会带来特权级切换和参数检查，因此把大文件切成小块频繁 `read/write`，开销会更明显。

## sendfile：让文件内容留在内核

`sendfile()` 的典型调用如下：

```c
#include <sys/stat.h>
#include <sys/sendfile.h>

struct stat st;
fstat(file_fd, &st);

off_t off = 0;
while (off < st.st_size) {
    ssize_t n = sendfile(sockfd, file_fd, &off, st.st_size - off);
    if (n < 0) {
        if (errno == EINTR) continue;
        /* EAGAIN 时先等待 socket 可写，再重试 */
        break;
    }
    if (n == 0) break;
}
```

`in_fd` 指向普通文件，`out_fd` 通常是 socket。内核会把页缓存中的页面引用挂到 socket 发送队列，数据不再经过用户缓冲区；在网卡支持 scatter-gather 等能力时，网卡可以直接从这些页面读取并 DMA 发送。省掉的是 CPU 复制，不是存储 I/O 和网络发送本身。

边界也要看清楚：`sendfile` 只负责文件内容，HTTP 响应头、分块编码和 trailer 仍需额外发送；如果 TLS 在用户态终结，密文必须由用户态生成，普通 `sendfile` 无法直接套上这层加密，除非采用 kTLS 等内核卸载方案。此外，它依赖页缓存，文件被反复读取时可能挤占内存；协议解析、压缩和内容改写同样需要把数据取回用户态。

## splice：用管道做内核中转

![splice 用有界管道转接页块](/images/linux-zero-copy-sendfile-splice/splice-pipe.jpeg)

需要把多个来源拼接成一个响应时，`splice()` 更灵活。它要求一端是管道，以“文件 → 管道 → socket”的方式移动数据：

```c
int p[2];
pipe(p);

off_t off = 0;
while (off < file_size) {
    ssize_t moved = splice(file_fd, &off, p[1], NULL, 65536, 0);
    if (moved <= 0) break;

    ssize_t sent = 0;
    while (sent < moved) {
        ssize_t n = splice(p[0], NULL, sockfd, NULL, moved - sent, 0);
        if (n < 0) {
            if (errno == EINTR) continue;
            break;
        }
        sent += n;
    }
}
```

`pipe()` 在内核中充当有界中转站，常见默认容量只有几十 KiB。这个限制不是缺陷：管道写满后写端会阻塞或返回 `EAGAIN`，把下游 socket 的背压自然传回上游。使用 `splice` 时必须正确处理部分写入、非阻塞模式与循环退出条件；它也不会替你完成 TLS、压缩或校验和计算，相关逻辑仍可能需要把数据送入用户态。

## 该选哪条路径

| 场景 | 更合适的选择 | 主要代价或边界 |
| --- | --- | --- |
| 小文件、需要业务处理 | `read` + `write` | CPU 复制多，但控制最直接 |
| 大文件直出到 TCP | `sendfile` | 依赖页缓存，协议头与用户态 TLS 要另处理 |
| 多段内容拼接后发送 | `splice` | 需要管理管道、背压与部分读写 |
| 本机文件到文件 | `copy_file_range` | 受文件系统支持影响，可能回退为普通复制 |

落地前不要只看“少了几次拷贝”的示意图，而要用真实请求大小、缓存命中率、TLS 终结位置和并发连接数做基准测试。关注 CPU 利用率、系统调用次数、页缓存占用以及 P99 延迟，才能判断零拷贝是否真的把瓶颈往后推了一步。
