---
title: AggregatedTimings
slug: AggregatedTimings-class
---

Provides aggregated results for timings collected by [FlutterTimeline].

## 构造函数

### new

```dart
AggregatedTimings(List<TimedBlock> timedBlocks)
```

Creates aggregated timings for the provided timed blocks.

## 实例属性

### aggregatedBlocks
Aggregated timed blocks collected between the last reset and [FlutterTimeline.debugCollect].

Does not guarantee that all code blocks will be reported. Only those that executed since the last reset are listed here. Use [getAggregated] for graceful handling of missing code blocks.

### timedBlocks
All timed blocks collected between the last reset and [FlutterTimeline.debugCollect].

## 实例方法

### getAggregated

```dart
AggregatedTimedBlock getAggregated(String name)
```

Returns aggregated numbers for a named block of code.

If the block in question never executed since the last reset, returns an aggregation with zero duration and count.

