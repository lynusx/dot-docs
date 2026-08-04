---
title: TableCell
slug: TableCell-class
---

A widget that controls how a child of a [Table] is aligned.

A [TableCell] widget must be a descendant of a [Table], and the path from the [TableCell] widget to its enclosing [Table] must contain only [TableRow]s, [StatelessWidget]s, or [StatefulWidget]s (not other kinds of widgets, like [RenderObjectWidget]s).

To create an empty [TableCell], provide a [SizedBox.shrink] as the [child].

## 构造函数

### new

```dart
const TableCell({
  Key? key,
  TableCellVerticalAlignment? verticalAlignment,
  required Widget child,
})
```

Creates a widget that controls how a child of a [Table] is aligned.

## 实例属性

### child
The child of this cell.

### verticalAlignment
How this cell is aligned vertically.

