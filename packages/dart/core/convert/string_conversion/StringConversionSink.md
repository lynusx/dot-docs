---
title: StringConversionSink
slug: StringConversionSink-class
---

一个供转换器高效传输字符串数据的 sink。

该接口并不局限于接收单个非分块的 [String]，而是可以接受部分字符串，也可以转换为接受 UTF-8 码元的字节 sink。

[StringConversionSink] 类为 [add]、[asUtf8Sink] 和 [asStringSink] 提供了默认实现。

## 构造函数

### fromStringSink

```dart
StringConversionSink.fromStringSink(StringSink sink)
```

创建一个包装给定 [sink] 的新实例。

添加到返回实例的每个字符串都会被转发到 [sink]。该实例允许进行缓冲，不要求立即转发。

## 实例方法

### addSlice

```dart
void addSlice(String chunk, int start, int end, bool isLast)
```

将下一个 [chunk] 添加到 `this`。

将由 [start] 到 [end]（不含 end）定义的子字符串添加到 `this`。

如果 [isLast] 为 `true`，则关闭 `this`。

### asStringSink

```dart
ClosableStringSink asStringSink()
```

将 `this` 作为 [ClosableStringSink] 返回。

如果使用此方法，它必须是对 `this` 的第一次也是唯一一次调用。它会使 `this` 失效，此后所有操作都必须在返回结果上执行。

### asUtf8Sink

```dart
ByteConversionSink asUtf8Sink(bool allowMalformed)
```

将 `this` 作为一个接受 UTF-8 输入的 sink 返回。

如果使用此方法，它必须是对 `this` 的第一次也是唯一一次调用。它会使 `this` 失效，此后所有操作都必须在返回结果上执行。
