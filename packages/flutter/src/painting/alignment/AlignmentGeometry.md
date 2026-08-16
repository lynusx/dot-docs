---
title: AlignmentGeometry
slug: AlignmentGeometry-class
---

[Alignment] 的基类，支持文本方向感知的解析。

此类型的属性或参数既可以接受用 [Alignment] 及其变体创建的类，也可以接受 [AlignmentDirectional.new] 创建的类。

要将一个类型不确定的 [AlignmentGeometry] 对象转换为 [Alignment] 对象，调用 [resolve] 方法即可。

## 构造函数

### new

```dart
const AlignmentGeometry()
```

抽象的 const 构造函数。此构造函数让子类可以提供 const 构造函数，从而能够在 const 表达式中使用。

### directional

```dart
const AlignmentGeometry.directional(double start, double y)
```

创建一个方向性对齐方式，即 [AlignmentDirectional]。

### xy

```dart
const AlignmentGeometry.xy(double x, double y)
```

创建一个 [Alignment]。

## 静态属性

### bottomCenter

沿底边的中心点。

另请参阅：

- [Alignment.bottomCenter]，与此相同。

### bottomEnd

"end" 边上的底部角。

{@macro flutter.painting.alignment.directional.end}

另请参阅：

- [AlignmentDirectional.bottomEnd]，与此相同。

### bottomLeft

左下角。

另请参阅：

- [Alignment.bottomLeft]，与此相同。

### bottomRight

右下角。

另请参阅：

- [Alignment.bottomRight]，与此相同。

### bottomStart

"start" 边上的底部角。

{@macro flutter.painting.alignment.directional.start}

另请参阅：

- [AlignmentDirectional.bottomStart]，与此相同。

### center

水平和垂直方向都居中的中心点。

另请参阅：

- [Alignment.center]，与此相同。

### centerEnd

沿 "end" 边的中心点。

{@macro flutter.painting.alignment.directional.end}

另请参阅：

- [AlignmentDirectional.centerEnd]，与此相同。

### centerLeft

沿左边的中心点。

另请参阅：

- [Alignment.centerLeft]，与此相同。

### centerRight

沿右边的中心点。

另请参阅：

- [Alignment.centerRight]，与此相同。

### centerStart

沿 "start" 边的中心点。

{@macro flutter.painting.alignment.directional.start}

另请参阅：

- [AlignmentDirectional.centerStart]，与此相同。

### topCenter

沿顶边的中心点。

另请参阅：

- [Alignment.topCenter]，与此相同。

### topEnd

"end" 边上的顶部角。

{@template flutter.painting.alignment.directional.end}
它可用于表示这样一种偏移：在 [TextDirection.ltr] 文本中是距右侧的偏移，在 [TextDirection.rtl] 文本中是距左侧的偏移，而无需关心当前的文本方向。
{@endtemplate}

另请参阅：

- [AlignmentDirectional.topEnd]，与此相同。

### topLeft

左上角。

另请参阅：

- [Alignment.topLeft]，与此相同。

### topRight

右上角。

另请参阅：

- [Alignment.topRight]，与此相同。

### topStart

"start" 边上的顶部角。

{@template flutter.painting.alignment.directional.start}
它可用于表示这样一种偏移：在 [TextDirection.ltr] 文本中是距左侧的偏移，在 [TextDirection.rtl] 文本中是距右侧的偏移，而无需关心当前的文本方向。
{@endtemplate}

另请参阅：

- [AlignmentDirectional.topStart]，与此相同。

## 静态方法

### lerp

```dart
AlignmentGeometry? lerp(
  AlignmentGeometry? a,
  AlignmentGeometry? b,
  double t,
)
```

在两个 [AlignmentGeometry] 对象之间进行线性插值。

如果其中任意一个为 null，此函数会从 [Alignment.center] 开始插值，结果对象的类型与非空参数的类型相同。

如果对两个类型相同的对象（[Alignment] 或 [AlignmentDirectional]）应用 [lerp]，返回的对象也会是该类型（尽管类型系统中并未体现这一点）。否则，返回的对象表示两者的组合，可以通过 [resolve] 将其转换为具体的 [Alignment]。

{@macro dart.ui.shadow.lerp}

## 实例方法

### add

```dart
AlignmentGeometry add(AlignmentGeometry other)
```

返回两个 [AlignmentGeometry] 对象的和。

如果确定要相加的是两个 [Alignment] 或两个 [AlignmentDirectional] 对象，可以考虑改用 `+` 运算符，它总是返回与操作数类型相同的对象，且类型标注也相应准确。

如果对两个类型相同的对象（[Alignment] 或 [AlignmentDirectional]）应用 [add]，返回的对象也会是该类型（尽管类型系统中并未体现这一点）。否则，返回的对象表示两者的组合，可以通过 [resolve] 将其转换为具体的 [Alignment]。

### resolve

```dart
Alignment resolve(TextDirection? direction)
```

将此实例转换为使用字面坐标的 [Alignment]（其中 `x` 坐标明确表示距左侧的距离）。

另请参阅：

- [Alignment]，对它而言此操作是空操作（返回自身）。
- [AlignmentDirectional]，它会根据 `direction` 参数翻转水平方向。

## 操作符

### %

```dart
AlignmentGeometry operator %(double other)
```

按给定因子计算每个维度上的余数。

此运算符返回与操作数类型相同的对象。

### *

```dart
AlignmentGeometry operator *(double other)
```

按给定因子缩放 [AlignmentGeometry] 对象的每个维度。

此运算符返回与操作数类型相同的对象。

### -

```dart
AlignmentGeometry operator -()
```

返回给定 [AlignmentGeometry] 对象的负值。

这等同于将该对象乘以 -1.0。

此运算符返回与操作数类型相同的对象。

### /

```dart
AlignmentGeometry operator /(double other)
```

按给定因子对 [AlignmentGeometry] 对象的每个维度做除法。

此运算符返回与操作数类型相同的对象。

### ~/

```dart
AlignmentGeometry operator ~/(double other)
```

按给定因子对 [AlignmentGeometry] 对象的每个维度做整除。

此运算符返回与操作数类型相同的对象。
