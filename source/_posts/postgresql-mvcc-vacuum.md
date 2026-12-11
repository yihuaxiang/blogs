---
title: PostgreSQL MVCC 与 VACUUM：看懂旧版本、膨胀和清理节奏
date: 2026-12-06 03:08:32
tags:
  - PostgreSQL
  - 数据库
  - 性能排障
categories:
  - 数据库
---

![PostgreSQL MVCC 与 VACUUM 示意图](/images/postgresql-mvcc-vacuum/cover.jpeg)

PostgreSQL 的更新并不是把一行数据原地改写。一次 `UPDATE` 会留下旧版本，再写入一个新版本；读事务根据自己的快照决定能看到哪一个版本。这个机制让读写可以并行，却也带来一个常见现象：业务表的逻辑行数没有明显增加，磁盘占用和索引却持续变大。理解 MVCC 的可见性，再配合 VACUUM 的指标，才能判断“变大”究竟是正常波动还是清理失效。

<!-- more -->

## 一行数据为什么会有多个版本

每个元组都带着事务相关的隐藏信息。事务开始时拿到快照，快照记录当前活跃事务范围。查询扫描到某个版本后，会根据创建它的事务是否已提交、删除它的事务是否对当前快照可见来做判断。因此，同一时刻的两个事务可能看到同一主键的不同内容。

![不同事务看到不同版本](/images/postgresql-mvcc-vacuum/mvcc-visibility.jpeg)

`UPDATE`、`DELETE` 产生的旧版本在逻辑上已经失效，但不能立刻回收：仍有较早的快照可能需要读取它。长事务、忘记提交的会话、长时间运行的逻辑复制槽，都会让“最老可见事务”停留很久，死元组便持续堆积。

## VACUUM 做了什么

VACUUM 主要完成三件事：标记死元组占用的空间可重用，维护可见性映射，并更新与清理相关的统计信息。普通 VACUUM 通常不会把表文件缩回操作系统，所以文件大小不下降并不等于清理失败；后续插入可以复用这些空洞。需要重写表并阻塞访问的 `VACUUM FULL` 才会显著回收文件空间，应当把它当作有计划的维护操作。

自动清理由 autovacuum 根据修改量触发。可以先看表级现状：

```sql
SELECT relname,
       n_live_tup,
       n_dead_tup,
       last_autovacuum,
       vacuum_count,
       autovacuum_count
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 20;
```

如果死元组很多但 `last_autovacuum` 很新，说明清理速度可能跟不上写入速度；如果很久没有执行，则应检查表参数、工作进程和资源限制。

## 用指标定位“清不掉”

| 现象 | 优先检查 | 常见处理 |
| --- | --- | --- |
| `n_dead_tup` 长期上升 | 长事务、锁等待 | 查 `pg_stat_activity`，结束异常会话 |
| VACUUM 频繁但膨胀仍大 | 写入速率、单次批量更新 | 拆小批次，降低每事务修改量 |
| 表文件很大但死元组不多 | 可复用空洞、索引膨胀 | 观察复用情况，评估重建索引 |
| 自动清理跟不上 | autovacuum 阈值和成本延迟 | 对热点表单独设置参数 |

可以用下面的查询找出长事务：

```sql
SELECT pid, usename, now() - xact_start AS age, state, query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
ORDER BY xact_start;
```

不要只盯着 `n_dead_tup` 的绝对值，还要结合表大小、修改频率和增长趋势。热点小表可能几分钟就需要清理，冷门大表则不必频繁触发。

## 调参与上线清单

对高写入表，可以降低 `autovacuum_vacuum_scale_factor`，让触发条件更多依赖固定阈值；同时给表设置合适的 `autovacuum_vacuum_cost_limit`，避免清理过于保守。调参前先确认磁盘、I/O 和 CPU 余量，避免把维护压力集中到业务高峰。

![VACUUM 监控与维护](/images/postgresql-mvcc-vacuum/vacuum-monitoring.jpeg)

上线前建议建立三条可观测性：记录长事务年龄，按表采集死元组与最后一次 VACUUM 时间，持续观察表和索引的增长斜率。发布包含大批量更新的功能时，采用小批次提交，并在低峰期验证清理是否追上。只有当业务确实需要归还文件空间时，才评估 `VACUUM FULL` 或在线索引重建等更重的操作。

MVCC 把并发读写变得自然，VACUUM 则负责把历史版本的成本收回来。把“版本可见性、最老快照、清理进度、空间复用”放在同一张观测表里，才能从“磁盘怎么又满了”的猜测，变成可验证的维护决策。
