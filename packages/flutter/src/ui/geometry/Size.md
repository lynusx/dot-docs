---
title: Size
slug: Size-class
---

保存一个二维的浮点尺寸。

可以把它理解为一个相对于原点的 [Offset]。

## 构造函数

### new

```dart
const Size(super.width, super.height)
```

使用给定的 [width] 和 [height] 创建一个 [Size]。

### copy

```dart
Size.copy(Size source)
```

创建一个与另一个 [Size] 值相同的实例。

### fromHeight

```dart
const Size.fromHeight(double height)
```

创建一个具有给定 [height] 且 [width] 为无穷大的 [Size]。

### fromRadius

```dart
const Size.fromRadius(double radius)
```

创建一个正方形的 [Size]，其 [width] 和 [height] 都是给定维度的两倍。

它是一个能容纳给定半径的圆的正方形。

另请参阅：

- [Size.square]，用于创建给定维度的正方形。

### fromWidth

```dart
const Size.fromWidth(double width)
```

创建一个具有给定 [width] 且 [height] 为无穷大的 [Size]。

### square

```dart
const Size.square(double dimension)
```

创建一个正方形的 [Size]，其 [width] 和 [height] 均为给定维度。

另请参阅：

- [Size.fromRadius]，当可用尺寸是圆的半径时，使用它更方便。

## 静态属性

### infinite

[width] 和 [height] 均为无穷大的尺寸。

另请参阅：

- [isInfinite]，用于检查是否有任意维度为无穷大。
- [isFinite]，用于检查两个维度是否都是有限值。

### zero

一个空尺寸，其宽度和高度均为零。

## 静态方法

### lerp

```dart
Size? lerp(Size? a, Size? b, double t)
```

在两个尺寸之间进行线性插值。

如果任意一个尺寸为空，此函数会从 [Size.zero] 开始插值。

`t` 参数表示时间线上的位置：0.0 表示插值尚未开始，返回 `a`（或与 `a` 等价的值）；1.0 表示插值已经完成，返回 `b`（或与 `b` 等价的值）；介于两者之间的值表示插值处于 `a` 与 `b` 之间时间线上的相应位置。插值可以外推到 0.0 到 1.0 的范围之外，因此负值和大于 1.0 的值也是合法的（例如使用 [Curves.elasticInOut] 这类曲线就很容易产生这样的值）。

`t` 的取值通常来自 [Animation\<double\>]，例如 [AnimationController]。

## 实例属性

### aspectRatio

无设置器（no setter）
此尺寸的宽高比。

它返回 [width] 除以 [height] 的结果。

如果 [width] 为零，结果将为零。如果 [height] 为零（且 [width] 不为零），结果将根据 [width] 的符号为 [double.infinity] 或 [double.negativeInfinity]。

另请参阅：

- [AspectRatio]，一个用于为子组件指定特定宽高比的组件。
- [FittedBox]，一个在大多数模式下会尝试在改变子组件尺寸的同时保持其宽高比的组件。

### flipped

无设置器（no setter）
一个 [width] 和 [height] 互换后的 [Size]。

### height

无设置器（no setter）
此尺寸的垂直范围。

### isEmpty

无设置器（no setter）
此尺寸围出的面积是否为零。

负面积视为空。

### longestSide

无设置器（no setter）
[width] 与 [height] 中量级较大的那个。

### shortestSide

无设置器（no setter）
[width] 与 [height] 中量级较小的那个。

### width

无设置器（no setter）
此尺寸的水平范围。

## 实例方法

### bottomCenter

```dart
Offset bottomCenter(Offset origin)
```

由给定偏移量（视为左上角）与此尺寸描述的矩形，其下边缘中点的偏移。

另请参阅 [Rect.bottomCenter]。

### bottomLeft

```dart
Offset bottomLeft(Offset origin)
```

由给定偏移量（视为左上角）与此尺寸描述的矩形，其下边缘与左边缘交点的偏移。

另请参阅 [Rect.bottomLeft]。

### bottomRight

```dart
Offset bottomRight(Offset origin)
```

由给定偏移量（视为左上角）与此尺寸描述的矩形，其下边缘与右边缘交点的偏移。

另请参阅 [Rect.bottomRight]。

### center

```dart
Offset center(Offset origin)
```

由给定偏移量（视为左上角）与此尺寸描述的矩形，其左右边缘中点与上下边缘中点之间中间位置的偏移。

另请参阅 [Rect.center]。

### centerLeft

```dart
Offset centerLeft(Offset origin)
```

由给定偏移量（视为左上角）与此尺寸描述的矩形，其左边缘中点的偏移。

另请参阅 [Rect.centerLeft]。

### centerRight

```dart
Offset centerRight(Offset origin)
```

由给定偏移量（视为左上角）与此尺寸描述的矩形，其右边缘中点的偏移。

另请参阅 [Rect.centerRight]。

### contains

```dart
bool contains(Offset offset)
```

判断给定偏移量（假定相对于此尺寸的左上角）指定的点，是否位于一个此尺寸大小的矩形的左右边缘与上下边缘之间。

矩形包含其上边缘和左边缘，但不包含其下边缘和右边缘。

### topCenter

```dart
Offset topCenter(Offset origin)
```

由给定偏移量（视为左上角）与此尺寸描述的矩形，其上边缘中点的偏移。

另请参阅 [Rect.topCenter]。

### topLeft

```dart
Offset topLeft(Offset origin)
```

由给定 [Offset]（视为左上角）与此 [Size] 描述的矩形，其上边缘与左边缘交点的偏移。

另请参阅 [Rect.topLeft]。

### topRight

```dart
Offset topRight(Offset origin)
```

由给定偏移量（视为左上角）与此尺寸描述的矩形，其上边缘与右边缘交点的偏移。

另请参阅 [Rect.topRight]。

## 操作符

### %

```dart
Size operator %(double operand)
```

取模（求余）运算符。

返回一个 [Size]，其各维度是左操作数（一个 [Size]）除以标量右操作数（一个 [double]）之后的余数。

### *

```dart
Size operator *(double operand)
```

乘法运算符。

返回一个 [Size]，其各维度是左操作数（一个 [Size]）的维度乘以标量右操作数（一个 [double]）的结果。

### +

```dart
Size operator +(Offset other)
```

用于将一个 [Offset] 加到 [Size] 上的二元加法运算符。

返回一个 [Size]：其 [width] 为左操作数（一个 [Size]）的 [width] 与右操作数（一个 [Offset]）的 [Offset.dx] 分量之和，其 [height] 为左操作数的 [height] 与右操作数的 [Offset.dy] 分量之和。

### -

```dart
OffsetBase operator -(OffsetBase other)
```

用于 [Size] 的二元减法运算符。

用一个 [Size] 减去另一个 [Size]，返回描述左操作数比右操作数大多少的 [Offset]。将这个结果 [Offset] 加到作为右操作数的 [Size] 上，会得到一个与作为左操作数的 [Size] 相等的 [Size]。（也就是说，如果 `sizeA - sizeB -> offsetA`，那么 `offsetA + sizeB -> sizeA`）

用一个 [Offset] 减去 [Size]，返回的 [Size] 比原 [Size] 操作数小，小的幅度由 [Offset] 操作数给出。换句话说，返回的 [Size] 的 [width] 是左操作数的 [width] 减去右操作数的 [Offset.dx] 分量，[height] 是左操作数的 [height] 减去右操作数的 [Offset.dy] 分量。

### /

```dart
Size operator /(double operand)
```

除法运算符。

返回一个 [Size]，其各维度是左操作数（一个 [Size]）的维度除以标量右操作数（一个 [double]）的结果。

### ==

```dart
bool operator ==(Object other)
```

重写（override）
比较两个 Size 是否相等。

### ~/

```dart
Size operator ~/(double operand)
```

整除（截断）运算符。

返回一个 [Size]，其各维度是左操作数（一个 [Size]）的维度除以标量右操作数（一个 [double]）后向零取整的结果。
