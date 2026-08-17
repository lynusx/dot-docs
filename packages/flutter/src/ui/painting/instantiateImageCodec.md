---
title: instantiateImageCodec
slug: instantiateImageCodec-function
---

```dart
Future<Codec> instantiateImageCodec(
  Uint8List list, {
  int? targetWidth,
  int? targetHeight,
  bool allowUpscaling = true,
})
```

实例化一个图像 [Codec]。

此方法是围绕 [ImageDescriptor] API 的一个便捷封装，建议优先直接使用 [ImageDescriptor]，因为它能让调用方更好地决定是否以及如何使用 `targetWidth` 和 `targetHeight` 参数。

`list` 参数是二进制图像数据（例如 PNG 或 GIF 的二进制数据），可以是静态或动态图像的数据。支持以下图像格式：
{@template dart.ui.imageFormats}
JPEG、PNG、GIF、动态 GIF、WebP、动态 WebP、BMP 和 WBMP。底层平台可能支持更多格式：对于无法识别的格式，Flutter 会尝试调用平台 API 进行解码，如果平台 API 支持解码该图像，Flutter 就能渲染它。
{@endtemplate}

`targetWidth` 和 `targetHeight` 参数以图像像素为单位指定输出图像的大小。如果它们与图像的固有尺寸不同，图像在解码后会被缩放。如果 `allowUpscaling` 参数未设为 `true`，即使只有一个维度会超出固有尺寸，两个维度也都会被限制在图像固有尺寸以内。如果这两个参数中恰好指定了一个，图像会在保持宽高比的同时按该维度缩放，另一个维度随之调整。如果两者都未指定，图像会保持其固有尺寸。

通常应避免将图像放大到超出其固有尺寸，因为这会导致图像占用比必要更多的内存；应优先缩放 [Canvas] 的变换。如果确实需要放大图像，必须将 `allowUpscaling` 参数设为 `true`。

如果图像解码失败，返回的 future 可能以错误结束。
