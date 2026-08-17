---
title: OffsetBase
slug: OffsetBase-class
---

[Size] 和 [Offset] 的基类，二者都是用二维坐标轴对齐的向量来描述距离的方式。

## 构造函数

### new

```dart
const OffsetBase(double _dx, double _dy)
```

抽象 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

第一个参数设置水平分量，第二个参数设置垂直分量。

## 实例属性

### isFinite

无设置器（no setter）
两个分量是否都是有限值（既非无穷大也非 NaN）。

另请参阅：

- [isInfinite]，若任一分量等于正无穷则返回 `true`。

### isInfinite

无设置器（no setter）
若任一分量为 [double.infinity] 则返回 `true`；若两个分量都是有限值（或为负无穷，或为 NaN）则返回 `false`。

这与判断两个分量*都*等于 [double.infinity] 的实例是否相等不同。

另请参阅：

- [isFinite]，若两个分量都是有限值（且非 NaN）则为 `true`。

## 操作符

### <

```dart
bool operator <(OffsetBase other)
```

小于运算符。将一个 [Offset] 或 [Size] 与另一个 [Offset] 或 [Size] 比较，如果左操作数的水平值和垂直值分别都小于右操作数的水平值和垂直值，则返回 `true`，否则返回 `false`。

这是一种偏序关系，两个值之间可能既不小于、不大于，也不等于对方。

### <=

```dart
bool operator <=(OffsetBase other)
```

小于等于运算符。将一个 [Offset] 或 [Size] 与另一个 [Offset] 或 [Size] 比较，如果左操作数的水平值和垂直值分别都小于或等于右操作数的水平值和垂直值，则返回 `true`，否则返回 `false`。

这是一种偏序关系，两个值之间可能既不小于、不大于，也不等于对方。

### ==

```dart
bool operator ==(Object other)
```

重写（override）
相等运算符。将一个 [Offset] 或 [Size] 与另一个 [Offset] 或 [Size] 比较，如果左操作数的水平值和垂直值分别都等于右操作数的水平值和垂直值，则返回 `true`，否则返回 `false`。

### >

```dart
bool operator >(OffsetBase other)
```

大于运算符。将一个 [Offset] 或 [Size] 与另一个 [Offset] 或 [Size] 比较，如果左操作数的水平值和垂直值分别都大于右操作数的水平值和垂直值，则返回 `true`，否则返回 `false`。

这是一种偏序关系，两个值之间可能既不小于、不大于，也不等于对方。

### >=

```dart
bool operator >=(OffsetBase other)
```

大于等于运算符。将一个 [Offset] 或 [Size] 与另一个 [Offset] 或 [Size] 比较，如果左操作数的水平值和垂直值分别都大于或等于右操作数的水平值和垂直值，则返回 `true`，否则返回 `false`。

这是一种偏序关系，两个值之间可能既不小于、不大于，也不等于对方。
