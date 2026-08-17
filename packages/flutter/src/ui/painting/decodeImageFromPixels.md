---
title: decodeImageFromPixels
slug: decodeImageFromPixels-function
---

```dart
void decodeImageFromPixels(
  Uint8List pixels,
  int width,
  int height,
  PixelFormat format,
  ImageDecoderCallback callback, {
  int? rowBytes,
  int? targetWidth,
  int? targetHeight,
  bool allowUpscaling = true,
  TargetPixelFormat targetFormat = TargetPixelFormat.dontCare,
})
```

将一个像素值数组转换为一个 [Image] 对象。

`pixels` 参数是像素数据，按 `format` 描述的顺序打包为字节，再按行分组，从左到右、从上到下排列。

`rowBytes` 参数是数据缓冲区中每行像素所占的字节数。如果未指定，默认为 `width` 乘以给定 `format` 下每像素的字节数。

`targetWidth` 和 `targetHeight` 参数以图像像素为单位指定输出图像的大小。如果它们与图像的固有尺寸不同，图像在解码后会被缩放。如果 `allowUpscaling` 参数未设为 `true`，即使只有一个维度会超出固有尺寸，两个维度也都会被限制在图像固有尺寸以内。如果这两个参数中恰好指定了一个，图像会在保持宽高比的同时按该维度缩放，另一个维度随之调整。如果两者都未指定，图像会保持其固有尺寸。

通常应避免将图像放大到超出其固有尺寸，因为这会导致图像占用比必要更多的内存；应优先缩放 [Canvas] 的变换。如果确实需要放大图像，必须将 `allowUpscaling` 参数设为 `true`。
