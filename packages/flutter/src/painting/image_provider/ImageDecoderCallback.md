---
title: ImageDecoderCallback
slug: ImageDecoderCallback-typedef
---

```dart
typedef ImageDecoderCallback =
    Future<ui.Codec> Function(
      ui.ImmutableBuffer buffer, {
      ui.TargetImageSizeCallback? getTargetSize,
    })
```

执行解码过程，供 [ImageProvider.loadImage] 使用。

此回调用于将 `getTargetSize` 参数与未公开该参数的 [ImageProvider] 实现解耦。

另请参阅：

- [ResizeImage]，使用此回调按指定尺寸加载图片。
</content>
