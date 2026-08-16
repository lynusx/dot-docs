---
title: ImageStreamCompleter
slug: ImageStreamCompleter-class
---

为 [ImageStream] 管理 [dart:ui.Image] 对象加载过程的基类。

很少直接构造 [ImageStreamListener] 对象。通常情况下，[ImageProvider] 子类会返回一个 [ImageStream]，并在可能的情况下自动为其配置正确的 [ImageStreamCompleter]。

## 实例属性

### debugLabel

用于标识底层图像来源的字符串。

### hasListeners

无设置器
当前是否有任何已注册的监听器。

客户端不应依赖此值来决定自身行为，因为如果一个监听器的逻辑会随着另一个监听器开始或停止监听而变化，将导致极难追踪的 bug。不过，子类可以利用这一信息来判断在没有监听器时是否需要执行某些工作；例如，[MultiFrameImageStreamCompleter] 用它来判断何时该遍历动图的各帧。

典型的用法是重写 [addListener]，在调用 `super.addListener()` 之前检查 [hasListeners] 是否为 false，如果是，则开始执行判断何时通知监听器所需的工作；类似地，重写 [removeListener]，在调用 `super.removeListener()` 之后检查 [hasListeners] 是否为 false，如果是，则停止同样的工作。

临时性错误监听器（通过 [addEphemeralErrorListener] 添加）不会计入此属性。

## 实例方法

### addEphemeralErrorListener

```dart
void addEphemeralErrorListener(ImageErrorListener listener)
```

添加一个错误监听器回调，在首次报告错误时被调用。

首次成功加载图像或首次出现错误后，该回调会被自动移除——这也是称其为"临时性（ephemeral）"的原因。

如果具体的图像已经可用，该监听器会被同步丢弃。如果错误已经被报告过，该监听器会被同步通知。

监听器的存在既不会影响此对象的生命周期，也不会影响 [hasListeners] 报告的结果。

它与 [addListener] 有几点不同：首先，此方法只监听错误，而 [addListener] 监听所有类型的事件。其次，此监听器会依照上述规则被自动移除，而 [addListener] 添加的监听器需要手动移除。第三，此监听器不会影响此对象的销毁方式，而通过 [addListener] 添加、且未被移除的监听器会阻止此对象销毁。

如果需要了解完整信息并进行完全控制，请使用 [addListener]。如果只想临时获知错误通知，请使用此函数。

另请参阅：

- [addListener]，用于添加功能完整、需要手动移除的监听器。

### addListener

```dart
void addListener(ImageStreamListener listener)
```

添加一个监听器回调，每当有新的具体 [ImageInfo] 对象可用或报告了错误时都会调用它。如果具体的图像已经可用，或者错误已经被报告过，此对象将同步通知该监听器。

如果 [ImageStreamCompleter] 在其生命周期内完成多张图像，此监听器的 [ImageStreamListener.onImage] 将被多次触发。

{@macro flutter.painting.imageStream.addListener}

另请参阅：

- [addEphemeralErrorListener]，用于添加一个在首次加载图像或出错后自动移除的错误监听器。

### addOnLastListenerRemovedCallback

```dart
void addOnLastListenerRemovedCallback(VoidCallback callback)
```

添加一个回调，当 [removeListener] 导致监听器列表变空、且没有未处理的 [keepAlive] 句柄时调用它。

如果从未调用过 [removeListener]，此回调将永远不会触发。

### debugFillProperties

```dart
void debugFillProperties(DiagnosticPropertiesBuilder description)
```

重写
积累一系列描述对象状态的字符串。子类应重写此方法，以便将其信息包含在 [toString] 中。

### keepAlive

```dart
ImageStreamCompleterHandle keepAlive()
```

创建一个 [ImageStreamCompleterHandle]，它至少会在自身被销毁之前阻止此流被销毁。

当图像缓存需要保持某个 completer 存活、但自身并未订阅监听器时，或者当显示图像的组件需要临时取消订阅 completer、但未来可能重新订阅时（例如 [TickerMode] 发生变化时），这类句柄会很有用。

### maybeDispose

```dart
void maybeDispose()
```

销毁此 [ImageStreamCompleter]，除非满足以下任一条件：

1. 它已经被销毁。2. 它拥有监听器。3. 它拥有活跃的"保活"句柄。

### onDisposed

```dart
void onDisposed()
```

在此 [ImageStreamCompleter] 真正被销毁时调用。

如果子类在销毁时需要清理资源，应重写此方法。

### removeListener

```dart
void removeListener(ImageStreamListener listener)
```

阻止指定的 [listener] 继续接收图像流事件。

如果 [listener] 被添加过多次，此方法只会移除该监听器的*第一个*实例。

一旦所有监听器都被移除、且所有 [keepAlive] 句柄都已销毁，此图像流将不再可用。

### removeOnLastListenerRemovedCallback

```dart
void removeOnLastListenerRemovedCallback(VoidCallback callback)
```

移除此前通过 [addOnLastListenerRemovedCallback] 提供的回调。

### reportError

```dart
void reportError({
  DiagnosticsNode? context,
  required Object exception,
  StackTrace? stack,
  InformationCollector? informationCollector,
  bool silent = false,
})
```

调用所有已注册的错误监听器，通知它们在解析图像过程中发生的错误。

如果没有附加任何错误监听器（即指定了 [ImageStreamListener.onError] 的监听器），或者所有处理器都原样重新抛出该异常（使用 `throw exception`），系统将使用 [FlutterError.reportError] 报告一个 [FlutterError]。如果此 completer 上曾注册过 [ImageStreamListener.reportErrors] 为 false 的 [ImageStreamListener]，则会抑制这条报告。

`context` 应为描述错误捕获位置的字符串，其形式应能在跟在"thrown"一词之后时读起来通顺，例如"thrown while obtaining the image from the network"（对应上下文"while obtaining the image from the network"）。

`exception` 是被报告的错误；`stack` 是与该异常关联的 [StackTrace]。

`informationCollector` 是一个回调（类型为 [InformationCollector]），在 [FlutterError.reportError] 使用该异常时被调用。它用于获取要包含在日志中的更多细节，由于这些细节的收集可能开销较大，因此只应在确实要记录该错误时才收集。

如果传给 [FlutterError.reportError]，`silent` 参数会使该异常在发布版本中不被记录到日志中（它仍会被发送给错误处理器）。如果某个错误是发布版本中预期会遇到的（例如网络错误），就应将其设为 true。这样一来，终端用户设备上的日志就不会出现无关紧要的消息，而开发过程中的错误依然会被报告。

有关这些值的更多细节，请参阅 [FlutterErrorDetails]。

### reportImageChunkEvent

```dart
void reportImageChunkEvent(ImageChunkEvent event)
```

调用所有已注册的 [ImageChunkListener]（即指定了 [ImageStreamListener.onChunk] 的监听器），通知它们出现了一个新的 [ImageChunkEvent]。

### setImage

```dart
void setImage(ImageInfo image)
```

调用所有已注册的监听器，通知它们有新的图像可用。
