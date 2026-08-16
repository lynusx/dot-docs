---
title: TableRow
slug: TableRow-class
---

[Table] 中一组水平排列的单元格。

表格中的每一行必须拥有相同数量的子项。

行中各个单元格的对齐方式可以通过 [TableCell] 来控制。

## 构造函数

### new

```dart
const TableRow({
  LocalKey? key,
  Decoration? decoration,
  List<Widget> children = const <Widget>[],
})
```

创建 [Table] 中的一行。

## 实例属性

### children

构成该行各个单元格的组件。

子项可以包裹在 [TableCell] 组件中，为 [Table] 提供逐单元格的配置，但并非必须将子项包裹在 [TableCell] 组件中。

### decoration

在该行背后绘制的装饰。

行的装饰会填满表格中每一行的水平和垂直范围，这与单个单元格的装饰不同，后者可能不会填满这两个方向中的任何一个。

### key

该行的标识符。
