---
title: Git Commit-Graph：让大型仓库的历史查询更快
date: 2026-12-01 03:01:50
tags:
  - Git
  - 性能
  - 工程实践
categories:
  - 工程实践
---

![Git 提交图索引示意](/images/git-commit-graph/cover.jpeg)

当仓库积累多年提交后，`log`、分支合并基础判断和提交祖先查询会逐渐变慢。问题往往不在磁盘，而在 Git 每次都要从对象中重新遍历历史。Commit-Graph 把提交之间的父子关系编成专用索引，让这些查询可以直接跳到图上的节点。

<!-- more -->

## Commit-Graph 解决什么问题

Git 提交对象本身包含父提交哈希。没有额外索引时，Git 为判断“提交 A 是否是提交 B 的祖先”，需要反复读取对象并走父链；分支很多、历史很深时，访问次数会迅速增加。Commit-Graph 文件保存提交拓扑信息和生成数（generation number），查询可以优先比较代数，再读取少量必要节点。

![提交图索引与分支关系](/images/git-commit-graph/commit-graph.jpeg)

## 手动生成与验证

在仓库根目录执行：

```bash
git commit-graph write --reachable --changed-paths
git commit-graph verify
```

`--reachable` 会收集当前可达引用中的提交；`--changed-paths` 写入路径变更信息，帮助 Git 加速“某个文件在哪些提交中变化过”一类查询。验证命令会检查图中提交的拓扑关系和数据完整性。

可以用下面的命令确认仓库是否启用了图读取：

```bash
git config --get core.commitGraph
git rev-parse --git-path objects/info/commit-graph
git count-objects -v
```

## Bloom 过滤器的边界

路径变更过滤器常被称为 Bloom 过滤器。它能快速判断某个提交大概率没有触碰目标路径，从而跳过大量无关提交；“可能命中”时 Git 仍会回到真实对象验证，所以它允许假阳性，不会把真实结果过滤掉。

```bash
time git log -- path/to/service
time git merge-base --is-ancestor OLD HEAD
```

![仓库维护与索引整理](/images/git-commit-graph/maintenance.jpeg)

## 放进自动维护流程

可以把维护分成三个层次：开发机在空闲时增量写入；CI 在生成浅克隆或缓存仓库后执行一次验证；镜像仓库定期重写并清理过期层。不要把 Commit-Graph 当作备份，它只是一份可重建的索引。

| 场景 | 建议 | 关注点 |
| --- | --- | --- |
| 普通开发机 | `--split` 增量写入 | 避免频繁全量重写 |
| 大型 CI 缓存 | 写入后 `verify` | 缓存失效时可重建 |
| 仓库维护窗口 | 合并或替换链 | 控制层数与磁盘占用 |

最后，用真实仓库的命令耗时验证收益，并记录 Git 版本、提交数量和缓存状态。索引的价值不在于“文件存在”，而在于历史查询的等待时间确实下降。
