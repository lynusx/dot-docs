---
title: MethodCodec
slug: MethodCodec-class
---

一种用于方法调用和封装结果的编解码器。

如果转换失败，所有操作都会抛出异常。

另请参阅：

- [MethodChannel]，它使用 [MethodCodec] 在 Flutter 与平台插件之间进行通信。
- [EventChannel]，它使用 [MethodCodec] 在 Flutter 与平台插件之间进行通信。

## 实例方法

### decodeEnvelope

```dart
dynamic decodeEnvelope(ByteData envelope)
```

将指定的结果 [envelope] 从二进制解码。

如果 [envelope] 表示一个错误，则抛出 [PlatformException]；否则返回封装的结果。

[decodeEnvelope] 返回的类型是 `dynamic`（而非 `Object?`），这意味着*不会对其返回值执行类型检查*。强烈建议立即将返回值转换为已知类型，以防止因拼写错误而产生本可被类型检查器捕获的运行时错误。

### decodeMethodCall

```dart
MethodCall decodeMethodCall(ByteData? methodCall)
```

将指定的 [methodCall] 从二进制解码。

### encodeErrorEnvelope

```dart
ByteData encodeErrorEnvelope({
  required String code,
  String? message,
  Object? details,
})
```

将错误结果编码为二进制信封（envelope）。

指定的错误码 [code]、人类可读的错误消息 [message] 和错误详情 [details]，分别对应 [PlatformException] 的各个字段。

### encodeMethodCall

```dart
ByteData encodeMethodCall(MethodCall methodCall)
```

将指定的 [methodCall] 编码为二进制形式。

### encodeSuccessEnvelope

```dart
ByteData encodeSuccessEnvelope(Object? result)
```

将成功的 [result] 编码为二进制信封（envelope）。
