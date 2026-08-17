---
title: TableColumnWidth
slug: TableColumnWidth-class
---

用于描述 [RenderTable] 中某列应有多宽的基类。

要将列的尺寸设为特定的像素数，请使用 [FixedColumnWidth]，这是为列设置尺寸最廉价的方式。

其他开销相对较小的算法还包括：[FlexColumnWidth]，将空间平均分配给各弹性列；[FractionColumnWidth]，根据表格容器的尺寸来确定列的尺寸。

## 构造函数

### new

```dart
const TableColumnWidth()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可在 const 表达式中使用。

## 实例方法

### flex

```dart
double? flex(Iterable<RenderBox> cells)
```

布局表格时如果有剩余空间，应用于该单元格的弹性系数。剩余空间会按弹性值的比例分配给具有弹性的列（值越大分配到的空间越多）。

`cells` 参数是一个可迭代对象，提供了该列在表格中的所有单元格。遍历这些单元格的复杂度按定义为 O(N)，因此这样做的算法应被视为开销较大。

### maxIntrinsicWidth

```dart
double maxIntrinsicWidth(
  Iterable<RenderBox> cells,
  double containerWidth,
)
```

该列应有的理想宽度。此值必须大于或等于 [minIntrinsicWidth]。该列可能比此宽度更宽，例如当该列是弹性的，或者表格的宽度最终被强制大于所有 maxIntrinsicWidth 值之和时。

`cells` 参数是一个可迭代对象，提供了该列在表格中的所有单元格。遍历这些单元格的复杂度按定义为 O(N)，因此这样做的算法应被视为开销较大。

`containerWidth` 参数是表格传入约束的 `maxWidth`，可能为无穷大。

### minIntrinsicWidth

```dart
double minIntrinsicWidth(
  Iterable<RenderBox> cells,
  double containerWidth,
)
```

该列可以拥有的最小宽度。

`cells` 参数是一个可迭代对象，提供了该列在表格中的所有单元格。遍历这些单元格的复杂度按定义为 O(N)，因此这样做的算法应被视为开销较大。

`containerWidth` 参数是表格传入约束的 `maxWidth`，可能为无穷大。
