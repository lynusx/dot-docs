---
title: ClosableStringSink
slug: ClosableStringSink-class
---

[ClosableStringSink] 通过添加 `close` 方法扩展了 [StringSink] 接口。

## 构造函数

### fromStringSink

```dart
ClosableStringSink.fromStringSink(StringSink sink, void Function() onClose)
```

创建一个组合了 [StringSink]（[sink]）和回调函数 [onClose] 的新实例；当返回的实例关闭时，会调用该回调函数。

## 实例方法

### close

```dart
void close()
```

关闭 `this` 并刷新所有未处理的数据。
