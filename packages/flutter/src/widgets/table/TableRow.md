---
title: TableRow
slug: TableRow-class
---

A horizontal group of cells in a [Table].

Every row in a table must have the same number of children.

The alignment of individual cells in a row can be controlled using a [TableCell].

## 构造函数

### new

```dart
const TableRow({
  LocalKey? key,
  Decoration? decoration,
  List<Widget> children = const <Widget>[],
})
```

Creates a row in a [Table].

## 实例属性

### children
The widgets that comprise the cells in this row.

Children may be wrapped in [TableCell] widgets to provide per-cell configuration to the [Table], but children are not required to be wrapped in [TableCell] widgets.

### decoration
A decoration to paint behind this row.

Row decorations fill the horizontal and vertical extent of each row in the table, unlike decorations for individual cells, which might not fill either.

### key
An identifier for the row.

