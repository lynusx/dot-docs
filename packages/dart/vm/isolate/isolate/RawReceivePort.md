---
title: RawReceivePort
slug: RawReceivePort-class
---

一个低级别的异步消息接收器。

[RawReceivePort] 是一个低级别特性，不感知 [Zone]。[handler] 始终在 [Zone.root] 区域内被调用。

该端口无法暂停。数据处理器（data-handler）必须在收到第一条消息之前设置好，否则消息会丢失。

可以使用 [sendPort] 向此端口发送消息。

## 构造函数

### new

```dart
RawReceivePort([Function? handler, String debugName = ''])
```

打开一个长期存在的端口以接收消息。

[RawReceivePort] 是低级别的，不能与 [Zone] 配合使用。它无法暂停。数据处理器必须在收到第一条消息之前设置好，否则消息会丢失。

如果提供了 [handler]，它会被设为 [RawReceivePort.handler]。

可选的 `debugName` 参数可用于为此端口关联一个名称，以便在工具中显示。

## 实例属性

### handler

设置每次收到消息时调用的处理器。

处理器在 [Zone.root] 区域内被调用。如果需要在当前区域内调用该处理器，可以这样做：

```dart import:async
rawPort.handler = Zone.current.bindCallback(actualHandler);
```

该处理器必须是一个函数，能接受一个参数，其类型为发送到此端口的消息类型。这意味着，如果已知所有消息都是 [String] 类型，则可以使用 `void Function(String)` 类型的处理器。该函数会以实际消息动态调用；如果调用失败，该错误会成为 [Zone.root] 区域内的一个顶层未捕获错误。

### keepIsolateAlive

此 [RawReceivePort] 是否使其所属的 [Isolate] 保持存活。

默认情况下，接收端口会使创建它们的 [Isolate] 保持存活，直到调用 [close] 为止。如果将 [keepIsolateAlive] 设为 `false`，即使端口仍处于打开状态，`Isolate` 也可能关闭。`Isolate` 关闭后端口会随之关闭，此后通过 [sendPort] 发送的消息都会被忽略。

### sendPort

无设置器（setter）
返回一个 [SendPort]，用于向此原始接收端口发送消息。

## 实例方法

### close

```dart
void close()
```

关闭该端口。

调用此方法后，任何后续收到的消息都会被静默丢弃。[handler] 也不会再被调用。
