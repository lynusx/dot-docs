---
title: MessageCodec
slug: MessageCodec-class
---

A message encoding/decoding mechanism.

Both operations throw an exception, if conversion fails. Such situations should be treated as programming errors.

See also:

- [BasicMessageChannel], which use [MessageCodec]s for communication between Flutter and platform plugins.

## 实例方法

### decodeMessage

```dart
T? decodeMessage(ByteData? message)
```

Decodes the specified [message] from binary.

Returns null if the message is null.

### encodeMessage

```dart
ByteData? encodeMessage(T message)
```

Encodes the specified [message] in binary.

Returns null if the message is null.

