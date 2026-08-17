---
title: RenderTable
slug: RenderTable-class
---

一个表格，其列和行的尺寸会根据单元格的内容进行调整。

## 构造函数

### new

```dart
RenderTable({
  int? columns,
  int? rows,
  Map<int, TableColumnWidth>? columnWidths,
  TableColumnWidth defaultColumnWidth = const FlexColumnWidth(),
  required TextDirection textDirection,
  TableBorder? border,
  List<Decoration?>? rowDecorations,
  ImageConfiguration configuration = ImageConfiguration.empty,
  TableCellVerticalAlignment defaultVerticalAlignment =
      TableCellVerticalAlignment.top,
  TextBaseline? textBaseline,
  List<List<RenderBox>>? children,
})
```

创建一个表格渲染对象。

- `columns` 必须为 null 或非负数。如果 `columns` 为 null，列数将根据 `children` 第一个子列表的长度推断得出。
- `rows` 必须为 null 或非负数。如果 `rows` 为 null，行数将根据 `children` 推断得出。如果 `rows` 不为 null，则 `children` 必须为 null。
- `children` 必须为 null，或者包含长度均相同的多个列表。如果 `children` 不为 null，则 `rows` 必须为 null。
- [columnWidths] 可以为 null，此时默认使用一个空映射。

## 实例属性

### border

无设置器
绘制表格边界及内部分隔线时使用的样式。

### columnWidths

无设置器
应如何确定此表格各列的水平范围。

如果 [Map] 中给定列对应的条目为 null，表格将改用 [defaultColumnWidth]。

表格的布局性能很大程度上取决于此处使用了哪种列尺寸算法。特别是 [IntrinsicColumnWidth] 开销相当大，因为它需要测量该列中的每个单元格才能确定该列的固有尺寸。

此属性永远不会返回 null。如果将其设为 null，且现有映射非空，则该值会被替换为一个空映射。（如果在当前值已经是空映射的情况下将其设为 null，则该值不会改变。）

### columns

无设置器
此表格中垂直对齐线的数量。

改变列数会移除任何不再适合此表格的子组件。

改变列数是一项开销较大的操作，因为表格需要重新排列其内部表示。

### configuration

无设置器
绘制时传给 [rowDecorations] 的设置，以便它们能正确解析图片。参见 [ImageProvider.resolve] 和 [BoxPainter.paint]。

### defaultColumnWidth

无设置器
如何确定没有明确指定尺寸算法的列的宽度。

具体来说，如果 `columnWidths[i]` 为 null，则第 `i` 列使用 [defaultColumnWidth]。

### defaultVerticalAlignment

无设置器
未明确指定垂直对齐方式的单元格应如何垂直对齐。

### rowDecorations

无设置器
用于表格每一行的装饰。

行装饰会填满表格中每一行的水平和垂直范围，而单个单元格的装饰则可能不会填满这两者中的任何一个。

### rows

无设置器
此表格中水平对齐线的数量。

改变行数会移除任何不再适合此表格的子组件。

### textBaseline

无设置器
使用 [TableCellVerticalAlignment.baseline] 对齐各行时所使用的文本基线。

### textDirection

无设置器
各列排列的方向。

## 实例方法

### addRow

```dart
void addRow(List<RenderBox?> cells)
```

在表格末尾添加一行。

新添加的子组件不能已经拥有父组件。

### assembleSemanticsNode

```dart
void assembleSemanticsNode(
  SemanticsNode node,
  SemanticsConfiguration config,
  Iterable<SemanticsNode> children,
)
```

重写
通过为行（可能还有单元格）生成节点，为表格提供自定义的语义信息。

表格的行不是 RenderObject，因此其语义化节点必须单独创建。而且，如果某个单元格有多个语义化节点，或者具有不同的语义角色，我们会创建一个新的语义化节点将其包裹起来。

### column

```dart
Iterable<RenderBox> column(int x)
```

返回给定列中的 [RenderBox] 对象列表，按行的顺序排列，从第一行开始。

这是一个惰性求值的可迭代对象。

### getRowBox

```dart
Rect getRowBox(int row)
```

返回给定行所覆盖区域的位置和尺寸，以此渲染对象的坐标空间表示（因此左侧坐标始终为 0.0）。

所查询的行必须存在。

此方法仅在布局完成后有效。

### row

```dart
Iterable<RenderBox> row(int y)
```

返回给定行中的 [RenderBox] 对象列表，按列的顺序排列，从第一列开始。

这是一个惰性求值的可迭代对象。

### setChild

```dart
void setChild(int x, int y, RenderBox? value)
```

用给定的子组件替换给定位置上的子组件。

如果给定的子组件已经位于给定位置，此函数不会修改该表格。否则，给定的子组件不能已经拥有父组件。

### setChildren

```dart
void setChildren(List<List<RenderBox>>? cells)
```

用给定的单元格替换此表格的子组件。

### setColumnWidth

```dart
void setColumnWidth(int column, TableColumnWidth value)
```

确定给定索引的列宽应如何计算。

### setFlatChildren

```dart
void setFlatChildren(int columns, List<RenderBox?> cells)
```

用给定的单元格替换此表格的子组件。

在替换现有子组件之前，这些单元格会按指定的列数进行划分。

如果新的单元格中包含此表格现有的子组件，这些子组件会被移动到表格中的新位置，而不是先移除再重新添加。
