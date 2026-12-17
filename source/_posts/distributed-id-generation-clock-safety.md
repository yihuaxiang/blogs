---
title: 分布式 ID 别只追求唯一：Snowflake、时间回拨与单调性边界
date: 2026-12-18 03:05:12
tags:
  - 分布式系统
  - 唯一ID
  - 时钟
  - 数据库
categories:
  - 工程实践
---

![服务器生成有序 ID 令牌并流入数据库](/images/distributed-id-generation-clock-safety/cover.jpeg)

订单号、消息 ID、分片键都需要唯一标识。但“不重复”只是最低要求：如果新 ID 比旧 ID 还小，游标分页会漏数据，B+ 树索引也会被迫随机写入。分布式 ID 的设计，本质上是在唯一性、趋势有序、时钟可靠性和运维复杂度之间做取舍。

<!-- more -->

## 唯一之外还要什么

唯一性只保证两条记录不撞号。工程上通常还关心三件事：**单调递增**让 `WHERE id > ?` 的游标翻页和增量同步成立；**趋势有序**让新记录集中写入索引尾部，减少页分裂；**不可枚举**则用于对外暴露的订单号，避免被竞争对手从编号推算日单量。

| 方案 | 大小 | 趋势有序 | 唯一性依赖 | 主要风险 |
| --- | --- | --- | --- | --- |
| UUIDv4 | 128 bit | 否 | 随机数质量 | 随机索引写、占用空间大 |
| 时间前缀加随机位 | 128 bit | 毫秒内近似有序 | 随机位 | 同毫秒仍可能乱序 |
| Snowflake 类 | 64 bit | 单机严格有序 | 时间、机器号、序列号 | 时钟回拨、机器号冲突 |
| 数据库序列 | 64 bit | 是 | 数据库 | 单点瓶颈、跨库合并难 |

## Snowflake：把时间放进 64 位

![Snowflake 位布局：时间戳、机器号与序列号](/images/distributed-id-generation-clock-safety/snowflake-layout.jpeg)

经典布局是 1 位符号位、41 位毫秒时间戳、10 位机器号、12 位序列号。41 位毫秒约可用 69 年，12 位序列让单机每毫秒最多发 4096 个 ID。位宽不必照抄：机器少而写入高，可以少留机器位、多留序列位；上线前先按峰值 QPS 算出每毫秒需要多少序列。

```python
import threading
import time

EPOCH_MS = 1704067200000  # 2024-01-01T00:00:00Z

class Snowflake:
    def __init__(self, worker_id: int, epoch_ms: int = EPOCH_MS):
        if not 0 <= worker_id < 1024:
            raise ValueError("worker_id 需要落在 0..1023")
        self.worker_id = worker_id
        self.epoch_ms = epoch_ms
        self._lock = threading.Lock()
        self._last_ms = -1
        self._sequence = 0

    def _now_ms(self) -> int:
        return time.time_ns() // 1_000_000

    def next_id(self) -> int:
        with self._lock:
            now = self._now_ms()
            if now < self._last_ms:
                raise RuntimeError(f"时钟回拨 {self._last_ms - now} ms")
            if now == self._last_ms:
                self._sequence = (self._sequence + 1) & 0xFFF
                if self._sequence == 0:
                    now = self._wait_next_ms(self._last_ms)
            else:
                self._sequence = 0
            self._last_ms = now
            return ((now - self.epoch_ms) << 22) | (self.worker_id << 12) | self._sequence

    def _wait_next_ms(self, last_ms: int) -> int:
        while True:
            now = self._now_ms()
            if now > last_ms:
                return now
            time.sleep(0.0005)
```

这里用 `time.time_ns() // 1_000_000` 取整毫秒，而不是浮点 `time.time()`，避免小数舍入导致同毫秒被算成两个值。`monotonic()` 虽然不会回拨，但它没有“墙上时间”含义，不能拿来替代时间戳。加锁保证了同一实例内 `next_id()` 的原子性；即使如此，单调性也只覆盖单个发号器，跨机器只能做到趋势有序。

## 时间回拨：最容易被忽略的故障

NTP 校时、虚拟机暂停后恢复、容器迁移到时钟偏慢的宿主机，都可能让系统时钟向后跳。时钟回拨时如果继续发号，就可能产生比已发出 ID 更小甚至重复的值。

![时钟回拨时暂停发号，令牌在屏障前排队](/images/distributed-id-generation-clock-safety/clock-rollback.jpeg)

可以按回拨幅度分级处理：几毫秒内的小幅回拨，等待时钟追平后继续；大幅回拨则拒绝发号并告警，由上层切换备用实例或新 epoch。不要静默“借用未来时间”或直接复用上次序列号——那会把更严重的撞号问题推迟到写入数据库时才暴露。

## 机器号冲突与对外暴露

机器号重复和时钟回拨一样致命。给实例手动配置 `worker_id` 在自动扩缩容下很脆弱；更稳的做法是从数据库、etcd 一类协调服务租用带 TTL 的机器号，并配合租约版本，避免旧实例暂停后恢复仍用同一号。用主机名或 PID 哈希也不可靠：重启、扩容都可能撞车。

此外，连续 ID 会泄露业务量级和创建顺序。对外编号若不需要排序，最好另外生成随机或不可逆的公开编号。64 位 Snowflake ID 超过 JavaScript 安全整数范围（2^53），经 JSON 返回给前端时应序列化为字符串，否则低位的序列号会被静默改写。

## 上线前检查清单

- 按峰值 QPS 验证单机序列容量，确认每毫秒不会耗尽 12 位序列；
- 注入时钟回拨测试，确认代码走等待或拒绝分支，而不是继续发号；
- 监控机器号租约与重复告警，禁止两个运行实例共用同一 `worker_id`；
- 对数据库写入压测，确认趋势有序确实减少了随机索引写；
- 记住唯一 ID 不等于幂等：消息重试仍可能在业务层生成两条订单，幂等键要单独设计。
