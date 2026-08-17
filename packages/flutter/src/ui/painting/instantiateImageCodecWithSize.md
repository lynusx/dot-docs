---
title: instantiateImageCodecWithSize
slug: instantiateImageCodecWithSize-function
---

```dart
Future<Codec> instantiateImageCodecWithSize(
  ImmutableBuffer buffer, {
  TargetImageSizeCallback? getTargetSize,
})
```

实例化一个图像 [Codec]。

此方法是围绕 [ImageDescriptor] API 的一个便捷封装。

[buffer] 参数是二进制图像数据（例如 PNG 或 GIF 的二进制数据），可以是静态或动态图像的数据。支持以下图像格式：{@macro dart.ui.imageFormats}

一旦 codec 创建完成，此方法就会释放 [buffer]，因此调用方在调用此方法时必须放弃对 [buffer] 的所有权。

如果指定了 [getTargetSize] 参数，会调用它并传入图像的固有尺寸，以确定图像应解码到的尺寸。它返回的尺寸的宽度和高度必须是大于等于 1 的正数，或为 `null`。可以只在返回的 [TargetImageSize] 中指定 `width` 或 `height` 之一，另一个保留为 `null`，此时被省略的维度会按原始尺寸的宽高比缩放。当两者都为 `null` 或被省略时，图像会按原生分辨率解码（省略 [getTargetSize] 参数时也是如此）。

通常应避免将图像放大到超出其固有尺寸，因为这会导致图像占用比必要更多的内存；应优先缩放 [Canvas] 的变换。

如果图像解码失败，返回的 future 可能以错误结束。
