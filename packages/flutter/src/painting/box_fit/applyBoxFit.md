---
title: applyBoxFit
slug: applyBoxFit-function
---

```dart
FittedSizes applyBoxFit(BoxFit fit, Size inputSize, Size outputSize)
```

应用一个 [BoxFit] 取值。

除了要应用的 [BoxFit] 取值外，此方法的参数还包括两个尺寸，分别代表输入盒子和输出盒子的尺寸。具体来说，`inputSize` 参数给出被适配的完整源的尺寸，`outputSize` 参数给出源将被绘制到的矩形的尺寸。

此函数随后返回两个尺寸，合并为一个 [FittedSizes] 对象。

[FittedSizes.source] 尺寸是 `inputSize` 中要显示出来的那一部分。如果整个输入源都会显示出来，则该值等于 `inputSize`；但如果输入源需要被裁剪，该值可能更小。

[FittedSizes.destination] 尺寸是 `outputSize` 中用于绘制（可能已裁剪的）源的那一部分。如果 [FittedSizes.destination] 尺寸小于 `outputSize`，说明源被添加了黑边（letterboxing 或 pillarboxing）。

此方法不对源尺寸和目标尺寸在输入矩形与输出矩形内的对齐方式发表意见。通常情况下它们是居中的（例如 [BoxDecoration] 就是这样处理的，[BoxFit] 的定义也是如此）。[Alignment] 类提供了一个便捷函数 [Alignment.inscribe]，用于将尺寸解析为矩形，如下面的示例所示。

{@tool snippet}

以下函数使用 [Paint] `paint`，按照 [BoxFit] 算法 `fit`，将 [dart:ui.Image] `image` 绘制到 [Canvas] `canvas` 上的 [Rect] `outputRect` 内：

```dart
void paintImage(ui.Image image, Rect outputRect, Canvas canvas, Paint paint, BoxFit fit) {
  final Size imageSize = Size(image.width.toDouble(), image.height.toDouble());
  final FittedSizes sizes = applyBoxFit(fit, imageSize, outputRect.size);
  final Rect inputSubrect = Alignment.center.inscribe(sizes.source, Offset.zero & imageSize);
  final Rect outputSubrect = Alignment.center.inscribe(sizes.destination, outputRect);
  canvas.drawImageRect(image, inputSubrect, outputSubrect, paint);
}
```

{@end-tool}

另请参阅：

- [FittedBox]，一个将此算法应用于另一个组件的组件。
- [paintImage]，一个将此算法应用于图像绘制的函数。
- [DecoratedBox]、[BoxDecoration] 和 [DecorationImage]，三者共同在组件层提供了对 [paintImage] 的访问。
