---
title: Redis ZSET 排行榜别只写 ZREVRANGE：分数设计、同分排序与分页边界
date: 2026-12-25 03:06:25
tags:
  - Redis
  - 数据结构
  - 后端
  - 性能
categories:
  - 工程实践
---

![Redis ZSET 排行榜](/images/redis-zset-leaderboard/cover.jpeg)

排行榜看起来只是把分数丢进 Redis 再按倒序取前 N 名，但真正上线后，问题通常出在细处：浮点分数失真、同分顺序漂移、翻页时重复或漏人、重试把加分算两次。Redis 的有序集合（Sorted Set，简称 ZSET）是这类场景的合适工具，前提是把排序规则和写入语义先定义清楚。

<!-- more -->

## 先确定谁是真值

ZSET 适合做排行榜索引，不适合单独充当账本。用户积分、订单额、赛事成绩应先在数据库或事件流中确定，再把可重建的投影写入 ZSET。这样缓存丢失、实例切换，或结算后发现规则写错，都能按同一份真值重算。key 按周期切分，例如 `leaderboard:daily:2026-12-25`，并在首次写入时设置过期时间；让日榜在数天后自然淘汰，比凌晨全量扫描后逐个删除安全得多。

## 分数不是普通的数字

ZSET 的 score 是双精度浮点数，完全相同的整数比较安全，最多精确到 2^53（约 9×10^15）。金额和积分不要直接写 `0.1`、`1.3` 这类小数，先按业务最小单位变成整数，再写入：

| 数据 | 不推荐 | 推荐 |
| --- | --- | --- |
| 金额 | `12.34` | 以分为单位：`1234` |
| 百分比 | `0.875` | 先统一量纲或放大为整数 |
| 复合排序 | 小数拼接 | 整数放大或独立编码 |

同分时，ZSET 按 member 的字典序排序；`ZREVRANGE` 会把整个顺序反过来，所以 member 的字典序也变成倒序。member 建议使用不可变且唯一的业务 ID，不要放昵称或可变状态。如果业务要求“同分时先达成的人靠前”，单靠分数无法表达，可以把时间压进分数：

```txt
score = points * 100000 + (99999 - elapsedSeconds)
```

`elapsedSeconds` 是周期开始到当前时刻的秒数，位于 0 到 86399 之间；越早达成，附加项越大。上线前必须校验 `最大积分 × 100000 < 2^53`，否则低位的次序会被浮点精度吞掉。若不要求严格先后，保留原始分数并在展示层计算并列名次也很合理；但要注意 `ZREVRANK` 返回的是位置名次，不会自动把同分者算成同一名。

![分数写入与排序流水线](/images/redis-zset-leaderboard/score-pipeline.jpeg)

## 更新要幂等，翻页要有游标

`ZINCRBY` 是原子的，却不幂等：请求超时后重试一次，分数就可能加两遍。更稳妥的写法是把最终分数和单调递增的版本号一起写入，用 Lua 在 Redis 内原子比较版本，拒绝迟到的旧写入：

```lua
-- KEYS[1] 排行榜 ZSET，KEYS[2] 版本 Hash
-- ARGV[1] member，ARGV[2] score，ARGV[3] version
local old = tonumber(redis.call('HGET', KEYS[2], ARGV[1]) or '-1')
if tonumber(ARGV[3]) > old then
  redis.call('ZADD', KEYS[1], ARGV[2], ARGV[1])
  redis.call('HSET', KEYS[2], ARGV[1], ARGV[3])
  return 1
end
return 0
```

版本 Hash 要与榜单 key 设置相同的过期时间，否则 key 淘汰后版本仍会残留。翻页也不要依赖大偏移的 `ZREVRANGE key 0 19`。榜单在实时变化，插入或超车会让下一页出现重复或漏项，偏移越大也要跳过越多元素。若复合分数已经保证唯一，可以用上一页最后一名的分数作为游标，严格取更小的分数：

```txt
ZREVRANGEBYSCORE leaderboard:daily:2026-12-25 +inf -inf WITHSCORES LIMIT 0 20
ZREVRANGEBYSCORE leaderboard:daily:2026-12-25 (172800 -inf WITHSCORES LIMIT 0 20
```

如果允许同分，`(score` 会跳过该分数剩余成员；此时要么接受同一分数整组返回，要么把唯一次序编码进分数。展示绝对名次时再用 `ZREVRANK` 查询，不要用“页码乘每页条数加下标”估算。

![分页游标与定时结算](/images/redis-zset-leaderboard/pagination-settlement.jpeg)

## 结算、合并与容量边界

日榜结算应在周期结束后由幂等任务把 Top N 写入数据库，并保留周期标识，重复执行只覆盖同一份结果。周榜或月榜可以用 `ZUNIONSTORE` 合并多个周期，并配置 `WEIGHTS` 和 `AGGREGATE SUM|MAX|MIN`；目标 key 会被整键覆盖，稳妥做法是先写入临时 key，再原子 `RENAME` 到正式名称。合并前给源榜设置明确生命周期，避免旧周期永久占用内存。

ZSET 的写入、按分数取范围和排名查询都是 O(log N)，返回 Top K 是 O(log N + K)，按偏移翻页的成本会随偏移增长。单个 ZSET 太大时，可以按租户或时间片拆分，但要提前想清楚“全局榜”是否需要汇总以及汇总频率。监控上至少关注成员数、内存占用和慢查询，不要在生产环境用 `KEYS` 扫描。把 Redis 当可重建的排序索引，把规则、版本和游标写清楚，排行榜才会既快又经得起重试与故障。
