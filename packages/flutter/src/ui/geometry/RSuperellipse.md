---
title: RSuperellipse
slug: RSuperellipse-class
---

一个不可变的圆角超椭圆。

圆角超椭圆（不要与标准超椭圆混淆）是一种通过用圆弧替换超椭圆四个弯曲角而形成的形状。（标准）超椭圆遵循公式 x^n + y^n = a^n，当 n > 2 时会产生圆角，但这种圆角往往过于尖锐、突兀。用圆弧替换后，形状会显得更柔和、更自然。

从视觉上看，圆角超椭圆与常见的圆角矩形（[RRect]）相似，但直边与圆角之间的过渡更加平滑。它与 SwiftUI 中采用 `.continuous` 圆角样式的 `RoundedRectangle` 形状非常接近。

## 构造函数

### fromLTRBAndCorners

```dart
RSuperellipse.fromLTRBAndCorners(
  double left,
  double top,
  double right,
  double bottom, {
  Radius topLeft = Radius.zero,
  Radius topRight = Radius.zero,
  Radius bottomRight = Radius.zero,
  Radius bottomLeft = Radius.zero,
})
```

通过左、上、右、下四条边以及 topLeft、topRight、bottomRight、bottomLeft 四个半径构造一个圆角矩形。

四个角的半径默认为 [Radius.zero]，即直角。如果任一半径在 x 或 y 方向为负，调试模式下会触发断言。

### fromLTRBR

```dart
RSuperellipse.fromLTRBR(
  double left,
  double top,
  double right,
  double bottom,
  Radius radius,
)
```

通过左、上、右、下四条边，以及每个角相同的半径构造一个圆角矩形。

如果 `radius` 在 x 或 y 方向为负，调试模式下会触发断言。

### fromLTRBXY

```dart
const RSuperellipse.fromLTRBXY(
  double left,
  double top,
  double right,
  double bottom,
  double radiusX,
  double radiusY,
)
```

通过左、上、右、下四条边，以及沿水平轴和垂直轴各自相同的半径构造一个圆角矩形。

如果 `radiusX` 或 `radiusY` 为负，调试模式下会触发断言。

### fromRectAndCorners

```dart
RSuperellipse.fromRectAndCorners(
  Rect rect, {
  Radius topLeft = Radius.zero,
  Radius topRight = Radius.zero,
  Radius bottomRight = Radius.zero,
  Radius bottomLeft = Radius.zero,
})
```

通过边界框以及 topLeft、topRight、bottomRight、bottomLeft 四个半径构造一个圆角矩形。

四个角的半径默认为 [Radius.zero]，即直角。如果任一半径在 x 或 y 方向为负，调试模式下会触发断言。

### fromRectAndRadius

```dart
RSuperellipse.fromRectAndRadius(Rect rect, Radius radius)
```

通过边界框以及每个角相同的半径构造一个圆角矩形。

如果 `radius` 在 x 或 y 方向为负，调试模式下会触发断言。

### fromRectXY

```dart
RSuperellipse.fromRectXY(Rect rect, double radiusX, double radiusY)
```

通过边界框，以及沿水平轴和垂直轴各自相同的半径构造一个圆角矩形。

如果 `radiusX` 或 `radiusY` 为负，调试模式下会触发断言。

## 静态属性

### zero

所有值均为零的圆角矩形。

## 静态方法

### lerp

```dart
RSuperellipse? lerp(RSuperellipse? a, RSuperellipse? b, double t)
```

在两个圆角超椭圆之间进行线性插值。

如果任意一个参数为空，此函数会用 [RSuperellipse.zero] 代替。

`t` 参数表示时间线上的位置：0.0 表示插值尚未开始，返回 `a`（或与 `a` 等价的值）；1.0 表示插值已经完成，返回 `b`（或与 `b` 等价的值）；介于两者之间的值表示插值处于 `a` 与 `b` 之间时间线上的相应位置。插值可以外推到 0.0 到 1.0 的范围之外，因此负值和大于 1.0 的值也是合法的（例如使用 [Curves.elasticInOut] 这类曲线就很容易产生这样的值）。

`t` 的取值通常来自 [Animation\<double\>]，例如 [AnimationController]。

## 实例方法

### contains

```dart
bool contains(Offset point)
```

判断给定偏移量（假定相对于原点）指定的点是否位于该圆角超椭圆内部。
