---
title: TableColumnWidth
slug: TableColumnWidth-class
---

Base class to describe how wide a column in a [RenderTable] should be.

To size a column to a specific number of pixels, use a [FixedColumnWidth]. This is the cheapest way to size a column.

Other algorithms that are relatively cheap include [FlexColumnWidth], which distributes the space equally among the flexible columns, [FractionColumnWidth], which sizes a column based on the size of the table's container.

## 构造函数

### new

```dart
const TableColumnWidth()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例方法

### flex

```dart
double? flex(Iterable<RenderBox> cells)
```

The flex factor to apply to the cell if there is any room left over when laying out the table. The remaining space is distributed to any columns with flex in proportion to their flex value (higher values get more space).

The `cells` argument is an iterable that provides all the cells in the table for this column. Walking the cells is by definition O(N), so algorithms that do that should be considered expensive.

### maxIntrinsicWidth

```dart
double maxIntrinsicWidth(
  Iterable<RenderBox> cells,
  double containerWidth,
)
```

The ideal width that the column should have. This must be equal to or greater than the [minIntrinsicWidth]. The column might be bigger than this width, e.g. if the column is flexible or if the table's width ends up being forced to be bigger than the sum of all the maxIntrinsicWidth values.

The `cells` argument is an iterable that provides all the cells in the table for this column. Walking the cells is by definition O(N), so algorithms that do that should be considered expensive.

The `containerWidth` argument is the `maxWidth` of the incoming constraints for the table, and might be infinite.

### minIntrinsicWidth

```dart
double minIntrinsicWidth(
  Iterable<RenderBox> cells,
  double containerWidth,
)
```

The smallest width that the column can have.

The `cells` argument is an iterable that provides all the cells in the table for this column. Walking the cells is by definition O(N), so algorithms that do that should be considered expensive.

The `containerWidth` argument is the `maxWidth` of the incoming constraints for the table, and might be infinite.

