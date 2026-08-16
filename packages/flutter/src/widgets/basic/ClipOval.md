---
title: ClipOval
slug: ClipOval-class
---

一个使用椭圆裁剪其子组件的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=vzWWDO6whIM}

默认情况下，会在其布局尺寸内内接一个轴对齐的椭圆，并阻止子组件在该椭圆之外绘制，但裁剪椭圆的大小和位置可以通过自定义 [clipper] 来定制。

{@tool snippet}

本示例使用椭圆裁剪一张猫的图片。

```dart
ClipOval(
  child: Image.asset('images/cat.png'),
)
```

{@end-tool}

另请参阅：

- [CustomClipper]，了解如何创建自定义裁剪的信息。
- [ClipRect]，用于更高效地实现不带圆角的裁剪。
- [ClipRRect]，用于实现带圆角的裁剪。
- [ClipPath]，用于实现任意形状的裁剪。

## 构造函数

### new

```dart
const ClipOval({
  Key? key,
  CustomClipper<Rect>? clipper,
  Clip clipBehavior = Clip.antiAlias,
  Widget? child,
})
```

创建一个椭圆形裁剪。

如果 [clipper] 为 null，椭圆会内接于子组件的布局大小和位置。

如果 [clipBehavior] 为 [Clip.none]，则不会应用任何裁剪。

## 实例属性

### clipBehavior

{@macro flutter.rendering.ClipRectLayer.clipBehavior}

默认为 [Clip.antiAlias]。

### clipper

如果非 null，决定使用哪种裁剪方式。

该委托返回一个描述椭圆轴对齐外接矩形的矩形。椭圆自身的轴也会是轴对齐的。

如果 [clipper] 委托为 null，则椭圆改为使用该组件的外接矩形（即渲染对象的布局尺寸）。
