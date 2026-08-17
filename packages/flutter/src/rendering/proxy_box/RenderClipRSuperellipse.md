---
title: RenderClipRSuperellipse
slug: RenderClipRSuperellipse-class
---

使用圆角超椭圆裁剪其子组件。

默认情况下，[RenderClipRSuperellipse] 使用自身边界作为裁剪的基础矩形，但可以通过自定义 [clipper] 来定制裁剪区域的大小和位置。

命中测试基于该 RSuperellipse 的边界框进行。

## 构造函数

### new

```dart
RenderClipRSuperellipse({
  RenderBox? child,
  BorderRadiusGeometry borderRadius = BorderRadius.zero,
  CustomClipper<T>? clipper,
  Clip clipBehavior,
  TextDirection? textDirection,
})
```

创建一个圆角超椭圆裁剪。

[borderRadius] 默认为 [BorderRadius.zero]，即一个直角矩形。

如果 [clipBehavior] 为 [Clip.none]，则不应用任何裁剪。

## 实例属性

### borderRadius

无设置器
圆角的边框半径。

该值会被限制，使水平和垂直方向的半径之和不超过宽度/高度。

如果 [clipper] 不为 null，此值会被忽略。

### textDirection

无设置器
用于解析 [borderRadius] 的文本方向。
