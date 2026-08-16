---
title: ImageErrorListener
slug: ImageErrorListener-typedef
---

```dart
typedef ImageErrorListener =
    void Function(Object exception, StackTrace? stackTrace)
```

用于在解析图像时报告错误的函数签名。

在 [ImageStreamListener] 中使用，[ImageCache.putIfAbsent] 和 [precacheImage] 也用它来报告错误。
