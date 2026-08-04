---
title: StringConversionSink
slug: StringConversionSink-class
---

A sink for converters to efficiently transmit String data.

Instead of limiting the interface to one non-chunked [String] it accepts partial strings or can be transformed into a byte sink that accepts UTF-8 code units.

The [StringConversionSink] class provides a default implementation of [add], [asUtf8Sink] and [asStringSink].

## 构造函数

### fromStringSink

```dart
StringConversionSink.fromStringSink(StringSink sink)
```

Creates a new instance wrapping the given [sink].

Every string that is added to the returned instance is forwarded to the [sink]. The instance is allowed to buffer and is not required to forward immediately.

## 实例方法

### addSlice

```dart
void addSlice(String chunk, int start, int end, bool isLast)
```

Adds the next [chunk] to `this`.

Adds the substring defined by [start] and [end]-exclusive to `this`.

If [isLast] is `true` closes `this`.

### asStringSink

```dart
ClosableStringSink asStringSink()
```

Returns `this` as a [ClosableStringSink].

If used, this method must be the first and only call to `this`. It invalidates `this`. All further operations must be performed on the result.

### asUtf8Sink

```dart
ByteConversionSink asUtf8Sink(bool allowMalformed)
```

Returns `this` as a sink that accepts UTF-8 input.

If used, this method must be the first and only call to `this`. It invalidates `this`. All further operations must be performed on the result.

