---
title: SocketControlMessage
slug: SocketControlMessage-class
---

通过调用 [RawSocket.readMessage] 接收到的 [SocketMessage] 中的控制消息部分。

控制消息可以携带不同的信息，包括 [ResourceHandle]。如果此消息中包含可用的 [ResourceHandle]，可以通过 [extractHandles] 提取出来。

## 构造函数

### fromHandles

```dart
SocketControlMessage.fromHandles(List<ResourceHandle> handles)
```

创建一个包含所提供的 [handles] 的控制消息。

发送方在跨套接字发送句柄（handle）时使用此构造函数。接收方可以使用 [extractHandles] 从消息中提取句柄。

## 实例属性

### data

无设置器（setter）
由底层平台作为控制消息一部分传递的实际字节。

这些字节的解释方式取决于 [level] 和 [type]。这些实际字节可用于检查和解释不携带句柄的消息。

### level

无设置器（setter）
用于确定控制消息种类的平台特定值。

此值与 [type] 一起，以平台特定的方式共同标识控制消息的种类。例如，在 Linux 上，这两个值的某些组合表示该消息是携带 [ResourceHandle] 的控制消息。

### type

无设置器（setter）
用于确定控制消息种类的平台特定值。

此值与 [level] 一起，以平台特定的方式共同标识控制消息的种类。例如，在 Linux 上，这两个值的某些组合表示该消息是携带 [ResourceHandle] 的控制消息。

## 实例方法

### extractHandles

```dart
List<ResourceHandle> extractHandles()
```

提取嵌入在此消息中的句柄列表。

此方法只能用于从套接字接收到的消息中提取句柄，不得用于本地创建、且尚未通过 [RawSocket.sendMessage] 发送的套接字控制消息。

此方法只能调用一次。多次调用可能导致句柄重复，行为未作规定。
