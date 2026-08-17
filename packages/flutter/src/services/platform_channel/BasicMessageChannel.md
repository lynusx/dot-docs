---
title: BasicMessageChannel
slug: BasicMessageChannel-class
---

一个具名通道，使用异步消息传递与平台插件通信。

消息在发送前会被编码为二进制形式，接收到的二进制消息则会被解码为 Dart 值。所使用的 [MessageCodec] 必须与平台插件所使用的编解码器兼容，这可以通过在平台端为此通道创建一个对应的 basic message channel 来实现。发送和接收的消息的 Dart 类型是 [T]，但只能使用指定 [MessageCodec] 所支持的值。使用不受支持的值应被视为编程错误，并会导致抛出异常。所有编解码器都支持 null 消息。

通道的逻辑身份由其名称决定。同名的通道会相互干扰彼此的通信。

Flutter 框架提供的所有 [BasicMessageChannel] 都保证 FIFO（先进先出）顺序。应用程序可以认为，通过内置 [BasicMessageChannel] 发送的消息，其到达顺序与发送顺序一致。

参见：<https://flutter.dev/to/platform-channels/>

## 构造函数

### new

```dart
const BasicMessageChannel(
  String name,
  MessageCodec<T> codec, {
  BinaryMessenger? binaryMessenger,
})
```

创建一个具有指定 [name]、[codec] 和 [binaryMessenger] 的 [BasicMessageChannel]。

如果 [binaryMessenger] 为 null，则使用默认的 [ServicesBinding.defaultBinaryMessenger] 实例。

## 实例属性

### binaryMessenger

无设置器
为此通道发送字节数据的信使（messenger）。

在根 Isolate 或 Web 上，默认使用 [ServicesBinding.defaultBinaryMessenger]。在其他上下文中，默认值是来自 [BackgroundIsolateBinaryMessenger.ensureInitialized] 的一个 [BackgroundIsolateBinaryMessenger]。

### codec

此通道所使用的消息编解码器，不能为 null。

### name

进行通信所依据的逻辑通道，不能为 null。

## 实例方法

### send

```dart
Future<T?> send(T message)
```

将指定的 [message] 通过此通道发送给平台插件。

返回一个 [Future]，其结果为收到的响应，该响应可能为 null。

### setMessageHandler

```dart
void setMessageHandler(Future<T> Function(T? message)? handler)
```

为在此通道上接收来自平台插件的消息设置一个回调。消息可能为 null。

给定的回调将替换此通道当前已注册的回调（如果有的话）。若要移除处理器，请将 `handler` 参数传入 null。

处理器的返回值会作为消息回复发送回平台插件，该返回值可能为 null。
