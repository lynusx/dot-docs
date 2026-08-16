---
title: FutureBuilder
slug: FutureBuilder-class
---

根据与某个 [Future] 交互的最新快照来构建自身的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=zEdw_1B7JHY}

## 管理 future

[future] 必须在此前的某个时刻获取，例如在 [State.initState]、[State.didUpdateWidget] 或 [State.didChangeDependencies] 期间。在构造 [FutureBuilder] 时，不得在 [State.build] 或 [StatelessWidget.build] 方法调用期间创建它。如果 [future] 与 [FutureBuilder] 同时创建，那么每次 [FutureBuilder] 的父级重建时，该异步任务都会被重新启动。

一般准则是：假设每个 `build` 方法都可能在每一帧被调用，并把被省略的调用视为一种优化。

## 时序

组件重建由 future 的完成情况触发（通过 [State.setState] 调度），但在其他方面与 future 的时序是解耦的。[builder] 回调何时被调用由 Flutter 管线决定，因此它收到的快照序列只是与该 future 交互过程中、依赖具体时序的一个子序列。

这样做的一个副作用是：向 [FutureBuilder] 提供一个新的、但已经完成的 future，仍会导致出现一帧处于 [ConnectionState.waiting] 状态。这是因为没有办法同步地判断某个 [Future] 是否已经完成。

## Builder 约定

对于一个最终成功完成并带有数据的 future，假设 [initialData] 为 null，[builder] 会被调用并收到以下快照中的两者，或仅收到后者：

- `AsyncSnapshot<String>.withData(ConnectionState.waiting, null)`
- `AsyncSnapshot<String>.withData(ConnectionState.done, 'some data')`

如果同一个 future 改为以错误结束，[builder] 则会被调用并收到以下两者，或仅收到后者：

- `AsyncSnapshot<String>.withData(ConnectionState.waiting, null)`
- `AsyncSnapshot<String>.withError(ConnectionState.done, 'some error', someStackTrace)`

可以通过指定 [initialData] 来控制初始快照的数据。借助这一机制，可以确保若 [builder] 在 future 完成之前被调用，快照携带的是你选择的数据，而不是默认的 null 值。

快照的 data 和 error 字段只会在连接状态字段从 `waiting` 过渡到 `done` 时改变；当把 [FutureBuilder] 的配置改为另一个 future 时，这些字段会被保留下来。如果旧的 future 已经如上所述成功完成并带有数据，那么将配置改为新的 future 会得到如下形式的快照对：

- `AsyncSnapshot<String>.withData(ConnectionState.none, 'data of first future')`
- `AsyncSnapshot<String>.withData(ConnectionState.waiting, 'data of second future')`

一般来说，只有当新 future 非 null 时才会产生后者，只有当旧 future 非 null 时才会产生前者。

[FutureBuilder] 的行为与配置了 `future?.asStream()` 的 [StreamBuilder] 完全相同，只是后者可能会出现 `ConnectionState.active` 状态的快照，这取决于该 stream 的具体实现。

{@tool dartpad}
本示例展示一个 [FutureBuilder]，在加载数据时显示一个加载中的转圈动画。如果 [Future] 以结果完成，会显示成功图标及文本；如果 [Future] 以错误结束，则显示错误图标及文本。假设 `_calculation` 字段是通过 UI 中其他位置的按钮点击来设置的。

** See code in examples/api/lib/widgets/async/future_builder.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const FutureBuilder({
  Key? key,
  required Future<T>? future,
  T? initialData,
  required AsyncWidgetBuilder<T> builder,
})
```

创建一个根据与某个 [Future] 交互的最新快照来构建自身的组件。

## 静态属性

### debugRethrowError

异步计算收到的最新错误应被重新抛出还是被吞掉。该属性用于调试目的。

设为 true 时，仅在调试模式下会重新抛出最新的错误。

默认值为 `false`，即吞掉错误。

## 实例属性

### builder

该 builder 当前使用的构建策略。

该 builder 会收到一个 [AsyncSnapshot] 对象，其 [AsyncSnapshot.connectionState] 属性会是以下值之一：

- [ConnectionState.none]：[future] 为 null。[AsyncSnapshot.data] 会被设为 [initialData]，除非此前已有某个 future 完成过，此时会保留之前的结果。

- [ConnectionState.waiting]：[future] 非 null，但尚未完成。[AsyncSnapshot.data] 会被设为 [initialData]，除非此前已有某个 future 完成过，此时会保留之前的结果。

- [ConnectionState.done]：[future] 非 null，且已完成。如果该 future 成功完成，[AsyncSnapshot.data] 会被设为其完成时得到的值；如果它以错误结束，[AsyncSnapshot.hasError] 将为 true，且 [AsyncSnapshot.error] 会被设为该错误对象。

该 builder 必须只返回一个组件，且不应有任何副作用，因为它可能会被多次调用。

### future

该 builder 当前所连接的异步计算，可能为 null。

如果尚无任何 future 完成过（包括 [future] 为 null 的情形），提供给 [builder] 的数据会被设为 [initialData]。

### initialData

在某个非 null 的 [future] 完成之前，用于创建所提供快照的数据。

如果该 future 以错误结束，无论 [initialData] 为何值，提供给 [builder] 的 [AsyncSnapshot] 中的数据都会变为 null。（错误本身可以在 [AsyncSnapshot.error] 中获取，且 [AsyncSnapshot.hasError] 将为 true。）
