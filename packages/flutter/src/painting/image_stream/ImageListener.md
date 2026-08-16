---
title: ImageListener
slug: ImageListener-typedef
---

```dart
typedef ImageListener = void Function(ImageInfo image, bool synchronousCall)
```

用于报告图像已可用的回调函数签名。

在 [ImageStreamListener] 中使用。

`image` 参数包含待渲染图像的相关信息。[ImageStreamListener.onImage] 的实现方应对其接收到的 [ui.Image] 调用 dispose。

如果该监听器是在调用 `addListener` 的过程中被触发的，则 `synchronousCall` 参数为 true。举例来说，如果 [ImageStream.addListener] 是在某一帧期间被调用的，这个参数就很有用：当调用是异步的（在当前帧之后）时会请求新的渲染帧，而当调用是同步的（与调用 [ImageStream.addListener] 处于同一个调用栈帧）时则不会请求新的渲染帧。
