---
title: EventChannel
slug: EventChannel-class
---

一个具名通道，使用事件流与平台插件通信。

流的设置请求在发送前会被编码为二进制形式，接收到的二进制事件和错误则会被解码为 Dart 值。所使用的 [MethodCodec] 必须与平台插件所使用的编解码器兼容，这可以通过在平台端为此通道创建一个对应的 [EventChannel] 来实现。发送和接收的事件的 Dart 类型是 `dynamic`，但只能使用指定 [MethodCodec] 所支持的值。

通道的逻辑身份由其名称决定。同名的通道会相互干扰彼此的通信。

参见：<https://flutter.dev/to/platform-channels/>

## 构造函数

### new

```dart
const EventChannel(
  String name, [
  MethodCodec codec = const StandardMethodCodec(),
  BinaryMessenger? binaryMessenger,
])
```

创建一个具有指定 [name] 的 [EventChannel]。

除非另有指定，否则所使用的 [codec] 将为 [StandardMethodCodec]。

[name] 和 [codec] 均不能为 null。如果 [binaryMessenger] 为 null，则使用默认的 [ServicesBinding.defaultBinaryMessenger] 实例。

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

### receiveBroadcastStream

```dart
Stream<dynamic> receiveBroadcastStream([dynamic arguments])
```

为在此通道上接收事件设置一个广播流。

返回一个广播 [Stream]，它会按以下方式向监听者发出事件：

- 对于从平台插件成功接收到的每个事件，发出一个解码后的数据事件（可能为 null）；
- 对于从平台插件接收到的每个错误事件，发出一个包含 [PlatformException] 的错误事件。

在流激活或停用期间发生的错误，会通过 [FlutterError] 机制报告。只有当流的监听者数量从 0 变为 1 时，才会发生流激活；只有当流的监听者数量从 1 变为 0 时，才会发生流停用。
