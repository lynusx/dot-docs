---
title: DataRow
slug: DataRow-class
---

[DataTable] 的行配置及单元格数据。

表格中要显示的每一行都必须提供一份行配置。[DataRow] 对象列表作为 `rows` 参数传给 [DataTable.new] 构造函数。

表格中该行的数据在 [DataRow] 对象的 [cells] 属性中提供。

## 构造函数

### new

```dart
const DataRow({
  LocalKey? key,
  bool selected = false,
  ValueChanged<bool?>? onSelectChanged,
  GestureLongPressCallback? onLongPress,
  ValueChanged<bool>? onHover,
  WidgetStateProperty<Color?>? color,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  required List<DataCell> cells,
})
```

为 [DataTable] 的某一行创建配置。

### byIndex

```dart
DataRow.byIndex({
  int? index,
  bool selected = false,
  ValueChanged<bool?>? onSelectChanged,
  GestureLongPressCallback? onLongPress,
  ValueChanged<bool>? onHover,
  WidgetStateProperty<Color?>? color,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  required List<DataCell> cells,
})
```

为 [DataTable] 的某一行创建配置,并根据行索引推导出该行的 key。

## 实例属性

### cells

该行的数据。

单元格数量必须与表格的列数完全一致。

### color

该行的颜色。

默认情况下,除非被选中,否则颜色为透明。选中的行会呈现半透明灰色。

实际生效的颜色可以依赖 [WidgetState] 状态,即该行是否处于选中、按下、悬停、聚焦、禁用或启用状态。该颜色会以叠加层的形式绘制在行上。为确保行的 [InkWell](在按下、悬停和聚焦时)可见,建议使用半透明颜色。

如果 [onSelectChanged] 或 [onLongPress] 为 null,该行的 [InkWell] 将被禁用。

```dart
DataRow(
  color: WidgetStateProperty.resolveWith<Color?>((Set<WidgetState> states) {
    if (states.contains(WidgetState.selected)) {
      return Theme.of(context).colorScheme.primary.withValues(alpha: 0.08);
    }
    return null;  // 使用默认值。
  }),
  cells: const <DataCell>[
    // ...
  ],
)
```

另请参阅:

- 关于叠加层颜色以及它们如何与组件状态对应的 Material Design 规范: <https://material.io/design/interaction/states.html#anatomy>。

### key

唯一标识该行的 [Key]。用于确保在添加或移除行时,与该行相关的有状态组件(例如一个正在进行的复选框动画)在视觉上仍保持在正确的行上。

如果表格创建后从不发生变化,则无需设置 key。

### mouseCursor

鼠标指针进入或悬停在数据行上时使用的光标。

以下 [WidgetState] 会通过 [WidgetStateProperty.resolve] 解析:

- [WidgetState.selected]。

如果为 null,则使用 [DataTableThemeData.dataRowCursor] 的值。如果该值也为 null,则使用 [WidgetStateMouseCursor.clickable]。

另请参阅:

- [WidgetStateMouseCursor],可用于创建 [MouseCursor]。

### onHover

在指针进入或离开该行时调用。

传给该回调的布尔值,在指针进入该行时为 true,在指针离开该行时为 false。

### onLongPress

在该行被长按时调用。

如果该行中的某个 [DataCell] 定义了其 [DataCell.onTap]、[DataCell.onDoubleTap]、[DataCell.onLongPress]、[DataCell.onTapCancel] 或 [DataCell.onTapDown] 回调,则该回调行为会覆盖该行对应单元格的手势行为。

### onSelectChanged

当用户选中或取消选中一个可选行时调用。

如果此项非 null,则该行可选。该行当前的选中状态由 [selected] 给出。

如果表格中有任意一行可选,则表格的标题行会显示一个复选框,可用于选中所有可选行(若所有行均已选中,则该复选框呈选中状态);随后每一行也会有一个复选框,用于切换该单独行的选中状态。

[onSelectChanged] 回调为 null 的行,在确定"全选"复选框的状态时会被忽略,且其自身复选框会被禁用。

如果该行中的某个 [DataCell] 定义了其 [DataCell.onTap] 回调,则该回调行为会覆盖该行对应单元格的手势行为。

### selected

该行是否被选中。

如果表格中任意一行的 [onSelectChanged] 非 null,则每行开头会显示一个复选框。如果该行被选中(true),复选框将呈选中状态,且该行会高亮显示。

否则,该复选框(如果存在)将不会呈选中状态。
