---
title: StreamBuilderBase
slug: StreamBuilderBase-class
---

根据与指定 [Stream] 的交互来构建自身的组件的基类。

[StreamBuilderBase] 是有状态的，会维护到目前为止交互情况的一份摘要（summary）。摘要的类型以及它在每次交互后如何更新，由子类定义。

摘要的示例包括：

- 一串整数 stream 的运行平均值；
- 根据地理位置数据 stream 得出的当前方向与速度；
- 显示某个 stream 数据点的图表。

一般来说，该摘要是对从 stream 收到的数据项和错误、以及表示 stream 终止或切换的伪事件进行 fold 计算的结果。初始摘要由子类通过重写 [initial] 来指定。收到 stream 数据和错误时对摘要的更新，分别通过重写 [afterData] 和 [afterError] 来指定。如有需要，可通过重写 [afterDone] 在 stream 终止时更新摘要。最后，可通过重写 [afterDisconnected] 和 [afterConnected] 在 stream 切换时更新摘要。

`T` 是 stream 事件的类型。

`S` 是交互摘要的类型。

另请参阅：

- [StreamBuilder]，是仅需最近一次交互即可用于组件构建这一场景的特化版本。

## 构造函数

### new

```dart
const StreamBuilderBase({Key? key, required Stream<T>? stream})
```

创建一个连接到指定 [stream] 的 [StreamBuilderBase]。

## 实例属性

### stream

该 builder 当前所连接的异步计算，可能为 null。当该值发生变化时，若旧的 stream 不为 null，则会先用 [afterDisconnected] 更新当前摘要；若新的 stream 不为 null，接着再用 [afterConnected] 更新。

## 实例方法

### afterConnected

```dart
S afterConnected(S current)
```

返回更新后的 [current] 摘要，反映出我们现在已连接到某个 stream。

默认实现直接原样返回 [current]。

### afterData

```dart
S afterData(S current, T data)
```

返回收到某个数据事件后更新的 [current] 摘要。

子类必须重写此方法，以指定在 fold 计算中如何将当前摘要与新的数据项结合。

### afterDisconnected

```dart
S afterDisconnected(S current)
```

返回更新后的 [current] 摘要，反映出我们已不再连接到某个 stream。

默认实现直接原样返回 [current]。

### afterDone

```dart
S afterDone(S current)
```

返回 stream 终止后更新的 [current] 摘要。

默认实现直接原样返回 [current]。

### afterError

```dart
S afterError(S current, Object error, StackTrace stackTrace)
```

返回收到带有堆栈跟踪的错误后更新的 [current] 摘要。

默认实现直接原样返回 [current]。

### build

```dart
Widget build(BuildContext context, S currentSummary)
```

根据 [currentSummary] 返回一个 Widget。

### initial

```dart
S initial()
```

返回 stream 交互的初始摘要，通常表示尚未发生任何交互这一事实。

子类必须重写此方法，为 fold 计算提供初始值。
