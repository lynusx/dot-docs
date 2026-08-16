---
title: ClipRSuperellipse
slug: ClipRSuperellipse-class
---

一个使用圆角超椭圆（rounded superellipse）裁剪其子组件的组件。

圆角超椭圆是一种与常见圆角矩形（[ClipRRect]）相似的形状，但在直边与圆角之间的过渡更加平滑。它类似于 SwiftUI 中带有 `.continuous` 圆角样式的 `RoundedRectangle` 形状。从技术上讲，它是通过将超椭圆（也称为拉梅曲线，Lamé curve）的四个角替换为圆弧而创建的。

默认情况下，[ClipRSuperellipse] 使用自身边界作为裁剪的基础矩形，但裁剪区域的大小和位置可以通过自定义 [clipper] 来定制。

另请参阅：

- [CustomClipper]，了解如何创建自定义裁剪的信息。
- [ClipRect]，用于更高效地实现不带圆角的裁剪。
- [ClipRRect]，一种常见的圆角矩形，它是通过将矩形的四个角替换为圆弧而创建的。
- [ClipOval]，用于实现椭圆形裁剪。
- [ClipPath]，用于实现任意形状的裁剪。

## 构造函数

### new

```dart
const ClipRSuperellipse({
  Key? key,
  BorderRadiusGeometry borderRadius = BorderRadius.zero,
  CustomClipper<RSuperellipse>? clipper,
  Clip clipBehavior = Clip.antiAlias,
  Widget? child,
})
```

创建一个圆角超椭圆裁剪。

[borderRadius] 默认为 [BorderRadius.zero]，即一个直角矩形。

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
