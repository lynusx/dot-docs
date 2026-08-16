---
title: StreamBuilder
slug: StreamBuilder-class
---

根据与某个 [Stream] 交互的最新快照来构建自身的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=MkKEWHfy99Y}

## 管理 stream

[stream] 必须在此前的某个时刻获取，例如在 [State.initState]、[State.didUpdateWidget] 或 [State.didChangeDependencies] 期间。在构造 [StreamBuilder] 时，不得在 [State.build] 或 [StatelessWidget.build] 方法调用期间创建它。如果 [stream] 与 [StreamBuilder] 同时创建，那么每次 [StreamBuilder] 的父级重建时，该异步任务都会被重新启动。

一般准则是：假设每个 `build` 方法都可能在每一帧被调用，并把被省略的调用视为一种优化。

## 时序

组件重建由每次交互触发（通过 [State.setState] 调度），但在其他方面与 stream 的时序是解耦的。[builder] 何时被调用由 Flutter 管线决定，因此它收到的快照序列只是与该 stream 交互过程中、依赖具体时序的一个子序列。

例如，当与一个产生整数 0 到 9 的 stream 交互时，[builder] 可能会被调用并收到以下快照的任意一个有序子序列，只要该子序列包含最后一个快照（即 ConnectionState.done 那个）：

- `AsyncSnapshot<int>.withData(ConnectionState.waiting, null)`
- `AsyncSnapshot<int>.withData(ConnectionState.active, 0)`
- `AsyncSnapshot<int>.withData(ConnectionState.active, 1)`
- ...
- `AsyncSnapshot<int>.withData(ConnectionState.active, 9)`
- `AsyncSnapshot<int>.withData(ConnectionState.done, 9)`

[builder] 的实际调用序列取决于该 stream 产生事件的时机与 Flutter 管线构建节奏之间的相对关系。

在事件生成期间将 [StreamBuilder] 的配置改为另一个 stream，会引入如下形式的快照对：

- `AsyncSnapshot<int>.withData(ConnectionState.none, 5)`
- `AsyncSnapshot<int>.withData(ConnectionState.waiting, 5)`

只有当新 stream 非 null 时才会产生后者，只有当旧 stream 非 null 时才会产生前者。

该 stream 可能产生错误，从而得到如下形式的快照：

- `AsyncSnapshot<int>.withError(ConnectionState.active, 'some error', someStackTrace)`

产生的快照中的 data 和 error 字段，只有在状态为 `ConnectionState.active` 时才会改变。

可以通过指定 [initialData] 来控制初始快照的数据。应使用该方式来确保第一帧就带有预期的值，因为该 builder 总是会在 stream 监听器有机会被处理之前被调用。

{@tool dartpad}
本示例展示一个 [StreamBuilder]，它监听一个不断发出拍卖出价的 Stream。每当 StreamBuilder 从该 Stream 收到一个出价，就会在图标下方显示该出价的价格。如果该 Stream 发出错误，则会在错误图标下方显示该错误。当该 Stream 结束发出出价时，会显示最终价格。

** See code in examples/api/lib/widgets/async/stream_builder.0.dart **
{@end-tool}

另请参阅：

- [ValueListenableBuilder]，包裹的是 [ValueListenable] 而非 [Stream]。
- [StreamBuilderBase]，支持基于横跨该 stream 全部交互过程的计算来构建组件。

## 构造函数

### new

```dart
const StreamBuilder({
  Key? key,
  T? initialData,
  required Stream<T>? stream,
  required AsyncWidgetBuilder<T> builder,
})
```

创建一个新的 [StreamBuilder]，它根据与指定 [stream] 交互的最新快照来构建自身，构建策略由 [builder] 给出。

[initialData] 用于创建初始快照。

## 实例属性

### builder

该 builder 当前使用的构建策略。

该 builder 必须只返回一个组件，且不应有任何副作用，因为它可能会被多次调用。

### initialData

用于创建初始快照的数据。

提供该值（通常是在创建 [Stream] 时以某种同步方式获取的）可确保第一帧就能显示有用的数据。否则，无论该 stream 上是否已有可用的值，第一帧都会以 null 值构建：因为 stream 是异步的，在初始构建之前无法获取到来自该 stream 的任何事件。
