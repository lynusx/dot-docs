---
title: HSLColor
slug: HSLColor-class
---

使用 [alpha]、[hue]、[saturation] 和 [lightness] 表示的一种颜色。

[HSLColor] 是在一个基于人类对彩色光感知的参数空间中表示的。这种表示方式对某些颜色计算（例如混合光的颜色）很有用，因为按红、绿、蓝通道进行插值和取色并不总能得到符合直觉的结果。

HSL 是一种感知型颜色模型：完全饱和的颜色在概念上分布在一个亮度为 0.5 的圆环上，亮度为 0.0 表示完全黑色，亮度为 1.0 表示完全白色。当亮度从 0.5 增加或降低时，表观饱和度会相应成比例地降低（即使 [saturation] 参数本身并未改变）。

另请参阅：

- [HSVColor]，一种使用基于人类对颜料（例如涂料和打印机墨水）感知的色彩空间的颜色。
- [HSV and HSL](https://en.wikipedia.org/wiki/HSL_and_HSV) 维基百科文章，此实现即基于该文章。

## 构造函数

### fromAHSL

```dart
const HSLColor.fromAHSL(
  double alpha,
  double hue,
  double saturation,
  double lightness,
)
```

创建一种颜色。

所有参数都必须处于各自的取值范围内。各参数取值范围的说明请参见对应字段。

### fromColor

```dart
HSLColor.fromColor(Color color)
```

从 RGB [Color] 创建一个 [HSLColor]。

由于浮点数精度限制，此构造函数得到的结果不一定能通过 [toColor] 完全还原为原始颜色。

## 静态方法

### lerp

```dart
HSLColor? lerp(HSLColor? a, HSLColor? b, double t)
```

在两个 HSLColor 之间进行线性插值。

插值时会分别对 [alpha]、[hue]、[saturation] 和 [lightness] 通道进行插值，这通常比 [Color.lerp]（分别对红、绿、蓝通道插值）产生更悦目的效果。

如果其中一个颜色为 null，此函数会从另一个颜色的透明实例开始进行线性插值。这通常比从 [Colors.transparent]（`const Color(0x00000000)`）开始插值更好，因为后者会从透明的红色开始插值，并循环经过各个色相以匹配目标颜色，而不管目标颜色的色相实际是什么。

`t` 参数表示在时间线上的位置：0.0 表示插值尚未开始，返回 `a`（或等价于 `a` 的值）；1.0 表示插值已经完成，返回 `b`（或等价于 `b` 的值）；介于两者之间的值表示插值处于 `a` 与 `b` 之间时间线上的相应位置。插值可以外推到 0.0 和 1.0 之外，因此负值和大于 1.0 的值都是合法的（例如 [Curves.elasticInOut] 等曲线就很容易产生这类值）。

超出各通道合法范围的值会被截断。

`t` 的值通常来自 [Animation<double>]，例如 [AnimationController]。

## 实例属性

### alpha

Alpha 值，范围为 0.0 到 1.0，描述颜色的透明度。0.0 表示完全透明，1.0 表示完全不透明。

### hue

色相，范围为 0.0 到 360.0，描述所表示的是光谱中的哪种颜色。0.0 表示红色，360.0 同样表示红色。介于两者之间的值会经过 RGB 可表示的所有色相。可以将其理解为在光源前放置的滤色片的选择。

### lightness

亮度，范围为 0.0 到 1.0，描述颜色有多明亮。0.0 表示黑色，1.0 表示白色。可以将其理解为滤色片背后光源的强度。随着亮度接近 0.5，颜色会变得更亮、看起来更饱和；超过 0.5 后，颜色开始变得不那么饱和，并在 1.0 时趋近白色。

### saturation

饱和度，范围为 0.0 到 1.0，描述颜色有多鲜艳。0.0 表示灰色调（即没有色彩），1.0 表示该色相所能达到的最鲜艳程度。可以将其理解为光源前滤色片的纯度。

## 实例方法

### toColor

```dart
Color toColor()
```

以 RGB 形式返回此 HSL 颜色。

### withAlpha

```dart
HSLColor withAlpha(double alpha)
```

返回此颜色的一个副本，其 alpha 参数替换为给定值。

### withHue

```dart
HSLColor withHue(double hue)
```

返回此颜色的一个副本，其 [hue] 参数替换为给定值。

### withLightness

```dart
HSLColor withLightness(double lightness)
```

返回此颜色的一个副本，其 [lightness] 参数替换为给定值。

### withSaturation

```dart
HSLColor withSaturation(double saturation)
```

返回此颜色的一个副本，其 [saturation] 参数替换为给定值。
