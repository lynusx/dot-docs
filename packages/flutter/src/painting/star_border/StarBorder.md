---
title: StarBorder
slug: StarBorder-class
---

一个在所应用组件的矩形范围内适配星形或多边形边框的边框。

通常与 [ShapeDecoration] 搭配使用来绘制多边形或星形边框。

{@tool dartpad}
这个示例既是一个用法示例，也是一个用于确定 [StarBorder] 参数的探索工具。生成的代码可以直接复制粘贴到你的应用中。[Container] 只是众多接受 [ShapeBorder] 的组件之一，[Dialog]、[OutlinedButton]、[ElevatedButton] 等都可以用 [ShapeBorder] 来定形。

** See code in examples/api/lib/painting/star_border/star_border.0.dart **
{@end-tool}

另请参阅：

- [BorderSide]，用于描述形状边缘的绘制方式。

## 构造函数

### new

```dart
const StarBorder({
  BorderSide side,
  double points = 5,
  double innerRadiusRatio = 0.4,
  double pointRounding = 0,
  double valleyRounding = 0,
  double rotation = 0,
  double squash = 0,
})
```

创建一个 const 星形边框，星形具有给定数量的 [points]（星角）。

### polygon

```dart
const StarBorder.polygon({
  BorderSide side,
  double sides = 5,
  double pointRounding = 0,
  double rotation = 0,
  double squash = 0,
})
```

创建一个 const 多边形边框，具有给定数量的 [sides]（边数）。

## 实例属性

### innerRadiusRatio

no setter
星形内半径与外半径的比值。

使用 [StarBorder] 制作星形时，这是内半径与外半径的比值。如果该值为 1，内半径就等于外半径。

对于使用 [StarBorder.polygon] 创建的多边形，读取此值会返回该多边形的内切圆半径（内切于多边形的圆的半径）。

星形默认值为 0.4，取值范围必须在 0 到 1 之间（含两端）。

### pointRounding

星形尖角或多边形拐角的圆润程度。

这是一个介于 0 和 1 之间的值，描述尖角或拐角的圆润程度。0 表示不做圆化处理（尖锐拐角），1 表示整个尖角或拐角都是圆的一部分。

默认值为 0。[pointRounding] 与 [valleyRounding] 之和必须小于或等于 1。

### points

该星形的尖角数，或多边形的边数。

这是一个浮点数：如果不是整数，会额外添加一个比其他尖角或拐角短的星角或拐角来完成整个形状。只有整数值才会得到对称的形状（这使得尖角数量可以实现平滑动画）。

对于用 [StarBorder] 创建的星形，这是星形上的尖角数量。对于用 [StarBorder.polygon] 创建的多边形，这是多边形的边数。

必须大于或等于 2。

### rotation

no setter
围绕形状中心顺时针旋转的角度。

旋转发生在应用 [squash] 效果之前，因此你可以精细调整星形尖角或多边形拐角的起始位置。

默认值为 0，表示第一个尖角或拐角朝上。

### squash

所依附组件的宽高比在多大程度上会被采用。

如果 [squash] 非零，该边框会匹配其所依附组件的边界框的宽高比，这可能会带来一种被压扁的外观。

[squash] 参数可以控制该边框在多大程度上采用这个宽高比。

值为 0 表示该边框会以边界矩形较短一边的尺寸，以正方形宽高比绘制，忽略组件本身的宽高比；值为 1 表示会以组件的宽高比绘制。如果组件本身就是正方形，[squash] 的取值不会产生任何效果。

默认值为 0，取值范围必须在 0 到 1 之间（含两端）。

### valleyRounding

星形内侧拐角的圆润程度。

这是一个介于 0 和 1 之间的值，描述星形内侧拐角（各尖角之间的"谷"）的圆润程度。0 表示不做圆化处理（尖锐拐角），1 表示整个拐角都是圆的一部分。

默认值为 0。[pointRounding] 与 [valleyRounding] 之和必须小于或等于 1。对于用 [StarBorder.polygon] 创建的多边形，此值始终为 0。
