---
title: FontVariation
slug: FontVariation-class
---

用于自定义可变字体的一个轴标签和数值。

有些字体是可变字体，能通过改变字体设计轴的值，生成一系列不同的字形样式。

例如：

```dart
const TextStyle(fontVariations: <ui.FontVariation>[ui.FontVariation('slnt', -5.0)])
```

字体变体（font variation）与 [FontFeature] 类所暴露的字体特性（font feature）不同：特性可以离散地启用或禁用，而字体变体提供一条连续的控制轴。

另请参阅：

- <https://learn.microsoft.com/en-us/typography/opentype/spec/dvaraxisreg#registered-axis-tags>，列出了已注册的轴标签。

- <https://docs.microsoft.com/en-us/typography/opentype/spec/otvaroverview>，字体变体技术概览。

## 构造函数

### new

```dart
const FontVariation(String axis, double value)
```

创建一个 [FontVariation] 对象，可添加到 [TextStyle] 中以改变字体的可变属性。

`axis` 是标识设计轴的四字符标签，OpenType 列出了[当前已注册的轴标签](https://docs.microsoft.com/en-us/typography/opentype/spec/dvaraxisreg)。

`value` 是要为该轴设置的值，其具体行为取决于字体如何实现该轴。

### italic

```dart
const FontVariation.italic(double value)
```

可变字体样式。（`ital`）

在正常和斜体之间调整字体字形的样式。

值必须在 0.0（表示正常，即罗马体，对应 [FontStyle.normal]）到 1.0（表示完全斜体，对应 [FontStyle.italic]）之间。

这与 [FontVariation.slant] 不同，后者只是让字符倾斜，而不改变字体样式。

另请参阅：

- <https://learn.microsoft.com/en-us/typography/opentype/spec/dvaraxistag_ital>

### opticalSize

```dart
const FontVariation.opticalSize(double value)
```

光学尺寸优化。（`opzs`）

改变字体的渲染方式，使其针对给定的文本大小进行优化。通常，字体的光学尺寸会根据字号推导得出。

当文本代表某个特定的物理字号时（例如印刷版杂志的文本表示），该字号可能与实际渲染文本所用的字号不对应，此时可以使用此特性。通过显式设置光学尺寸，可以将文本缩放时可能应用的字体变体固定为该文本所代表的尺寸。

此特性也可用于平滑动画。如果某个字体的渲染会随字号调整而变化，那么在对字号做动画时，它可能会显得"抖动"（甚至可以说是"flutter"）。通过设置一个固定的光学尺寸，可以在文本大小动画期间将渲染固定为一种特定样式。

值必须大于零，以磅（point）为单位解读。1 磅等于 1/72 英寸，即 1.333 逻辑像素（96/72）。

另请参阅：

- <https://learn.microsoft.com/en-us/typography/opentype/spec/dvaraxistag_opsz>

### slant

```dart
const FontVariation.slant(double value)
```

可变字体宽度。（`slnt`）

调整字体字形的倾斜角度。

值必须大于 -90.0 且小于 +90.0，表示相对于"正常"（0.0）的角度，以*逆时针*方向的度数表示。

例如，要将字形向前倾斜 45 度，应使用 `FontVariation.slant(-45.0)`。

这与 [FontVariation.italic] 不同，倾斜（slant）只是让字符倾斜，而不改变字体样式。

另请参阅：

- <https://learn.microsoft.com/en-us/typography/opentype/spec/dvaraxistag_slnt>

### weight

```dart
const FontVariation.weight(double value)
```

可变字体字重。（`wght`）

应用应避免直接使用此项，而应通过指定 [FontWeight] 来声明字重，这会隐式设置此属性。但是，如果为此属性提供了值，它会覆盖 [FontWeight]。

调整字体的笔画粗细。

值必须在 1 到 1000 之间，其解读方式应与 [FontWeight] 的取值保持一致。例如，`400` 是"正常"字重，`700` 是"粗体"。

另请参阅：

- <https://learn.microsoft.com/en-us/typography/opentype/spec/dvaraxistag_wght>

### width

```dart
const FontVariation.width(double value)
```

可变字体宽度。（`wdth`）

调整字体字形的宽度。

值必须大于零，没有上限。100.0 代表"正常"宽度，更小的值表示"收缩"，更大的值表示"扩展"。

另请参阅：

- <https://learn.microsoft.com/en-us/typography/opentype/spec/dvaraxistag_wdth>

## 静态方法

### lerp

```dart
FontVariation? lerp(FontVariation? a, FontVariation? b, double t)
```

在两个字体变体之间进行线性插值。

如果这两个变体的轴标签不同，插值会在 t=0.5 时从一个突然切换到另一个；否则会对数值进行插值（参阅 [lerpDouble]）。

该值不会被限制在该轴标签的合法取值范围内，但会被限制在字体变体数值的通用合法范围内（有符号 16.16 定点数的范围）。

`t` 参数表示时间线上的位置：0.0 表示插值尚未开始，返回 `a`（或与 `a` 等价的值）；1.0 表示插值已经完成，返回 `b`（或与 `b` 等价的值）；介于两者之间的值表示插值处于 `a` 与 `b` 之间时间线上的相应位置。插值可以外推到 0.0 到 1.0 的范围之外，因此负值和大于 1.0 的值也是合法的（例如使用 [Curves.elasticInOut] 这类曲线就很容易产生这样的值）。

`t` 的取值通常来自 [Animation\<double\>]，例如 [AnimationController]。

## 实例属性

### axis

标识设计轴的标签。

轴标签必须由 4 个 ASCII 字符组成。

### value

分配给此设计轴的值。

可用值的范围取决于该轴的规范定义。

虽然此属性在该 API 中以 [double]（[binary64](https://en.wikipedia.org/wiki/Double-precision_floating-point_format)）表示，但字体使用定点的 16.16 格式来表示字体变体的值。这意味着实际范围是 -32768.0 到约 32767.999985，理论上两个值之间的最小增量约为 0.000015（1/65536）。

不幸的是，出于技术原因，该值会先被转换为 [binary32 浮点格式](https://en.wikipedia.org/wiki/Single-precision_floating-point_format)，该格式只有 24 位精度。这意味着对于 -256.0 到 256.0 范围之外的值，最小增量会大于 OpenType 技术上所支持的精度。在该范围的极端边缘，最小增量仅约为 ±0.002。
