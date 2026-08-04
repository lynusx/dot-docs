---
title: BinaryCodec
slug: BinaryCodec-class
---

[MessageCodec] with unencoded binary messages represented using [ByteData].

On Android, messages will be represented using `java.nio.ByteBuffer`. On iOS, messages will be represented using `NSData`.

When sending outgoing messages from Android, be sure to use direct `ByteBuffer` as opposed to indirect. The `wrap()` API provides indirect buffers by default and you will get empty `ByteData` objects in Dart.

## 构造函数

### new

```dart
const BinaryCodec()
```

Creates a [MessageCodec] with unencoded binary messages represented using [ByteData].

