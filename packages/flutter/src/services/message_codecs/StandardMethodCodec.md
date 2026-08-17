---
title: StandardMethodCodec
slug: StandardMethodCodec-class
---

使用 Flutter 标准二进制编码的 [MethodCodec]。

该标准编解码器保证与宿主平台上 FlutterMethodChannel 所对应的标准编解码器兼容。Flutter SDK 的这些部分是同步演进的。

作为方法参数和结果负载所支持的值，与 [StandardMessageCodec] 所支持的值相同。

## 构造函数

### new

```dart
const StandardMethodCodec([
  StandardMessageCodec messageCodec = const StandardMessageCodec(),
])
```

创建一个使用 Flutter 标准二进制编码的 [MethodCodec]。

## 实例属性

### messageCodec

此方法编解码器用于编码值的消息编解码器。
