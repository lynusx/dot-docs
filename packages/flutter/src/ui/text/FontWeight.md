---
title: FontWeight
slug: FontWeight-class
---

用于绘制文本的字形粗细。

取值必须在 1 到 1000 之间。

字体通常按 9 级刻度分配字重，出于历史原因，使用 100 到 900 命名。在 Flutter 中，这些字重命名为 `w100` 到 `w900`，通常具有以下含义：

- [w100]：Thin（极细），最细的字重。

- [w200]：Extra light（特细）。

- [w300]：Light（细）。

- [w400]：Normal（常规）。常量 [FontWeight.normal] 是此值的别名。

- [w500]：Medium（中等）。

- [w600]：Semi-bold（半粗）。

- [w700]：Bold（粗体）。常量 [FontWeight.bold] 是此值的别名。

- [w800]：Extra-bold（特粗）。

- [w900]：Black（最粗），最粗的字重。

例如，名为 "Roboto Medium" 的字体通常会以字体名 "Roboto"、字重 [FontWeight.w500] 的形式暴露出来。

一些现代字体支持以任意增量调整字重。使用这些字体时，应用可以指定使用预定义值之外的其他值构造的 [FontWeight] 实例。对这些字体而言，[FontWeight] 会设置 `wght` 轴的值（与使用 [FontVariation.weight] 显式设置该属性产生相同的结果）。

## 构造函数

### new

```dart
const FontWeight(int value)
```

创建一个 [FontWeight] 对象，可添加到 [TextStyle] 中以选择字体字形的粗细。

## 静态属性

### bold

一个常用的、比 normal 更粗的字重。

### normal

默认字重。

### values

所有字重组成的列表。

### w100

Thin（极细），最细的字重。

### w200

Extra-light（特细）。

### w300

Light（细）。

### w400

Normal / regular / plain（常规）。

### w500

Medium（中等）。

### w600

Semi-bold（半粗）。

### w700

Bold（粗体）。

### w800

Extra-bold（特粗）。

### w900

Black（最粗），最粗的字重。

## 静态方法

### lerp

```dart
FontWeight? lerp(FontWeight? a, FontWeight? b, double t)
```

在两个字重之间进行线性插值。

如果 `a` 和 `b` 都为空，此方法将返回空；否则，`a` 或 `b` 中任何为空的值都会被视为等价于 [normal]（即 [w400]）。

`t` 参数表示时间线上的位置：0.0 表示插值尚未开始，返回 `a`（或与 `a` 等价的值）；1.0 表示插值已经完成，返回 `b`（或与 `b` 等价的值）；介于两者之间的值表示插值处于 `a` 与 `b` 之间时间线上的相应位置。插值可以外推到 0.0 到 1.0 的范围之外，因此负值和大于 1.0 的值也是合法的（例如使用 [Curves.elasticInOut] 这类曲线就很容易产生这样的值）。结果会被限制在 [w100] 到 [w900] 的范围内。

`t` 的取值通常来自 [Animation\<double\>]，例如 [AnimationController]。

## 实例属性

### index

无设置器（no setter）
此字重编码后的整数值。

### value

此字重的粗细数值。
