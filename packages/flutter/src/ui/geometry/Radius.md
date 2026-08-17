---
title: Radius
slug: Radius-class
---

用于圆形或椭圆形状的半径。

## 构造函数

### circular

```dart
const Radius.circular(double radius)
```

构造一个圆形半径，[x] 和 [y] 会取相同的半径值。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/radius_circular.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/radius_circular_dark.png#gh-dark-mode-only)

### elliptical

```dart
const Radius.elliptical(double x, double y)
```

使用给定的两个半径构造一个椭圆形半径。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/radius_elliptical.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/radius_elliptical_dark.png#gh-dark-mode-only)

## 静态属性

### zero

[x] 和 [y] 值均为零的半径。

可以将 [Radius.zero] 与 [RRect] 或 [RSuperellipse] 搭配使用，得到直角边角。

## 静态方法

### lerp

```dart
Radius? lerp(Radius? a, Radius? b, double t)
```

在两个半径之间进行线性插值。

如果任意一个参数为空，此函数会用 [Radius.zero] 代替。

`t` 参数表示时间线上的位置：0.0 表示插值尚未开始，返回 `a`（或与 `a` 等价的值）；1.0 表示插值已经完成，返回 `b`（或与 `b` 等价的值）；介于两者之间的值表示插值处于 `a` 与 `b` 之间时间线上的相应位置。插值可以外推到 0.0 到 1.0 的范围之外，因此负值和大于 1.0 的值也是合法的（例如使用 [Curves.elasticInOut] 这类曲线就很容易产生这样的值）。

`t` 的取值通常来自 [Animation\<double\>]，例如 [AnimationController]。

## 实例属性

### x

水平轴上的半径值。

### y

垂直轴上的半径值。

## 实例方法

### clamp

```dart
Radius clamp({Radius? minimum, Radius? maximum})
```

返回此 [Radius]，其值被限制在给定的最小和最大 [Radius] 值之间。

`min` 值默认为 `Radius.circular(-double.infinity)`，`max` 值默认为 `Radius.circular(double.infinity)`。

### clampValues

```dart
Radius clampValues({
  double? minimumX,
  double? minimumY,
  double? maximumX,
  double? maximumY,
})
```

返回此 [Radius]，其各维度的值被限制在给定的最小和最大值之间。

`minimumX` 和 `minimumY` 默认为 `-double.infinity`，`maximumX` 和 `maximumY` 默认为 `double.infinity`。

## 操作符

### %

```dart
Radius operator %(double operand)
```

取模（求余）运算符。

返回一个半径，其坐标是左操作数（一个半径）的坐标除以标量右操作数（一个 double）之后的余数。

### *

```dart
Radius operator *(double operand)
```

乘法运算符。

返回一个半径，其坐标是左操作数（一个半径）的坐标乘以标量右操作数（一个 double）的结果。

### +

```dart
Radius operator +(Radius other)
```

二元加法运算符。

返回一个半径，其 [x] 值为两个操作数 [x] 值之和，[y] 值为两个操作数 [y] 值之和。

### -

```dart
Radius operator -()
```

一元取负运算符。

返回一个各分量距离都取负的 Radius。

具有负值的半径在几何上没有意义，但可能作为表达式的一部分出现。例如，对一个 1 像素的半径取负后再加到另一个半径上，等价于从另一个半径中减去 1 像素。

### -

```dart
Radius operator -(Radius other)
```

二元减法运算符。

返回一个半径，其 [x] 值为左操作数的 [x] 减去右操作数的 [x]，[y] 值为左操作数的 [y] 减去右操作数的 [y]。

### /

```dart
Radius operator /(double operand)
```

除法运算符。

返回一个半径，其坐标是左操作数（一个半径）的坐标除以标量右操作数（一个 double）的结果。

### ~/

```dart
Radius operator ~/(double operand)
```

整除（截断）运算符。

返回一个半径，其坐标是左操作数（一个半径）的坐标除以标量右操作数（一个 double）后向零取整的结果。
