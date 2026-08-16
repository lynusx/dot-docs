---
title: DecoderBufferCallback
slug: DecoderBufferCallback-typedef
---

```dart
@Deprecated(
  'Use ImageDecoderCallback with ImageProvider.loadImage instead. '
  'This feature was deprecated after v3.7.0-1.4.pre.',
)
typedef DecoderBufferCallback =
    Future<ui.Codec> Function(
      ui.ImmutableBuffer buffer, {
      int? cacheWidth,
      int? cacheHeight,
      bool allowUpscaling,
    })
```

执行解码过程，供 [ImageProvider.loadBuffer] 使用。

此回调用于将 `cacheWidth`、`cacheHeight` 和 `allowUpscaling` 参数与未公开这些参数的 [ImageProvider] 实现解耦。

另请参阅：

- [ResizeImage]，使用此回调覆盖 `cacheWidth`、`cacheHeight` 和 `allowUpscaling` 参数。
</content>
