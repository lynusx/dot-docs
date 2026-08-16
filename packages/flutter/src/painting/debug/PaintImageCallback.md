---
title: PaintImageCallback
slug: PaintImageCallback-typedef
---

```dart
typedef PaintImageCallback = void Function(ImageSizeInfo info)
```

当框架即将把一个 [Image] 绘制到 [Canvas] 上时调用，参数为包含该图像解码尺寸及其输出尺寸的 [ImageSizeInfo]。

参阅：[debugOnPaintImage]。
