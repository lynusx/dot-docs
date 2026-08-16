---
title: ColorSwatch
slug: ColorSwatch-class
---

一种颜色，拥有一张由相关颜色组成的小表，称为 “色板”（swatch）。

该表通过 `T` 类型的键值来访问。

另请参阅：

- [MaterialColor] 和 [MaterialAccentColor]，定义了 Material Design 的主色和强调色色板。
- [Colors]，定义了所有标准的 Material Design 颜色。

## 构造函数

### new

```dart
const ColorSwatch(super.primary, Map<T, Color> _swatch)
```

创建一种颜色，拥有一张由相关颜色组成的小表，称为 “色板”。

`primary` 参数应为色板中某个值的 32 位 ARGB 值，与传给该颜色对应的 [Color.new] 构造函数的值相同，也就是 [value] 所暴露的值。（这与色板中任何颜色的键不同。）

## 静态方法

### lerp

```dart
ColorSwatch<T>? lerp(ColorSwatch<T>? a, ColorSwatch<T>? b, double t)
```

在两个 [ColorSwatch] 之间进行线性插值。

它委托给 [Color.lerp] 来对色板中的各个颜色进行插值。

如果其中一个颜色为 null，此函数会从另一个颜色的透明实例开始进行线性插值。

`t` 参数表示在时间线上的位置：0.0 表示插值尚未开始，返回 `a`（或等价于 `a` 的值）；1.0 表示插值已经完成，返回 `b`（或等价于 `b` 的值）；介于两者之间的值表示插值处于 `a` 与 `b` 之间时间线上的相应位置。插值可以外推到 0.0 和 1.0 之外，因此负值和大于 1.0 的值都是合法的（例如 [Curves.elasticInOut] 等曲线就很容易产生这类值）。每个通道都会被限制在 0 到 255 的范围内。

`t` 的值通常来自 [Animation<double>]，例如 [AnimationController]。

## 实例属性

### keys

无 setter
返回可用于访问 operator[] 的合法键。

## 操作符

### []

```dart
Color? operator [](T key)
```

返回色板表中的一个元素。
