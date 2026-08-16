---
title: ResizeImage
slug: ResizeImage-class
---

指示 Flutter 按指定尺寸解码图片，而非使用其原始尺寸。

这样可以更精细地控制图片在 [ImageCache] 中的大小，通常用于减少 [ImageCache] 的内存占用。

已解码的图片仍可以按不同于此处所提供的缓存尺寸来显示。

[width] 和 [height] 参数决定图片的分辨率。如果该图片处于无约束状态，这两个值也会以逻辑像素设置图片的宽度和高度。

{@tool snippet}
此示例展示如何将图片尺寸设置为屏幕宽度的一半。

```dart
   Image(
     image: ResizeImage(
       FileImage(File('path/to/image')),
       width: MediaQuery.widthOf(context) ~/ 2, // 屏幕宽度的一半。
     ),
   );
```

{@end-tool}

另请参阅：

- [ui.FlutterView.devicePixelRatio]，用于在物理像素和逻辑像素之间转换。

## 构造函数

### new

```dart
const ResizeImage(
  ImageProvider imageProvider, {
  int? width,
  int? height,
  ResizeImagePolicy policy = ResizeImagePolicy.exact,
  bool allowUpscaling = false,
})
```

创建一个 ImageProvider，将图片解码为指定尺寸。

已缓存的图片会直接以 `width` 和 `height` 所定义的分辨率进行解码和存储。如果调整到比原始尺寸更小的尺寸，图片会丢失细节，但占用的内存也会更少。

`width` 和 `height` 中至少要有一个不为 null。

## 静态方法

### resizeIfNeeded

```dart
ImageProvider<Object> resizeIfNeeded(
  int? cacheWidth,
  int? cacheHeight,
  ImageProvider<Object> provider,
)
```

仅当 `cacheWidth` 和 `cacheHeight` 不同时为 null 时，才将 `provider` 组合进 [ResizeImage] 中。

当 `cacheWidth` 和 `cacheHeight` 都为 null 时，此方法会直接返回 `provider`。

## 实例属性

### allowUpscaling

[width] 和 [height] 参数是否应被限制在图片固有宽度和高度的范围内。

一般来说，解码图片时避免将其放大到超出固有尺寸，更有利于内存使用。如果确实需要将图片放大显示，最好对画布应用缩放，或使用合适的 [Image.fit]。

### height

图片应解码并缓存的高度。

此值与 [width] 中至少要有一个不为 null。

### imageProvider

此类所包装的 [ImageProvider]。

### policy

决定如何解读 [width] 和 [height] 的策略。

默认值为 [ResizeImagePolicy.exact]。

### width

图片应解码并缓存的宽度。

此值与 [height] 中至少要有一个不为 null。
