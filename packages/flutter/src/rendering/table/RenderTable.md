---
title: RenderTable
slug: RenderTable-class
---

A table where the columns and rows are sized to fit the contents of the cells.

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

Creates a table render object.

- `columns` must either be null or non-negative. If `columns` is null, the number of columns will be inferred from length of the first sublist of `children`.
- `rows` must either be null or non-negative. If `rows` is null, the number of rows will be inferred from the `children`. If `rows` is not null, then `children` must be null.
- `children` must either be null or contain lists of all the same length. if `children` is not null, then `rows` must be null.
- [columnWidths] may be null, in which case it defaults to an empty map.

## 实例属性

### border
no setter
The style to use when painting the boundary and interior divisions of the table.

### columnWidths
no setter
How the horizontal extents of the columns of this table should be determined.

If the [Map] has a null entry for a given column, the table uses the [defaultColumnWidth] instead.

The layout performance of the table depends critically on which column sizing algorithms are used here. In particular, [IntrinsicColumnWidth] is quite expensive because it needs to measure each cell in the column to determine the intrinsic size of the column.

This property can never return null. If it is set to null, and the existing map is not empty, then the value is replaced by an empty map. (If it is set to null while the current value is an empty map, the value is not changed.)

### columns
no setter
The number of vertical alignment lines in this table.

Changing the number of columns will remove any children that no longer fit in the table.

Changing the number of columns is an expensive operation because the table needs to rearrange its internal representation.

### configuration
no setter
The settings to pass to the [rowDecorations] when painting, so that they can resolve images appropriately. See [ImageProvider.resolve] and [BoxPainter.paint].

### defaultColumnWidth
no setter
How to determine with widths of columns that don't have an explicit sizing algorithm.

Specifically, the [defaultColumnWidth] is used for column `i` if `columnWidths[i]` is null.

### defaultVerticalAlignment
no setter
How cells that do not explicitly specify a vertical alignment are aligned vertically.

### rowDecorations
no setter
The decorations to use for each row of the table.

Row decorations fill the horizontal and vertical extent of each row in the table, unlike decorations for individual cells, which might not fill either.

### rows
no setter
The number of horizontal alignment lines in this table.

Changing the number of rows will remove any children that no longer fit in the table.

### textBaseline
no setter
The text baseline to use when aligning rows using [TableCellVerticalAlignment.baseline].

### textDirection
no setter
The direction in which the columns are ordered.

## 实例方法

### addRow

```dart
void addRow(List<RenderBox?> cells)
```

Adds a row to the end of the table.

The newly added children must not already have parents.

### assembleSemanticsNode

```dart
void assembleSemanticsNode(
  SemanticsNode node,
  SemanticsConfiguration config,
  Iterable<SemanticsNode> children,
)
```

override
Provides custom semantics for tables by generating nodes for rows and maybe cells.

Table rows are not RenderObjects, so their semantics nodes must be created separately. And if a cell has multiple semantics node or has a different semantic role, we create a new semantics node to wrap it.

### column

```dart
Iterable<RenderBox> column(int x)
```

Returns the list of [RenderBox] objects that are in the given column, in row order, starting from the first row.

This is a lazily-evaluated iterable.

### getRowBox

```dart
Rect getRowBox(int row)
```

Returns the position and dimensions of the box that the given row covers, in this render object's coordinate space (so the left coordinate is always 0.0).

The row being queried must exist.

This is only valid after layout.

### row

```dart
Iterable<RenderBox> row(int y)
```

Returns the list of [RenderBox] objects that are on the given row, in column order, starting with the first column.

This is a lazily-evaluated iterable.

### setChild

```dart
void setChild(int x, int y, RenderBox? value)
```

Replaces the child at the given position with the given child.

If the given child is already located at the given position, this function does not modify the table. Otherwise, the given child must not already have a parent.

### setChildren

```dart
void setChildren(List<List<RenderBox>>? cells)
```

Replaces the children of this table with the given cells.

### setColumnWidth

```dart
void setColumnWidth(int column, TableColumnWidth value)
```

Determines how the width of column with the given index is determined.

### setFlatChildren

```dart
void setFlatChildren(int columns, List<RenderBox?> cells)
```

Replaces the children of this table with the given cells.

The cells are divided into the specified number of columns before replacing the existing children.

If the new cells contain any existing children of the table, those children are moved to their new location in the table rather than removed from the table and re-added.

