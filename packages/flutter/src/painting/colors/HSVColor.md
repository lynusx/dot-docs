---
title: HSVColor
slug: HSVColor-class
---

使用 [alpha]、[hue]、[saturation] 和 [value] 表示的一种颜色。

[HSVColor] 是在一个基于人类对颜料（例如涂料和打印机墨水）颜色感知的参数空间中表示的。这种表示方式对某些颜色计算（例如让色相在各颜色间循环变化）很有用，因为按红、绿、蓝通道进行插值和取色并不总能得到符合直觉的结果。

HSV 颜色空间模拟了不同颜料混合时的感知方式：色相描述使用的是哪种颜料，饱和度描述该颜料的深浅程度，而 value（明度）则类似于向颜料中混入不同分量的黑色或白色颜料。

另请参阅：

- [HSLColor]，一种使用基于人类对彩色光感知的色彩空间的颜色。
- [HSV and HSL](https://en.wikipedia.org/wiki/HSL_and_HSV) 维基百科文章，此实现即基于该文章。

## 构造函数

### fromAHSV

```dart
const HSVColor.fromAHSV(
  double alpha,
  double hue,
  double saturation,
  double value,
)
```

创建一种颜色。

所有参数都必须处于各自的取值范围内。各参数取值范围的说明请参见对应字段。

### fromColor

```dart
HSVColor.fromColor(Color color)
```

从 RGB [Color] 创建一个 [HSVColor]。

由于浮点数精度限制，此构造函数得到的结果不一定能通过 [toColor] 完全还原为原始颜色。

## 静态方法

### lerp

```dart
HSVColor? lerp(HSVColor? a, HSVColor? b, double t)
```

在两个 HSVColor 之间进行线性插值。

插值时会分别对 [alpha]、[hue]、[saturation] 和 [value] 通道进行插值，这通常比 [Color.lerp]（分别对红、绿、蓝通道插值）产生更悦目的效果。

如果其中一个颜色为 null，此函数会从另一个颜色的透明实例开始进行线性插值。这通常比从 [Colors.transparent]（`const Color(0x00000000)`）开始插值更好，因为后者会从透明的红色开始插值，并循环经过各个色相以匹配目标颜色，而不管目标颜色的色相实际是什么。

{@macro dart.ui.shadow.lerp}

超出各通道合法范围的值会被截断。

## 实例属性

### alpha

Alpha 值，范围为 0.0 到 1.0，描述颜色的透明度。0.0 表示完全透明，1.0 表示完全不透明。

### hue

色相，范围为 0.0 到 360.0，描述所表示的是光谱中的哪种颜色。0.0 表示红色，360.0 同样表示红色。介于两者之间的值会经过 RGB 可表示的所有色相。可以将其理解为选择要向颜色中添加哪种颜料。

### saturation

饱和度，范围为 0.0 到 1.0，描述颜色有多鲜艳。0.0 表示灰色调（即没有色彩），1.0 表示该色相所能达到的最鲜艳程度。可以将其理解为添加了多少颜料。

### value

明度（value），范围为 0.0 到 1.0。在此语境下，颜色的 “明度” 描述该颜色有多明亮。0.0 表示黑色，1.0 表示颜色达到最大强度。可以将其理解为，随着明度增加，从颜色中去除黑色的程度。

## 实例方法

### toColor

```dart
Color toColor()
```

以 RGB 形式返回此颜色。

### withAlpha

```dart
HSVColor withAlpha(double alpha)
```

返回此颜色的一个副本，其 [alpha] 参数替换为给定值。

### withHue

```dart
HSVColor withHue(double hue)
```

返回此颜色的一个副本，其 [hue] 参数替换为给定值。

### withSaturation

```dart
HSVColor withSaturation(double saturation)
```

返回此颜色的一个副本，其 [saturation] 参数替换为给定值。

### withValue

```dart
HSVColor withValue(double value)
```

返回此颜色的一个副本，其 [value] 参数替换为给定值。
