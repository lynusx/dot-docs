---
title: Table
slug: Table-class
---

一个为其子项使用表格布局算法的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=_lbE0wsVZSw}

{@tool dartpad}
本示例展示了一个带边框的 [Table]，包含多种列宽类型和不同的垂直单元格对齐方式。

** See code in examples/api/lib/widgets/table/table.0.dart **
{@end-tool}

如果只有一行，使用 [Row] 组件更合适。如果只有一列，使用 [SliverList] 或 [Column] 组件会更合适。

行会根据其内容在垂直方向上自适应大小。若要控制各列的宽度，请使用 [columnWidths] 属性为每一列指定一个 [TableColumnWidth]。如果 [columnWidths] 为 null，或者其中某一列对应的条目为 null，表格会改用 [defaultColumnWidth]。

默认情况下，[defaultColumnWidth] 是一个 [FlexColumnWidth]。这个 [TableColumnWidth] 会在水平轴上分配剩余空间来确定列宽。如果将 [Table] 包裹在一个水平 [ScrollView] 中，请选择其他 [TableColumnWidth]，例如 [FixedColumnWidth]。

关于表格布局算法的更多细节，请参见 [RenderTable]。要控制子项的对齐方式，请参见 [TableCell]。

另请参阅：

- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
Table({
  Key? key,
  List<TableRow> children = const <TableRow>[],
  Map<int, TableColumnWidth>? columnWidths,
  TableColumnWidth defaultColumnWidth = const FlexColumnWidth(),
  TextDirection? textDirection,
  TableBorder? border,
  TableCellVerticalAlignment defaultVerticalAlignment =
      TableCellVerticalAlignment.top,
  TextBaseline? textBaseline,
})
```

创建一个表格。

## 实例属性

### border

绘制表格边界和内部分隔线时使用的样式。

### children

表格的各行。

表格中的每一行必须拥有相同数量的子项。

### columnWidths

该表格各列的水平宽度应如何确定。

如果该 [Map] 中某一列对应的条目为 null，表格会改用 [defaultColumnWidth]。默认情况下，会使用 flex 方式在各列之间平均分配可用空间。

可以使用 [FixedColumnWidth] 类来指定以像素为单位的具体宽度，这是为表格各列设置尺寸时开销最小的方式。

表格的布局性能在很大程度上取决于这里使用的列宽计算算法。特别是，[IntrinsicColumnWidth] 的开销相当大，因为它需要测量该列中的每个单元格，才能确定该列的固有尺寸。

此 Map 的键（列索引）从零开始。

如果此项设置为 null，则视为一个空 Map。

### defaultColumnWidth

对于没有显式设置尺寸算法的列，如何确定其宽度。

具体来说，如果 `columnWidths[i]` 为 null，则第 `i` 列会使用 [defaultColumnWidth]。默认值为 [FlexColumnWidth]，它会在具有相同 [TableColumnWidth] 类型的列之间平均分配剩余的水平空间。

位于水平 [ScrollView] 中的 [Table] 必须使用 [FixedColumnWidth] 或 [IntrinsicColumnWidth]，因为此时水平空间是无限的。

### defaultVerticalAlignment

没有显式指定垂直对齐方式的单元格，其垂直对齐方式如何确定。

单元格可以通过将其内容包裹在 [TableCell] 组件中来指定垂直对齐方式。

### textBaseline

使用 [TableCellVerticalAlignment.baseline] 对齐各行时所使用的文本基线。

如果使用基线对齐，则必须设置此项。由于框架无法预先知道正确的基线，因此没有默认值。

### textDirection

各列的排列方向。

默认值为当前环境中的 [Directionality]。
