---
title: MagnifierDecoration
slug: MagnifierDecoration-class
---

放置在 [RawMagnifier] 中的镜片周围的装饰。

另请参阅：

- [Decoration]：[DecoratedBox] 所使用的一种更通用的方案。

## 构造函数

### new

```dart
const MagnifierDecoration({
  double opacity = 1.0,
  List<BoxShadow>? shadows,
  ShapeBorder shape = const RoundedRectangleBorder(),
})
```

构造一个 [MagnifierDecoration]。

默认情况下，[MagnifierDecoration] 是一个矩形放大镜，没有阴影，且完全不透明。

## 实例属性

### opacity

放大镜及其周围装饰的不透明度。

当该值为 1.0 时，放大后的图像会以放大镜的 [shape] 形状显示。当该值小于 1.0 时，放大后的图像是透明的，可以透过它看到未放大的背景。

一般来说，该属性仅在为放大镜制作入场/出场动画时才有用，因为一个透明的放大镜看起来会相当令人困惑。

### shadows

[shape] 所投射的阴影列表。

如果阴影带有偏移，可以考虑将 [RawMagnifier.clipBehavior] 设为 [Clip.hardEdge]（或类似值），以确保阴影不会遮挡放大镜（阴影绘制在放大镜之上）。

如果阴影 _没有_ 偏移，可以考虑改用 [BlurStyle.outer]，从而避免引入裁剪。

如果 [shape] 由一叠边框组成，阴影会依据最后一个边框的边界绘制。

另请参阅：

- [kElevationToShadow]：为 Material 设计定义了一些阴影。这些阴影使用 [BlurStyle.normal]，若要在 [MagnifierDecoration] 中使用，可能需要转换为 [BlurStyle.outer]。

### shape

放大镜的形状以及其周围的轮廓（边框）。

形状可以叠加（使用 `+` 运算符）。此时，放大镜和阴影会依据最后一个形状的外边缘绘制，边框则绘制在最上层。
