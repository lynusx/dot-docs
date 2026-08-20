---
title: ReceivePort
slug: ReceivePort-class
---

与 [SendPort] 一起，是 `Isolate` 之间通信的唯一方式。

[ReceivePort] 有一个 `sendPort` 获取器，返回一个 [SendPort]。任何通过该 [SendPort] 发送的消息都会被投递给创建它的那个 [ReceivePort]。到达后，消息会被分发给该 `ReceivePort` 的监听器。

[ReceivePort] 是一个非广播流（non-broadcast stream）。这意味着它会缓冲收到的消息，直到有监听器注册。只有一个监听器能接收消息。如需将该端口转换为广播流，请参阅 [Stream.asBroadcastStream]。

一个 [ReceivePort] 可以对应多个 [SendPort]。

## 构造函数

### new

```dart
ReceivePort([String debugName = ''])
```

打开一个长期存在的端口以接收消息。

[ReceivePort] 是一个非广播流。这意味着它会缓冲收到的消息，直到有监听器注册。只有一个监听器能接收消息。如需将该端口转换为广播流，请参阅 [Stream.asBroadcastStream]。

可选的 `debugName` 参数可用于为此端口关联一个名称，以便在工具中显示。

取消订阅即可关闭一个接收端口。

### fromRawReceivePort

```dart
ReceivePort.fromRawReceivePort(RawReceivePort rawPort)
```

基于一个 [RawReceivePort] 创建一个 [ReceivePort]。

构造结果的过程中，给定 [rawPort] 的处理器会被覆盖。

## 实例属性

### sendPort

无设置器（setter）
一个 [SendPort]，用于向此接收端口发送消息。

## 实例方法

### close

```dart
void close()
```

关闭该接收端口。

之后该接收端口将不再接收任何事件，也不再发出任何流事件。

如果已经调用过 [listen] 且 [StreamSubscription] 尚未被取消，该订阅会以一个 "done" 事件的形式关闭。

如果该流已经被取消，此方法不会产生任何效果。

### listen

```dart
StreamSubscription<dynamic> listen(
  void onData(message)?, {
  Function? onError,
  void onDone()?,
  bool? cancelOnError,
})
```

监听来自 [Stream] 的事件。

参见 [Stream.listen]。

注意，由于 [ReceivePort] 永远不会收到错误，因此 [onError] 和 [cancelOnError] 会被忽略。

流关闭时（即调用 [close] 时）会调用 [onDone] 处理器。
