---
title: DataColumn
slug: DataColumn-class
---

[DataTable] 的列配置。

表格中要显示的每一列都必须提供一份列配置。[DataColumn] 对象列表作为 `columns` 参数传给 [DataTable.new] 构造函数。

## 构造函数

### new

```dart
const DataColumn({
  required Widget label,
  TableColumnWidth? columnWidth,
  String? tooltip,
  bool numeric = false,
  DataColumnSortCallback? onSort,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  MainAxisAlignment? headingRowAlignment,
})
```

为 [DataTable] 的某一列创建配置。

## 实例属性

### columnWidth

如何确定该表格列的水平范围。

可以使用 [FixedColumnWidth] 类以像素为单位指定具体宽度。这是设置表格列尺寸中开销最小的方式。

表格的布局性能在很大程度上取决于此处使用的列尺寸算法。特别是 [IntrinsicColumnWidth] 的开销较大,因为它需要测量该列中的每个单元格,才能确定该列的固有尺寸。

如果此属性为 `null`,表格会应用以下默认行为:

- 如果表格中恰好有一列被识别为唯一的文本列(即其余列均为数值列),该列使用 `IntrinsicColumnWidth(flex: 1.0)`。
- 其他所有列使用 `IntrinsicColumnWidth()`。

### headingRowAlignment

定义标题行中 [label] 与排序指示器的水平布局方式。

如果 [headingRowAlignment] 的值为 [MainAxisAlignment.center] 且 [onSort] 非 null,则会在 [label] 前放置一个宽度等于排序箭头图标尺寸加排序箭头内边距的 [SizedBox],以确保该标签在列中居中显示。

如果为 null,则默认为 [MainAxisAlignment.start]。

### label

该列的标题。

通常是一个 [Text] 组件,也可以是一个 [Icon](通常使用尺寸 18),或是一个包含图标与文字的 [Row]。

[label] 会与排序指示器(如适用)一起放置在一个 [Row] 中。默认情况下,[label] 只占用最小所需空间。建议将标签内容放入 [Expanded] 或 [Flexible] 中作为 [label],以控制其内容的伸缩方式。否则,当可用空间不足时会发生异常。

默认情况下,此子树的 [DefaultTextStyle.softWrap] 会被设为 false。如需覆盖此设置,可使用 [DefaultTextStyle.merge]。

标签内容不应包含排序指示器。

### mouseCursor

鼠标指针进入或悬停在标题行上时使用的光标。

以下 [WidgetState] 会通过 [WidgetStateProperty.resolve] 解析:

- [WidgetState.disabled]。

如果为 null,则使用 [DataTableThemeData.headingCellCursor] 的值。如果该值也为 null,则使用 [WidgetStateMouseCursor.clickable]。

另请参阅:

- [WidgetStateMouseCursor],可用于创建 [MouseCursor]。

### numeric

该列是否表示数值数据。

包含数值数据的列,其单元格内容会右对齐。

### onSort

当用户请求按此列对表格排序时调用。

如果非 null,即使当前该列不是活动的排序列、也未绘制箭头,标题中仍会为排序指示器(箭头图标)预留空间。这可能会影响该列的布局和宽度。

如果为 null,则该列不可排序。

参见 [DataTable.sortColumnIndex] 和 [DataTable.sortAscending]。

### tooltip

该列标题的工具提示。

这是对列标题的更详细说明,用于标题因需将列宽控制在合理范围而被缩写的情况。
