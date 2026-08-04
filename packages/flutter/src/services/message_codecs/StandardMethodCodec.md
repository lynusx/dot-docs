---
title: StandardMethodCodec
slug: StandardMethodCodec-class
---

[MethodCodec] using the Flutter standard binary encoding.

The standard codec is guaranteed to be compatible with the corresponding standard codec for FlutterMethodChannels on the host platform. These parts of the Flutter SDK are evolved synchronously.

Values supported as method arguments and result payloads are those supported by [StandardMessageCodec].

## 构造函数

### new

```dart
const StandardMethodCodec([
  StandardMessageCodec messageCodec = const StandardMessageCodec(),
])
```

Creates a [MethodCodec] using the Flutter standard binary encoding.

## 实例属性

### messageCodec
The message codec that this method codec uses for encoding values.

