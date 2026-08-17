---
title: BinaryCodec
slug: BinaryCodec-class
---

使用 [ByteData] 表示未编码二进制消息的 [MessageCodec]。

在 Android 上，消息将使用 `java.nio.ByteBuffer` 表示。在 iOS 上，消息将使用 `NSData` 表示。

从 Android 发送出站消息时，请务必使用直接（direct）的 `ByteBuffer`，而不是间接（indirect）的。`wrap()` API 默认提供的是间接缓冲区，这样在 Dart 中会得到空的 `ByteData` 对象。

## 构造函数

### new

```dart
const BinaryCodec()
```

创建一个 [MessageCodec]，使用 [ByteData] 表示未编码的二进制消息。
