---
title: NetworkImageLoadException
slug: NetworkImageLoadException-class
---

The exception thrown when the HTTP request to load a network image fails.

## 构造函数

### new

```dart
NetworkImageLoadException({required int statusCode, required Uri uri})
```

Creates a [NetworkImageLoadException] with the specified http [statusCode] and [uri].

## 实例属性

### statusCode
The HTTP status code from the server.

### uri
Resolved URL of the requested image.

