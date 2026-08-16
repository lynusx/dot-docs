---
title: ClipRRect
slug: ClipRRect-class
---

一个使用圆角矩形裁剪其子组件的组件。

默认情况下，[ClipRRect] 使用自身边界作为裁剪的基础矩形，但裁剪区域的大小和位置可以通过自定义 [clipper] 来定制。

{@youtube 560 315 https://www.youtube.com/watch?v=eI43jkQkrvs}

{@tool dartpad}
本示例展示了应用于多个容器的各种 [ClipRRect]。

** See code in examples/api/lib/widgets/basic/clip_rrect.0.dart **
{@end-tool}

## 疑难排解

### 为什么我的 [ClipRRect] 子组件没有圆角？

当 [ClipRRect] 比它所包含的子组件更大时，其圆角可能会被绘制在意料之外的位置。请确保 [ClipRRect] 与其子组件具有相同的边界（可以用 [FittedBox] 缩小 [ClipRRect]，也可以放大子组件）。

{@tool dartpad}
本示例展示了一个为图片添加圆角的 [ClipRRect]。

** See code in examples/api/lib/widgets/basic/clip_rrect.1.dart **
{@end-tool}

另请参阅：

- [CustomClipper]，了解如何创建自定义裁剪的信息。
- [ClipRect]，用于更高效地实现不带圆角的裁剪。
- [ClipRSuperellipse]，一种类似的裁剪形状，在直边与圆角之间过渡更平滑。这种形状与苹果设计语言中常用的圆角矩形非常接近，类似于 SwiftUI 中带有 `.continuous` 圆角样式的 `RoundedRectangle` 形状。
- [ClipOval]，用于实现椭圆形裁剪。
- [ClipPath]，用于实现任意形状的裁剪。

## 构造函数

### new

```dart
const ClipRRect({
  Key? key,
  BorderRadiusGeometry borderRadius = BorderRadius.zero,
  CustomClipper<RRect>? clipper,
  Clip clipBehavior = Clip.antiAlias,
  Widget? child,
})
```

创建一个圆角矩形裁剪。

[borderRadius] 默认为 [BorderRadius.zero]，即一个直角矩形。

如果 [clipper] 非 null，则 [borderRadius] 会被忽略。

如果 [clipBehavior] 为 [Clip.none]，则不会应用任何裁剪。

## 实例属性

### borderRadius

圆角的边框半径。

数值会被限制在合理范围内，使水平和垂直方向的半径之和不超过宽度/高度。

如果 [clipper] 非 null，该值会被忽略。

### clipBehavior

{@macro flutter.rendering.ClipRectLayer.clipBehavior}

默认为 [Clip.antiAlias]。

### clipper

如果非 null，决定使用哪种裁剪方式。
