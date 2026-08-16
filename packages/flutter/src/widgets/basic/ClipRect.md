---
title: ClipRect
slug: ClipRect-class
---

一个使用矩形裁剪其子组件的组件。

默认情况下，[ClipRect] 会阻止其子组件在其边界之外绘制，但裁剪矩形的大小和位置可以通过自定义 [clipper] 来定制。

[ClipRect] 通常与以下这些组件搭配使用，这些组件常常会在其边界之外绘制：

- [CustomPaint]
- [CustomSingleChildLayout]
- [CustomMultiChildLayout]
- [Align] 和 [Center]（例如，当 [Align.widthFactor] 或 [Align.heightFactor] 小于 1.0 时）。
- [OverflowBox]
- [SizedOverflowBox]

{@tool snippet}

例如，通过将 [ClipRect] 与 [Align] 结合使用，可以只显示一张 [Image] 的上半部分：

```dart
ClipRect(
  child: Align(
    alignment: Alignment.topCenter,
    heightFactor: 0.5,
    child: Image.network(userAvatarUrl),
  ),
)
```

{@end-tool}

另请参阅：

- [CustomClipper]，了解如何创建自定义裁剪的信息。
- [ClipRRect]，用于实现带圆角的裁剪。
- [ClipOval]，用于实现椭圆形裁剪。
- [ClipPath]，用于实现任意形状的裁剪。

## 构造函数

### new

```dart
const ClipRect({
  Key? key,
  CustomClipper<Rect>? clipper,
  Clip clipBehavior = Clip.hardEdge,
  Widget? child,
})
```

创建一个矩形裁剪。

如果 [clipper] 为 null，裁剪区域将与子组件的布局大小和位置一致。

如果 [clipBehavior] 为 [Clip.none]，则不会应用任何裁剪。

## 实例属性

### clipBehavior

{@macro flutter.rendering.ClipRectLayer.clipBehavior}

默认为 [Clip.hardEdge]。

### clipper

如果非 null，决定使用哪种裁剪方式。
