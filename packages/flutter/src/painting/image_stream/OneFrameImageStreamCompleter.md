---
title: OneFrameImageStreamCompleter
slug: OneFrameImageStreamCompleter-class
---

为静态 [ImageStream]（只有一帧的图像流）管理 [dart:ui.Image] 对象的加载。

## 构造函数

### new

```dart
OneFrameImageStreamCompleter(
  Future<ImageInfo> image, {
  InformationCollector? informationCollector,
})
```

创建一个单帧 [ImageStream] 的管理器。

图像资源会等待给定的 [Future]。该 Future 解析完成后，会通知所有通过 [addListener] 注册的 [ImageListener]。

如果提供了 [InformationCollector]，当给定的 [Future] 以错误方式解析完成时会调用它，可用它来补充所报告的错误信息（例如给出图像的 URL）。

错误会使用 [FlutterError.reportError] 报告，并将 [FlutterErrorDetails] 上的 `silent` 参数设为 true，这意味着默认情况下该消息只会在调试模式下输出到控制台（参见 [FlutterErrorDetails]）。
