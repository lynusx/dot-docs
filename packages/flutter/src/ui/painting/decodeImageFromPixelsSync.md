---
title: decodeImageFromPixelsSync
slug: decodeImageFromPixelsSync-function
---

```dart
Image decodeImageFromPixelsSync(
  Uint8List pixels,
  int width,
  int height,
  PixelFormat format,
)
```

将给定的 [pixels] 同步解码为一个 [Image]。

[pixels] 应采用 [format] 指定的格式。

[width] 和 [height] 参数指定图像的尺寸。

此函数会立即返回一个 [Image]。此时图像可能尚未完全解码，但已经可以绘制到 [Canvas] 上。
