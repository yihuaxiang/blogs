---
title: Linux Transparent Huge Pages：性能收益、碎片与排障边界
date: 2026-12-08 03:08:30
tags:
  - Linux
  - 性能
  - 内存
categories:
  - Linux
---

![Transparent Huge Pages 内存页示意](/images/linux-transparent-huge-pages/cover.jpeg)

Linux 默认以 4 KiB 页面管理虚拟内存。对需要扫描大块连续内存的服务来说，页表和 TLB（Translation Lookaside Buffer）会变成额外成本：同样大小的堆，页面越多，地址转换和缺页处理的元数据越多。Transparent Huge Pages（THP）允许内核在应用无需修改的情况下，把多个小页合并成更大的页，常见大小是 2 MiB。它可能减少 TLB miss，也可能因为整理内存和拆分大页带来延迟尖峰。理解它的工作边界，才能决定何时启用、限制或关闭。

<!-- more -->

## THP 到底改变了什么

普通页表要为 2 MiB 内存维护 512 个 4 KiB 页面项；如果使用 2 MiB huge page，只需更高层的一项映射。CPU 一次 TLB 命中可以覆盖更大的地址范围，顺序访问和大堆对象通常更容易受益。THP 与显式 HugeTLB 不同：应用不需要调用特殊 API，内核会在缺页分配或后台整理时尝试建立大页；失败时仍可回退到普通页。

THP 有两个关键模式：`always` 表示尽量为匿名内存分配大页，`madvise` 表示只有应用通过 `madvise(MADV_HUGEPAGE)` 表达意图时才尝试。生产环境更适合先从 `madvise` 开始，把收益范围限制在已验证的堆或缓存上。

![页表与 TLB 的覆盖范围](/images/linux-transparent-huge-pages/tuning.jpeg)

```bash
cat /sys/kernel/mm/transparent_hugepage/enabled
cat /sys/kernel/mm/transparent_hugepage/defrag
# 临时切换，重启后失效
sudo sh -c 'echo madvise > /sys/kernel/mm/transparent_hugepage/enabled'
```

`enabled` 控制是否使用 THP，`defrag` 控制分配大页时是否主动整理内存。`defrag=always` 可能在缺页路径同步等待，带来长尾；`defer` 或 `defer+madvise` 会把更多工作交给后台线程，通常更稳，但不保证每次都拿到大页。

## 性能收益要看访问模式

THP 最容易帮助的是生命周期较长、访问密集且地址空间较大的匿名内存，例如缓存、JVM 堆或科学计算缓冲区。收益来自三点：页表项数量下降、TLB 覆盖范围扩大、缺页次数减少。小对象随机访问、频繁 fork 的服务则未必受益。写时复制会让大页在 fork 后被拆分，复制成本和内存峰值可能反而上升。

不要只看平均吞吐。启用前后应固定负载，分别记录 p50、p99 延迟、RSS、缺页次数和 CPU 使用率。一个简单的实验流程是：预热服务，运行相同请求序列，清理缓存影响，再重复多轮。只要长尾改善不明显，就没有必要为了“理论上的 TLB 收益”承受更复杂的内存行为。

## 碎片与延迟尖峰怎么查

分配 2 MiB 连续物理页需要足够的可用块。内核可能在分配路径触发内存整理，表现为应用线程短暂停顿。先看 THP 实际命中情况，而不是只看配置：

```bash
grep -E 'AnonHugePages|AnonPages' /proc/meminfo
cat /proc/vmstat | grep -E 'thp|compact'
```

`AnonHugePages` 可以粗略观察匿名大页规模；`thp_fault_alloc`、`thp_collapse_alloc` 等计数能说明分配和 khugepaged 合并是否发生；`compact_stall` 增长则提示整理曾让分配路径等待。结合应用的延迟直方图和 `perf stat`，才能判断尖峰是否与整理相关。

![THP 排障指标与内存碎片](/images/linux-transparent-huge-pages/diagnose.jpeg)

## 一份可回滚的上线清单

| 步骤 | 关注点 |
| --- | --- |
| 基线 | 记录延迟分位数、RSS、缺页与 CPU |
| 小范围 | 先用 `madvise`，只覆盖明确的内存区域 |
| 观察 | 对比 `AnonHugePages`、`thp_*` 和 `compact_*` |
| 回滚 | 保留 sysfs 配置变更，能快速切回 `never` |

容器环境还要确认宿主机内核和 cgroup 的内存限制；大页并不会绕过 cgroup，反而可能让内存计量和回收更集中。遇到不可解释的长尾时，先将 `enabled` 切到 `madvise` 或 `never` 做对照实验，再决定是否通过应用级提示恢复。THP 是一种运行时策略，最终选择应由真实工作负载和可观测数据决定，而不是由发行版默认值决定。
