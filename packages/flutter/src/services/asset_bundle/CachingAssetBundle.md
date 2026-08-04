---
title: CachingAssetBundle
slug: CachingAssetBundle-class
---

An [AssetBundle] that permanently caches string and structured resources that have been fetched.

Strings (for [loadString] and [loadStructuredData]) are decoded as UTF-8. Data that is cached is cached for the lifetime of the asset bundle (typically the lifetime of the application).

Binary resources (from [load]) are not cached.

## 实例方法

### loadStructuredBinaryData

```dart
Future<T> loadStructuredBinaryData(
  String key,
  FutureOr<T> Function(ByteData data) parser,
)
```

override
Retrieve bytedata from the asset bundle, parse it with the given function, and return the function's result.

The result of parsing the bytedata is cached (the bytedata itself is not). For any given `key`, the `parser` is only run the first time.

Once the value has been successfully parsed, the future returned by this function for subsequent calls will be a [SynchronousFuture], which resolves its callback synchronously.

Failures are not cached, and are returned as [Future]s with errors.

### loadStructuredData

```dart
Future<T> loadStructuredData(
  String key,
  Future<T> Function(String value) parser,
)
```

override
Retrieve a string from the asset bundle, parse it with the given function, and return the function's result.

The result of parsing the string is cached (the string itself is not, unless you also fetch it with [loadString]). For any given `key`, the `parser` is only run the first time.

Once the value has been successfully parsed, the future returned by this function for subsequent calls will be a [SynchronousFuture], which resolves its callback synchronously.

Failures are not cached, and are returned as [Future]s with errors.

