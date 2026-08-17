---
title: RRect
slug: RRect-class
---

一个不可变的圆角矩形，四个角可以分别指定不同的半径。

## 构造函数

### fromLTRBAndCorners

```dart
RRect.fromLTRBAndCorners(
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
RRect.fromLTRBR(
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
const RRect.fromLTRBXY(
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
RRect.fromRectAndCorners(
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
RRect.fromRectAndRadius(Rect rect, Radius radius)
```

通过边界框以及每个角相同的半径构造一个圆角矩形。

如果 `radius` 在 x 或 y 方向为负，调试模式下会触发断言。

### fromRectXY

```dart
RRect.fromRectXY(Rect rect, double radiusX, double radiusY)
```

通过边界框，以及沿水平轴和垂直轴各自相同的半径构造一个圆角矩形。

如果 `radiusX` 或 `radiusY` 为负，调试模式下会触发断言。

## 静态属性

### zero

所有值均为零的圆角矩形。

## 静态方法

### lerp

```dart
RRect? lerp(RRect? a, RRect? b, double t)
```

在两个圆角矩形之间进行线性插值。

如果任意一个参数为空，此函数会用 [RRect.zero] 代替。

`t` 参数表示时间线上的位置：0.0 表示插值尚未开始，返回 `a`（或与 `a` 等价的值）；1.0 表示插值已经完成，返回 `b`（或与 `b` 等价的值）；介于两者之间的值表示插值处于 `a` 与 `b` 之间时间线上的相应位置。插值可以外推到 0.0 到 1.0 的范围之外，因此负值和大于 1.0 的值也是合法的（例如使用 [Curves.elasticInOut] 这类曲线就很容易产生这样的值）。

`t` 的取值通常来自 [Animation\<double\>]，例如 [AnimationController]。

## 实例方法

### contains

```dart
bool contains(Offset point)
```

判断给定偏移量（假定相对于原点）指定的点是否位于该圆角矩形内部。

首次在某个特定 [RRect] 实例上调用此方法时，可能会分配（并缓存）一份半径归一化后的对象副本。使用此方法时，应优先复用已有的 [RRect]，而不是每次都重新创建对象。
