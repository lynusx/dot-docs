---
title: ClosableStringSink
slug: ClosableStringSink-class
---

A [ClosableStringSink] extends the [StringSink] interface by adding a `close` method.

## 构造函数

### fromStringSink

```dart
ClosableStringSink.fromStringSink(StringSink sink, void Function() onClose)
```

Creates a new instance combining a [StringSink] [sink] and a callback [onClose] which is invoked when the returned instance is closed.

## 实例方法

### close

```dart
void close()
```

Closes `this` and flushes any outstanding data.

