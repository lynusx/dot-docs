---
title: TableCell
slug: TableCell-class
---

一个用于控制 [Table] 的子项如何对齐的组件。

[TableCell] 组件必须是 [Table] 的后代，并且从 [TableCell] 组件到其所属 [Table] 之间的路径上，只能包含 [TableRow]、[StatelessWidget] 或 [StatefulWidget]（不能包含其他类型的组件，比如 [RenderObjectWidget]）。

要创建一个空的 [TableCell]，请为 [child] 提供一个 [SizedBox.shrink]。

## 构造函数

### new

```dart
const TableCell({
  Key? key,
  TableCellVerticalAlignment? verticalAlignment,
  required Widget child,
})
```

创建一个用于控制 [Table] 的子项如何对齐的组件。

## 实例属性

### child

该单元格的子项。

### verticalAlignment

该单元格在垂直方向上如何对齐。
