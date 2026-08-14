---
title: AggregatedTimings
slug: AggregatedTimings-class
---

为 [FlutterTimeline] 收集的计时数据提供聚合结果。

## 构造函数

### new

```dart
AggregatedTimings(List<TimedBlock> timedBlocks)
```

为给定的计时代码块创建聚合计时数据。

## 实例属性

### aggregatedBlocks

自上次重置到 [FlutterTimeline.debugCollect] 期间收集到的聚合计时代码块。

不能保证会报告所有代码块，此处只列出自上次重置以来实际执行过的代码块。若需优雅处理缺失的代码块，请使用 [getAggregated]。

### timedBlocks

自上次重置到 [FlutterTimeline.debugCollect] 期间收集到的所有计时代码块。

## 实例方法

### getAggregated

```dart
AggregatedTimedBlock getAggregated(String name)
```

返回指定名称代码块的聚合数据。

如果该代码块自上次重置以来从未执行过，则返回一个时长和计数均为零的聚合结果。
