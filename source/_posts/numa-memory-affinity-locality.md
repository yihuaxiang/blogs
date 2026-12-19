---
title: NUMA 内存局部性：内存明明够用，跨节点访问为什么还是慢
date: 2026-12-20 03:05:06
tags:
  - Linux
  - 性能优化
  - 体系结构
categories:
  - 工程实践
---

![双路 CPU 与本地、远端内存访问示意图](/images/numa-memory-affinity-locality/cover.jpeg)

双路服务器上经常出现这种怪现象：`free` 显示内存充足，CPU 也没跑满，但延迟就是降不下来。原因往往不在“内存够不够”，而在“内存离谁更近”。NUMA（非统一内存访问）把 CPU 和内存分成多个节点，本地访问快，跨节点访问慢。如果线程和页面落在不同节点，性能会悄悄打折。

<!-- more -->

## 1. 先看清拓扑：CPU 与内存是成对的

在 NUMA 机器上，每个节点都有自己的 CPU 和本地内存。节点间的访问距离并不相同，可以用 `numactl` 和 sysfs 查看：

```bash
numactl --hardware
cat /sys/devices/system/node/node0/distance
```

典型输出里 `node 0` 与 `node 1` 的本地距离是 10，跨节点是 21。这个数字不是纳秒，而是相对代价：跨节点要经过 CPU 间互联链路，延迟更高，带宽也更紧张。所以优化的目标不是“消灭远端访问”，而是让热点数据尽量留在本地。

## 2. 页落在哪个节点，取决于谁先写

Linux 默认采用首次触碰（first-touch）策略：`malloc` 只保留虚拟地址，真正的物理页在第一次写入触发缺页时才分配，并落在当前 CPU 所属的节点。

```c
/* 串行初始化：所有页都落在执行这段代码的节点 */
for (size_t i = 0; i < n; i++) buf[i] = 0;

/* 并行初始化：让每个线程先写自己负责的页 */
#pragma omp parallel for
for (size_t i = 0; i < n; i++) buf[i] = 0;
```

如果主线程在 node 0 上把整个缓冲区清零，随后 node 1 上的工作线程再去读写，这些页就全成了远端内存。初始化阶段少写一句并行，运行阶段可能多出大量跨节点流量。

![首次触碰决定页面落在哪个内存节点](/images/numa-memory-affinity-locality/first-touch.jpeg)

## 3. 绑定策略：绑核、绑内存与交错

确认拓扑后，可以用 `numactl` 把进程的 CPU 和内存策略对齐：

```bash
# 进程只跑在 node 0，并且只从 node 0 分配内存
numactl --cpunodebind=0 --membind=0 ./service

# 多线程共享的大缓冲区：跨节点交错，避免单节点带宽成为瓶颈
numactl --interleave=all ./service
```

进程内部也可以调用 `set_mempolicy` 或 `mbind`：

```c
unsigned long mask = 1UL << node;
/* 把已映射区域绑定到指定节点；地址和长度需按页对齐 */
mbind(addr, len, MPOL_BIND, &mask, sizeof(mask) * 8, MPOL_MF_MOVE);
/* 设置后续分配策略 */
set_mempolicy(MPOL_BIND, &mask, sizeof(mask) * 8);
```

不同策略适合不同负载，不要一律绑死：

| 策略 | 适用场景 | 注意点 |
| --- | --- | --- |
| `MPOL_BIND` | 延迟敏感、数据归属明确的进程 | 本地节点内存不足时会分配失败或触发回收 |
| `MPOL_PREFERRED` | 希望本地优先但允许回退 | 回退后仍可能访问远端内存 |
| `MPOL_INTERLEAVE` | 多线程共享大缓冲区、带宽型负载 | 单线程的局部性会变差 |
| 不绑定 | 通用服务、访问模式不可预测 | 依赖调度器和内核 NUMA balancing |

![线程绑定到核心并与本地内存建立近端连接](/images/numa-memory-affinity-locality/affinity.jpeg)

## 4. 排障：先看证据，再调策略

排查时先看页面实际分布和访问计数，而不是凭感觉加 `numactl`：

```bash
numastat -m
numastat -p "$(pgrep -f service)"
grep -E 'N0=|N1=' "/proc/$(pgrep -f service)/numa_maps" | head
sysctl kernel.numa_balancing
```

`numastat` 中 `local_node` 与 `other_node` 能看出访问落在本地还是远端；`numa_miss`、`numa_foreign` 则提示分配时的节点错配。`/proc/<pid>/numa_maps` 会列出每个映射的策略和各节点页数。容器场景还要检查 `cpuset.cpus` 与 `cpuset.mems`，只放开了 CPU 而没放开对应内存节点，绑定同样不会生效。

内核的自动 NUMA balancing 会尝试迁移页面，但它是启发式的，有额外开销，不能替代正确的首次触碰和亲和性设计。延迟敏感服务可以在压测后评估是否关闭它。

## 5. 落地清单

- 先用 `numactl --hardware` 或 `lstopo` 确认节点、CPU、内存和距离。
- 大块内存尽量并行初始化，保证首次触碰发生在使用它的节点。
- 延迟敏感进程采用“绑核 + 绑内存”，共享大缓冲区考虑交错策略。
- 绑定前预留内存余量，避免本地节点耗尽后 OOM 或性能骤降。
- 用 `numastat`、`numa_maps` 验证分布，在真实负载下比较长尾延迟。
- 容器环境同时核对 `cpuset.cpus` 和 `cpuset.mems`。

NUMA 优化不是“绑一下就会快”，而是让页面分配、线程调度和实际访问三者的位置对齐。对齐之后，内存才真正算“够用且够近”。
