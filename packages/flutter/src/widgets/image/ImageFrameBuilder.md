---
title: ImageFrameBuilder
slug: ImageFrameBuilder-typedef
---

```dart
typedef ImageFrameBuilder =
    Widget Function(
      BuildContext context,
      Widget child,
      int? frame,
      bool wasSynchronouslyLoaded,
    )
```

[Image.frameBuilder] 使用的函数签名，用于控制构建 [Image] 时所使用的组件。

`child` 参数包含默认的图像组件。通常，该构建函数会以某种方式包裹 `child` 组件并返回包裹后的组件。如果该构建函数直接返回 `child`，效果将与 [Image.frameBuilder] 为 null 时相同。

`frame` 参数指定当前正在渲染的图像帧的索引。在第一帧图像准备就绪之前，它为 null；第一帧图像的索引为零。对于单帧图像，它永远不会大于零。对于多帧图像（例如动图 GIF），每当显示新的一帧图像时（包括动画循环播放时），该值都会递增 1。

`wasSynchronouslyLoaded` 参数指定图像是否是同步可用的（即在创建 `Image` 组件的同一个[渲染管线帧](rendering/RendererBinding/drawFrame.html)中就已可用），从而能够立即被绘制。如果该值为 false，说明存在一个或多个渲染管线帧，在这些帧中图像尚不可绘制。对于多帧图像（例如动图 GIF），该参数的值对所有图像帧都是一致的。换句话说，如果第一帧图像是立即可用的，那么所有图像帧的该参数值都会是 true。

另请参阅：

- [Image.frameBuilder]，它在 [Image] 组件中使用了此函数签名。
