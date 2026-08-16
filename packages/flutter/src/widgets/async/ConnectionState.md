---
title: ConnectionState
slug: ConnectionState-enum
---

与某个异步计算连接的状态。

通常的状态流转如下：

1. [none]，可能带有一些初始数据。2. [waiting]，表示异步操作已经开始，此时数据通常为 null。3. [active]，数据非 null，且可能随时间变化。4. [done]，数据非 null。

另请参阅：

- [AsyncSnapshot]，在连接状态之上补充了从异步计算收到的信息。

## 枚举值

### none

当前未连接到任何异步计算。

例如，某个 [FutureBuilder.future] 为 null 的 [FutureBuilder]。

### waiting

已连接到某个异步计算，正在等待交互结果。

### active

已连接到一个活动中的异步计算。

例如，某个已返回至少一个值、但尚未结束的 [Stream]。

### done

已连接到一个已终止的异步计算。
