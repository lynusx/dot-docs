---
title: CachingAssetBundle
slug: CachingAssetBundle-class
---

一个 [AssetBundle]，会永久缓存已获取的字符串和结构化资源。

字符串（用于 [loadString] 和 [loadStructuredData]）以 UTF-8 解码。被缓存的数据会在资源包的生命周期内一直保留（通常也就是应用的生命周期）。

二进制资源（来自 [load]）不会被缓存。

## 实例方法

### loadStructuredBinaryData

```dart
Future<T> loadStructuredBinaryData(
  String key,
  FutureOr<T> Function(ByteData data) parser,
)
```

override
从资源包中检索字节数据，用给定的函数解析它，并返回该函数的结果。

解析字节数据得到的结果会被缓存（字节数据本身不会被缓存）。对于任意给定的 `key`，`parser` 只会在第一次调用时运行。

一旦值被成功解析，此函数在后续调用中返回的 future 都会是一个 [SynchronousFuture]，其回调会被同步执行。

失败不会被缓存，而是以带错误的 [Future] 形式返回。

### loadStructuredData

```dart
Future<T> loadStructuredData(
  String key,
  Future<T> Function(String value) parser,
)
```

override
从资源包中检索字符串，用给定的函数解析它，并返回该函数的结果。

解析字符串得到的结果会被缓存（字符串本身不会被缓存，除非你也通过 [loadString] 获取过它）。对于任意给定的 `key`，`parser` 只会在第一次调用时运行。

一旦值被成功解析，此函数在后续调用中返回的 future 都会是一个 [SynchronousFuture]，其回调会被同步执行。

失败不会被缓存，而是以带错误的 [Future] 形式返回。
