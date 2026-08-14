---
title: FlutterTimeline
slug: FlutterTimeline-class
---

测量代码块的运行耗时。

此类可作为 [Timeline] 的直接替代品，因为它提供了与 [Timeline] 签名兼容的方法，并且开销极小。

提供 [debugReset] 和 [debugCollect] 方法，便于在面向帧的环境中使用——在这种环境下，收集到的指标可以归属到某一帧，再聚合为帧级统计数据，例如帧平均值。

会将测量结果转发给 [Timeline]，因此这些数据会出现在 Flutter DevTools 中。

## 静态属性

### debugCollectionEnabled

no setter
是否正在收集代码块计时数据，并可通过 [debugCollect] 方法获取。

在发布模式下始终为 `false`。

### debugCollectionEnabled

启用指标收集。

指标收集只能在非发布模式下启用。在 profile 模式下最为有用，因为该模式下的应用性能能够代表已部署应用的实际表现。

禁用时，会调用 [debugReset] 重置已收集的数据。

如果在发布模式下调用，将抛出 [StateError]。

### now

no setter
时间线所使用的时钟给出的当前时间戳，单位为微秒。

在 Dart VM 上运行时，使用与嵌入 API 的 `Dart_TimelineGetMicros` 相同的单调时钟。

在 web 上运行时，使用 `window.performance.now`。

这是 [Timeline.now] 的直接替代品。

## 静态方法

### debugCollect

```dart
AggregatedTimings debugCollect()
```

返回自 [debugCollectionEnabled] 被设为 `true`、或自上一次 [debugCollect]、或自上一次 [debugReset]（以最晚发生者为准）以来收集到的计时数据。

会重置已收集的计时数据。

此方法仅用于非发布模式，通常用于计时结果与发布模式相近的 profile 模式。

### debugReset

```dart
void debugReset()
```

清空所有此前收集的计时数据。

可使用此方法将指标限定在某一帧、某个指针事件或任何其他事件的范围内：在事件开始时调用 [debugReset]，在事件结束时调用 [debugCollect]。

此方法仅用于非发布模式。

### finishSync

```dart
void finishSync()
```

结束此前已开始的最后一个同步操作。

这是 [Timeline.finishSync] 的直接替代品。

### instantSync

```dart
void instantSync(String name, {Map<String, Object?>? arguments})
```

发出一个瞬时事件。

这是 [Timeline.instantSync] 的直接替代品。

### startSync

```dart
void startSync(
  String name, {
  Map<String, Object?>? arguments,
  Flow? flow,
})
```

开始一个标记为 `name` 的同步操作。

可以选择性地传入一个 `arguments` 参数映射。此切片也可以选择性地与一个 [Flow] 事件关联。在返回事件队列之前，必须调用 [finishSync] 来结束此操作。

这是 [Timeline.startSync] 的直接替代品。

### timeSync

```dart
T timeSync(
  String name,
  TimelineSyncFunction<T> function, {
  Map<String, Object?>? arguments,
  Flow? flow,
})
```

用于为同步函数 `function` 计时的工具方法。

内部会在调用 [startSync] 和 [finishSync] 之间调用 `function`。

这是 [Timeline.timeSync] 的直接替代品。
