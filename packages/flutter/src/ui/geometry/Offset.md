---
title: Offset
slug: Offset-class
---

一个不可变的二维浮点偏移量。

一般来说，Offset 可以从两个角度理解：

1. 表示笛卡尔空间中的一个点，与某个单独维护的原点相距一定距离。例如，在 [RenderBox] 协议中，子组件的左上角位置通常表示为相对于父盒左上角的一个 [Offset]。

2. 作为一个可以应用到坐标上的向量。例如，在绘制 [RenderObject] 时，父级会传入一个相对于屏幕原点的 [Offset]，子级可将其与自身子组件的偏移量相加，从而得到从屏幕原点到每个子组件的 [Offset]。

由于某个特定的 [Offset] 可能在某一时刻按第一种含义理解，之后又按第二种含义理解，这两种含义共用同一个类来表示。

另请参阅：

- [Size]，表示描述矩形尺寸的向量。

## 构造函数

### new

```dart
const Offset(super.dx, super.dy)
```

创建一个偏移量。第一个参数设置水平分量 [dx]，第二个参数设置垂直分量 [dy]。

### fromDirection

```dart
Offset.fromDirection(double direction, [double distance = 1.0])
```

根据 [direction]（方向）和 [distance]（距离）创建一个偏移量。

方向以弧度表示，从 x 轴正方向顺时针度量。

`distance` 可以省略，此时会创建一个单位向量（distance = 1.0）。

## 静态属性

### infinite

x、y 分量均为无穷大的偏移量。

另请参阅：

- [isInfinite]，用于检查是否有任意分量为无穷大。
- [isFinite]，用于检查两个分量是否都是有限值。

### zero

量级为零的偏移量。

可用它表示某个坐标空间的原点。

## 静态方法

### lerp

```dart
Offset? lerp(Offset? a, Offset? b, double t)
```

在两个偏移量之间进行线性插值。

如果任意一个偏移量为空，此函数会从 [Offset.zero] 开始插值。

`t` 参数表示时间线上的位置：0.0 表示插值尚未开始，返回 `a`（或与 `a` 等价的值）；1.0 表示插值已经完成，返回 `b`（或与 `b` 等价的值）；介于两者之间的值表示插值处于 `a` 与 `b` 之间时间线上的相应位置。插值可以外推到 0.0 到 1.0 的范围之外，因此负值和大于 1.0 的值也是合法的（例如使用 [Curves.elasticInOut] 这类曲线就很容易产生这样的值）。

`t` 的取值通常来自 [Animation\<double\>]，例如 [AnimationController]。

## 实例属性

### direction

无设置器（no setter）
此偏移量的角度，以弧度表示，从 x 轴正方向顺时针度量，取值范围为 -[pi] 到 [pi]，假定 x 轴正方向朝右、y 轴正方向朝下。

零表示 [dy] 为零且 [dx] 为零或正值。

从零到 [pi]/2 的值表示 [dx] 和 [dy] 均为正值，即右下象限。

从 [pi]/2 到 [pi] 的值表示 [dx] 为负值、[dy] 为正值，即左下象限。

从零到 -[pi]/2 的值表示 [dx] 为正值、[dy] 为负值，即右上象限。

从 -[pi]/2 到 -[pi] 的值表示 [dx] 和 [dy] 均为负值，即左上象限。

当 [dy] 为零且 [dx] 为负值时，[direction] 为 [pi]。

当 [dx] 为零时，若 [dy] 为正值则 [direction] 为 [pi]/2，若 [dy] 为负值则为 -[pi]/2。

另请参阅：

- [distance]，用于计算该向量的量级。
- [Canvas.rotate]，其角度采用与此相同的约定。

### distance

无设置器（no setter）
该偏移量的量级。

如果需要用此值与另一个 [Offset] 的距离作比较，可考虑改用 [distanceSquared]，因为计算成本更低。

### distanceSquared

无设置器（no setter）
该偏移量量级的平方。

这比直接计算 [distance] 本身的开销更低。

### dx

无设置器（no setter）
该偏移量的 x 分量。

y 分量由 [dy] 给出。

### dy

无设置器（no setter）
该偏移量的 y 分量。

x 分量由 [dx] 给出。

## 实例方法

### scale

```dart
Offset scale(double scaleX, double scaleY)
```

返回一个新偏移量，其 x 分量按 `scaleX` 缩放，y 分量按 `scaleY` 缩放。

如果两个缩放参数相同，可考虑改用 `*` 运算符：

```dart
Offset a = const Offset(10.0, 10.0);
Offset b = a * 2.0; // 等同于：a.scale(2.0, 2.0)
```

如果两个参数都是 -1，可考虑改用一元 `-` 运算符：

```dart
Offset a = const Offset(10.0, 10.0);
Offset b = -a; // 等同于：a.scale(-1.0, -1.0)
```

### translate

```dart
Offset translate(double translateX, double translateY)
```

返回一个新偏移量，其 x 分量加上 translateX，y 分量加上 translateY。

如果参数来自另一个 [Offset]，可考虑改用 `+` 或 `-` 运算符：

```dart
Offset a = const Offset(10.0, 10.0);
Offset b = const Offset(10.0, 10.0);
Offset c = a + b; // 等同于：a.translate(b.dx, b.dy)
Offset d = a - b; // 等同于：a.translate(-b.dx, -b.dy)
```

## 操作符

### %

```dart
Offset operator %(double operand)
```

取模（求余）运算符。

返回一个偏移量，其坐标是左操作数（一个 Offset）的坐标除以标量右操作数（一个 double）之后的余数。

### &

```dart
Rect operator &(Size other)
```

矩形构造运算符。

将一个 [Offset] 和一个 [Size] 组合成一个 [Rect]：其左上角坐标是将此偏移量（左操作数）加到原点上得到的点，其尺寸为右操作数。

```dart
Rect myRect = Offset.zero & const Size(100.0, 100.0);
// 等同于：Rect.fromLTWH(0.0, 0.0, 100.0, 100.0)
```

### *

```dart
Offset operator *(double operand)
```

乘法运算符。

返回一个偏移量，其坐标是左操作数（一个 Offset）的坐标乘以标量右操作数（一个 double）的结果。

另请参阅 [scale]。

### +

```dart
Offset operator +(Offset other)
```

二元加法运算符。

返回一个偏移量，其 [dx] 值为两个操作数 [dx] 值之和，[dy] 值为两个操作数 [dy] 值之和。

另请参阅 [translate]。

### -

```dart
Offset operator -()
```

一元取负运算符。

返回一个坐标取负后的偏移量。

如果将 [Offset] 理解为平面上的一支箭头，此运算符返回的是方向相反、长度相同的同一支箭头。

### -

```dart
Offset operator -(Offset other)
```

二元减法运算符。

返回一个偏移量，其 [dx] 值为左操作数的 [dx] 减去右操作数的 [dx]，[dy] 值为左操作数的 [dy] 减去右操作数的 [dy]。

另请参阅 [translate]。

### /

```dart
Offset operator /(double operand)
```

除法运算符。

返回一个偏移量，其坐标是左操作数（一个 Offset）的坐标除以标量右操作数（一个 double）的结果。

另请参阅 [scale]。

### ==

```dart
bool operator ==(Object other)
```

重写（override）
比较两个 Offset 是否相等。

### ~/

```dart
Offset operator ~/(double operand)
```

整除（截断）运算符。

返回一个偏移量，其坐标是左操作数（一个 Offset）的坐标除以标量右操作数（一个 double）后向零取整的结果。
