---
title: OptionalMethodChannel
slug: OptionalMethodChannel-class
---

A [MethodChannel] that ignores missing platform plugins.

When [invokeMethod] fails to find the platform plugin, it returns null instead of throwing an exception.

{@macro flutter.services.method_channel.FIFO}

## 构造函数

### new

```dart
const OptionalMethodChannel(
  String name, [
  MethodCodec codec,
  BinaryMessenger? binaryMessenger,
])
```

Creates a [MethodChannel] that ignores missing platform plugins.

