---
title: NetworkImageLoadException
slug: NetworkImageLoadException-class
---

加载网络图片的 HTTP 请求失败时抛出的异常。

## 构造函数

### new

```dart
NetworkImageLoadException({required int statusCode, required Uri uri})
```

创建一个 [NetworkImageLoadException]，包含指定的 HTTP [statusCode] 和 [uri]。

## 实例属性

### statusCode

服务器返回的 HTTP 状态码。

### uri

所请求图片的已解析 URL。
