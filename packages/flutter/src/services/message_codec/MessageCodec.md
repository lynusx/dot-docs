---
title: MessageCodec
slug: MessageCodec-class
---

一种消息编码/解码机制。

如果转换失败，这两种操作都会抛出异常。这类情况应被视为编程错误。

另请参阅：

- [BasicMessageChannel]，它使用 [MessageCodec] 在 Flutter 与平台插件之间进行通信。

## 实例方法

### decodeMessage

```dart
T? decodeMessage(ByteData? message)
```

将指定的 [message] 从二进制解码。

如果消息为空，则返回 null。

### encodeMessage

```dart
ByteData? encodeMessage(T message)
```

将指定的 [message] 编码为二进制形式。

如果消息为空，则返回 null。
