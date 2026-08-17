---
title: Color
slug: Color-class
---

一个 ARGB 格式的不可变颜色值。

以 [Flutter 徽标](https://flutter.dev/brand)中的浅青色为例。它完全不透明，红色 [r] 通道值为 `0.2588`（8 位表示为 `0x42` 即 `66`），绿色 [g] 通道值为 `0.6471`（8 位表示为 `0xA5` 即 `165`），蓝色 [b] 通道值为 `0.9608`（8 位表示为 `0xF5` 即 `245`）。用常见的 [CSS 十六进制颜色语法](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color)表示 RGB 颜色值，就是 `#42A5F5`。

以下是几种构造方式：

```dart
const Color c1 = Color.from(alpha: 1.0, red: 0.2588, green: 0.6471, blue: 0.9608);
const Color c2 = Color(0xFF42A5F5);
const Color c3 = Color.fromARGB(0xFF, 0x42, 0xA5, 0xF5);
const Color c4 = Color.fromARGB(255, 66, 165, 245);
const Color c5 = Color.fromRGBO(66, 165, 245, 1.0);
```

如果使用 [Color.new] 时遇到颜色似乎完全没有绘制出来的问题，请检查是否指定了完整的 8 位十六进制数字。如果只指定了 6 位，前两位会被当作零处理，意味着完全透明：

```dart
const Color c1 = Color(0xFFFFFF); // 完全透明的白色（不可见）
const Color c2 = Color(0xFFFFFFFF); // 完全不透明的白色（可见）

// 或者使用基于 double 的通道值：
const Color c3 = Color.from(alpha: 1.0, red: 1.0, green: 1.0, blue: 1.0);
```

[Color] 的颜色分量以浮点值存储。如果不希望使用 `operator==` 提供的字面值相等比较，需要格外注意。要在 Flutter 测试中判断相等，可考虑使用 [`isSameColorAs`][]。

另请参阅：

- [Colors](https://api.flutter.dev/flutter/material/Colors-class.html)，定义了 Material Design 规范中的颜色。
- [`isSameColorAs`][]，一个用于在检查 [Color] 相等性时处理浮点误差的 Matcher。

[`isSameColorAs`]: https://api.flutter.dev/flutter/flutter_test/isSameColorAs.html

## 构造函数

### new

```dart
const Color(int value)
```

从一个 [int] 的低 32 位构造一个 [ColorSpace.sRGB] 颜色。

这些位按以下方式解读：

- 第 24-31 位是 alpha 值。
- 第 16-23 位是红色值。
- 第 8-15 位是绿色值。
- 第 0-7 位是蓝色值。

换句话说，如果 AA 是十六进制的 alpha 值，RR 是十六进制的红色值，GG 是十六进制的绿色值，BB 是十六进制的蓝色值，一个颜色可以表示为 `Color(0xAARRGGBB)`。

例如，要得到一个完全不透明的橙色，可以使用 `const Color(0xFFFF9000)`（`FF` 是 alpha，`FF` 是红色，`90` 是绿色，`00` 是蓝色）。

{@template dart.ui.Color.componentsStoredAsFloatingPoint}

> [!NOTE] > 每个颜色都以浮点颜色分量的形式存储，每个分量的最终值都是通过存储 `c / 255` 来近似的，其中 `c` 是四个分量（alpha、red、green、blue）之一。
> {@endtemplate}

### from

```dart
const Color.from({
  required double alpha,
  required double red,
  required double green,
  required double blue,
  ColorSpace colorSpace = ColorSpace.sRGB,
})
```

使用浮点颜色分量构造一个颜色。

浮点颜色分量支持任意位深，其值相对于 [ColorSpace] 参数来解读。

## 示例

```dart
// Fully opaque maximum red color
const Color c1 = Color.from(alpha: 1.0, red: 1.0, green: 0.0, blue: 0.0);

// Partially transparent moderately blue and green color
const Color c2 = Color.from(alpha: 0.5, red: 0.0, green: 0.5, blue: 0.5);

// Fully transparent color
const Color c3 = Color.from(alpha: 0.0, red: 0.0, green: 0.0, blue: 0.0);
```

### fromARGB

```dart
const Color.fromARGB(int a, int r, int g, int b)
```

从四个整数的低 8 位构造一个 sRGB 颜色。

- `a` 是 alpha 值，0 表示透明，255 表示完全不透明。
- `r` 是 [red]，取值范围 0 到 255。
- `g` 是 [green]，取值范围 0 到 255。
- `b` 是 [blue]，取值范围 0 到 255。

超出范围的值会通过对 255 取模纳入范围内。

另请参阅 [fromRGBO]，它以浮点值形式接收 alpha 值。

{@macro dart.ui.Color.componentsStoredAsFloatingPoint}

### fromRGBO

```dart
const Color.fromRGBO(int r, int g, int b, double opacity)
```

从红、绿、蓝和不透明度创建一个 sRGB 颜色，类似于 CSS 中的 `rgba()`。

- `r` 是 [red]，取值范围 0 到 255。
- `g` 是 [green]，取值范围 0 到 255。
- `b` 是 [blue]，取值范围 0 到 255。
- `opacity` 是此颜色的 alpha 通道，以 double 表示，0.0 表示透明，1.0 表示完全不透明。

超出范围的值会通过对 255 取模纳入范围内。

另请参阅 [fromARGB]，它以整数值形式接收不透明度。

{@macro dart.ui.Color.componentsStoredAsFloatingPoint}

## 静态方法

### alphaBlend

```dart
Color alphaBlend(Color foreground, Color background)
```

将前景色作为一个透明颜色叠加到背景色之上，返回合成后的颜色。

此方法使用标准的 alpha 混合（"SRC over DST"）规则，由两种颜色生成一个混合颜色。当两个形状相同但相互叠加的纯色对象需要避免不必要的 alpha 混合合成操作时，可以用此方法作为性能优化手段：直接用合成后的颜色绘制一个对象即可。

### getAlphaFromOpacity

```dart
int getAlphaFromOpacity(double opacity)
```

返回与给定 [opacity] 值对应的 alpha 值。

[opacity] 值不能为空。

### lerp

```dart
Color? lerp(Color? x, Color? y, double t)
```

在两个颜色之间进行线性插值。

此方法旨在追求速度，因此结果可能不够美观。可以考虑使用 [HSVColor]，或编写自定义的颜色插值逻辑。

如果任意一个颜色为空，此函数会从另一个颜色的透明版本开始插值。这通常比从 [material.Colors.transparent]（`const Color(0x00000000)`，特指透明的*黑色*）开始插值更合适。

`t` 参数表示时间线上的位置：0.0 表示插值尚未开始，返回 `a`（或与 `a` 等价的值）；1.0 表示插值已经完成，返回 `b`（或与 `b` 等价的值）；介于两者之间的值表示插值处于 `a` 与 `b` 之间时间线上的相应位置。插值可以外推到 0.0 到 1.0 的范围之外，因此负值和大于 1.0 的值也是合法的（例如使用 [Curves.elasticInOut] 这类曲线就很容易产生这样的值）。每个通道都会被限制在 0 到 255 的范围内。

`t` 的取值通常来自 [Animation\<double\>]，例如 [AnimationController]。

如果两个颜色处于不同的色彩空间，会先将两者都转换到更宽的色域色彩空间，再进行插值，结果也会处于该更宽色域的色彩空间。例如，在一个 sRGB 颜色和一个 Display P3 颜色之间插值，会得到一个 Display P3 结果。

## 实例属性

### a

此颜色的 alpha 通道。

### alpha

无设置器（no setter）
此颜色的 alpha 通道，以 8 位值表示。

值为 0 表示此颜色完全透明，值为 255 表示此颜色完全不透明。

### b

此颜色的蓝色通道。

### blue

无设置器（no setter）
此颜色的蓝色通道，以 8 位值表示。

### colorSpace

此颜色的色彩空间。

### g

此颜色的绿色通道。

### green

无设置器（no setter）
此颜色的绿色通道，以 8 位值表示。

### opacity

无设置器（no setter）
此颜色的 alpha 通道，以 double 表示。

值为 0.0 表示此颜色完全透明，值为 1.0 表示此颜色完全不透明。

### r

此颜色的红色通道。

### red

无设置器（no setter）
此颜色的红色通道，以 8 位值表示。

### value

无设置器（no setter）
表示此颜色的一个 32 位值。

此获取器只是一个*占位实现（stub）*，建议改用显式的 [toARGB32] 方法。

## 实例方法

### computeLuminance

```dart
double computeLuminance()
```

返回一个介于 0（最暗）到 1（最亮）之间的亮度值。

它表示该颜色的相对亮度。此值的计算开销较大。

参阅 <https://en.wikipedia.org/wiki/Relative_luminance>。

### toARGB32

```dart
int toARGB32()
```

返回表示此颜色的一个 32 位值。

返回值与默认构造函数（[Color.new]）兼容，但由于[数值转换存在误差](https://en.wikipedia.org/wiki/Floating-point_error_mitigation)，*不*保证会得到完全相同的颜色。

与单独访问对应的浮点通道（[a]、[r]、[g]、[b]）不同，此方法是刻意*有损*的，它使用 `(channel * 255.0).round().clamp(0, 255)` 对每个通道进行缩放。

虽然此方法便于存储为 32 位整数值，但在需要更高精度的场景中，应优先分别访问各个通道（并以 double 形式存储）。

各位按以下方式分配：

- 第 24-31 位表示 [a] 通道，为 8 位无符号整数。
- 第 16-23 位表示 [r] 通道，为 8 位无符号整数。
- 第 8-15 位表示 [g] 通道，为 8 位无符号整数。
- 第 0-7 位表示 [b] 通道，为 8 位无符号整数。

> [!WARNING] > 此获取器返回的值，是通过 [toARGB32] 方法将浮点分量值（例如 `0.5`）隐式转换为对应的 8 位值得到的；由于浮点运算的复杂性，该返回值在不同平台或不同执行之间不保证保持稳定。

### withAlpha

```dart
Color withAlpha(int a)
```

返回一个新颜色，与此颜色相同，但 alpha 通道替换为 `a`（取值范围 0 到 255）。

超出范围的值会产生意料之外的效果。

### withBlue

```dart
Color withBlue(int b)
```

返回一个新颜色，与此颜色相同，但蓝色通道替换为 `b`（取值范围 0 到 255）。

超出范围的值会产生意料之外的效果。

### withGreen

```dart
Color withGreen(int g)
```

返回一个新颜色，与此颜色相同，但绿色通道替换为 `g`（取值范围 0 到 255）。

超出范围的值会产生意料之外的效果。

### withOpacity

```dart
Color withOpacity(double opacity)
```

返回一个新颜色，与此颜色相同，但 alpha 通道替换为给定的 `opacity`（取值范围 0.0 到 1.0）。

超出范围的值会产生意料之外的效果。

### withRed

```dart
Color withRed(int r)
```

返回一个新颜色，与此颜色相同，但红色通道替换为 `r`（取值范围 0 到 255）。

超出范围的值会产生意料之外的效果。

### withValues

```dart
Color withValues({
  double? alpha,
  double? red,
  double? green,
  double? blue,
  ColorSpace? colorSpace,
})
```

返回一个新颜色，更新了给定的各个分量。

每个分量（[alpha]、[red]、[green]、[blue]）都表示一个浮点值；详情及示例参阅 [Color.from]。

如果提供了 [colorSpace] 且与当前色彩空间不同，会先更新各分量值，再将其转换到给定的 [ColorSpace]。

示例：

```dart
import 'dart:ui';
/// Create a color with 50% opacity.
Color makeTransparent(Color color) => color.withValues(alpha: 0.5);
```
