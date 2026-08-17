---
title: OptionalMethodChannel
slug: OptionalMethodChannel-class
---

一种会忽略缺失平台插件的 [MethodChannel]。

当 [invokeMethod] 未能找到平台插件时，它会返回 null，而不是抛出异常。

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

创建一个会忽略缺失平台插件的 [MethodChannel]。

