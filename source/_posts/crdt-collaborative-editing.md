---
title: 多端离线也能收敛：CRDT 协作编辑的原理、数据结构与工程边界
date: 2026-12-22 03:06:53
tags:
  - 分布式系统
  - 数据结构
  - 协作编辑
categories:
  - 工程实践
---

![两台设备通过数据流合并文档的示意图](/images/crdt-collaborative-editing/cover.jpeg)

两个人同时改一份文档，其中一人还断网了几分钟。等网络恢复，谁的修改都不能丢，最终所有副本还必须显示同样的内容。靠“最后写入者获胜”会把别人的段落整段覆盖；靠服务器排队又要求始终在线。CRDT（Conflict-free Replicated Data Type，无冲突复制数据类型）用可交换、可合并的数据结构，让每个副本独立接受修改，再在任意时刻合并出相同结果。

<!-- more -->

## 最终一致不是“随便合并”

CRDT 的目标是强最终一致（strong eventual consistency）：只要所有副本最终收到同一批更新，即使顺序不同、重复投递，状态也会收敛到同一个值。这要求合并操作满足三个性质：

- 交换律：`merge(a, b) = merge(b, a)`，先收到谁的更新都一样。
- 结合律：`merge(merge(a, b), c) = merge(a, merge(b, c))`，合并可以分批进行。
- 幂等：`merge(a, a) = a`，重复投递不会改变结果。

![两个节点图合并成一个收敛图的示意图](/images/crdt-collaborative-editing/merge-convergence.jpeg)

网络重试、消息去重失败、离线期间的回放，都会制造重复和乱序。幂等与交换律正好把这些“脏输入”吸收掉，因此 CRDT 常被用在离线优先的笔记、协同表格和多端同步中。

## 状态型与操作型

| 类型 | 传输内容 | 优点 | 代价 |
| --- | --- | --- | --- |
| 状态型 CRDT | 整个状态或增量状态 | 不依赖因果顺序，抗丢包 | 状态可能很大，需要压缩 |
| 操作型 CRDT | 具体操作（插入、删除） | 消息小，语义直观 | 要求因果交付，不能乱序 |

状态型把副本状态直接合并，简单但可能传输大量元数据；操作型只发操作，但接收端必须按因果顺序应用，否则“先删除再插入”会被解释错。很多系统实际采用混合方案：在线时传操作，重连时传状态快照。

## 常见结构与一个最小实现

最基础的是 G-Counter：每个副本只增加自己的计数，合并时逐项取最大值。PN-Counter 用两个 G-Counter 分别记录增减。LWW-Register 用时间戳加副本 ID 决定胜者，简单但会丢并发写。集合常用 OR-Set：每个元素带唯一标签，删除只移除自己见过的标签，避免“删掉别人刚加的同名元素”。

下面的 Python 片段展示状态型合并的核心：

```python
class GCounter:
    def __init__(self, replica_id):
        self.replica_id = replica_id
        self.counts = {}

    def increment(self, n=1):
        self.counts[self.replica_id] = self.counts.get(self.replica_id, 0) + n

    def merge(self, other):
        for replica, value in other.counts.items():
            self.counts[replica] = max(self.counts.get(replica, 0), value)

    def value(self):
        return sum(self.counts.values())
```

`merge` 对每个副本取 `max`，天然满足交换、结合与幂等；即使同一份状态被合并十次，结果也不变。

## 文本编辑为什么更难

计数器合并的是数字，文本合并的却是“位置”。如果 A 在开头插入一段，B 同时按旧下标在第五个字符处修改，直接套用下标就会错位。序列 CRDT 因此给每个字符分配稳定标识，并用偏序关系描述“谁在谁后面”。RGA、Logoot、Yjs 的 YATA 都属于这一类：插入操作携带左邻居标识，合并时依据标识而不是数组下标重建顺序。

![字符块从两侧插入并重新排序的示意图](/images/crdt-collaborative-editing/sequence-editing.jpeg)

代价是元数据：每个字符都可能带标识、时钟和墓碑（tombstone）。长期编辑的文档里，删除的内容仍要保留墓碑来维持顺序，状态会持续膨胀。工程上通常配合快照、垃圾回收和压缩编码，把“已稳定”的前缀折叠成新的基线。

## 落地时的边界

- 明确一致性目标：CRDT 保证收敛，不保证“符合用户意图”；语义冲突（两人改写同一句）仍需 UI 提示。
- 控制元数据增长：定期快照、墓碑清理、二进制编码，别把整篇文档的历史无限传下去。
- 处理权限与校验：收敛不等于可信，服务端仍要校验签名、权限和大小限制。
- 与 OT 的取舍：OT 依赖中心服务器做变换，历史包袱小；CRDT 更适合离线与多主，但状态更重。

如果你的场景是多端离线、弱网、点对点同步，CRDT 是值得的复杂度；如果只是单服务器上的实时表单，集中式的 OT 或简单的版本号冲突检测可能更省事。
