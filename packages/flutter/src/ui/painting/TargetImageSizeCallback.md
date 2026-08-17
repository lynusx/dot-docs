---
title: TargetImageSizeCallback
slug: TargetImageSizeCallback-typedef
---

```dart
typedef TargetImageSizeCallback =
    TargetImageSize Function(int intrinsicWidth, int intrinsicHeight)
```

一个回调的签名，用于根据图像的固有尺寸确定应将其解码到的目标尺寸。

另请参阅：

- [instantiateImageCodecWithSize]，其 `getTargetSize` 参数使用此签名。
