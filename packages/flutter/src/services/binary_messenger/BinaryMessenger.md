---
title: BinaryMessenger
slug: BinaryMessenger-class
---

一个用于跨越 Flutter 平台屏障发送二进制数据的通信器。

此类还负责为传入消息注册处理程序。

## 构造函数

### new

```dart
const BinaryMessenger()
```

抽象 const 构造函数。此构造函数使子类能够提供 const 构造函数，以便在 const 表达式中使用。

## 实例方法

### handlePlatformMessage

```dart
Future<void> handlePlatformMessage(
  String channel,
  ByteData? data,
  ui.PlatformMessageResponseCallback? callback,
)
```

将一条消息加入队列。

返回的 future 会立即完成。

此方法会将提供的消息添加到 [ChannelBuffers] 对象中由 `channel` 参数命名的对应通道。这模拟了平台线程上的插件（例如 Kotlin 或 Swift 代码）向 Dart 线程上的插件包发送消息时发生的情况。

`data` 参数以编码字节的形式包含该消息（消息所用的格式取决于具体通道）。

如果 `callback` 参数非空，最终会以本应发送给平台线程的响应来调用它。

在生产代码中，直接调用 `ServicesBinding.instance.channelBuffers.push` 效率更高。

在测试中，可以考虑使用 `tester.binding.defaultBinaryMessenger.handlePlatformMessage`（分别参见 [WidgetTester]、[TestWidgetsFlutterBinding]、[TestDefaultBinaryMessenger] 和 [TestDefaultBinaryMessenger.handlePlatformMessage]）。

要为给定的消息通道注册处理程序，请参阅 [setMessageHandler]。

要向平台线程上的插件发送消息，请参阅 [send]。

### send

```dart
Future<ByteData?>? send(String channel, ByteData? message)
```

在给定通道上向平台插件发送一条二进制消息。

返回一个 [Future]，其完成结果是收到的响应，以未解码的二进制形式呈现。

### setMessageHandler

```dart
void setMessageHandler(String channel, MessageHandler? handler)
```

为在给定通道上接收来自平台插件的消息设置一个回调，不对消息进行解码。

给定的回调会替换该通道上当前注册的回调（如果有的话）。要移除处理程序，将 [handler] 参数传入 null 即可。

如果处理程序的返回值非空，会以未编码的形式作为响应发送出去。
