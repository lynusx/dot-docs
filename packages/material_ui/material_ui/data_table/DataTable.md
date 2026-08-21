---
title: DataTable
slug: DataTable-class
---

一个遵循 [Material 2](https://material.io/go/design-data-tables) 设计规范的数据表格。

在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=ktTajqbhIcY)上了解更多关于 [DataTable] 的信息。

## 性能考量

列宽会根据表格内容自动确定。使用此组件展示大量数据的开销较大,因为其内容必须测量两次:一次用于协商各列的尺寸,另一次是在表格布局时。

[SingleChildScrollView] 会挂载并绘制其整个子组件,即使只有一部分可见。对于需要高效处理大量数据的表格,可考虑以下其他方案:

- `TableView`,来自 [two_dimensional_scrollables](https://pub.dev/packages/two_dimensional_scrollables) 包的一个组件。
- [PaginatedDataTable],可自动将数据拆分为多页。
- [CustomScrollView],可对滚动效果进行更精细的控制。

<callout-box>

此示例展示了如何显示一个包含姓名、年龄和角色三列的 [DataTable]。这三列由三个 [DataColumn] 对象定义。该表格包含三行数据,分别对应三个示例用户,数据由三个 [DataRow] 对象定义。

![](https://flutter.github.io/assets-for-api-docs/assets/material/data_table.png)

{@macro material_ui.dartpad_guide}

{@example /example/lib/data_table/data_table.0.dart#body}

</callout-box>

<callout-box>

此示例展示了如何为 [DataTable] 的各行设置交替颜色,并为选中行设置自定义颜色。

{@macro material_ui.dartpad_guide}

{@example /example/lib/data_table/data_table.1.dart#body}

</callout-box>

[DataTable] 可以基于 [columns] 中的任意一列按升序或降序排序。如果 [sortColumnIndex] 非 null,表格将按指定列的值排序。布尔值 [sortAscending] 用于控制排序方向。

另请参阅:

- [DataColumn],描述数据表格中的一列。
- [DataRow],包含数据表格中一行的数据。
- [DataCell],包含数据表格中单个单元格的数据。
- [PaginatedDataTable],在数据表格中显示部分数据,并提供分页浏览剩余数据的控件。
- 来自 [two_dimensional_scrollables](https://pub.dev/packages/two_dimensional_scrollables) 包的 `TableView`,用于无需分页即可显示大量数据。
- <https://material.io/go/design-data-tables>

## 构造函数

### new

```dart
DataTable({
  super.key,
  required List<DataColumn> columns,
  int? sortColumnIndex,
  bool sortAscending = true,
  ValueSetter<bool?>? onSelectAll,
  Decoration? decoration,
  WidgetStateProperty<Color?>? dataRowColor,
  @Deprecated(
    'Migrate to use dataRowMinHeight and dataRowMaxHeight instead. '
    'This feature was deprecated after v3.7.0-5.0.pre.',
  )
  double? dataRowHeight,
  double? dataRowMinHeight,
  double? dataRowMaxHeight,
  TextStyle? dataTextStyle,
  WidgetStateProperty<Color?>? headingRowColor,
  double? headingRowHeight,
  TextStyle? headingTextStyle,
  double? horizontalMargin,
  double? columnSpacing,
  bool showCheckboxColumn = true,
  bool showBottomBorder = false,
  double? dividerThickness,
  required List<DataRow> rows,
  double? checkboxHorizontalMargin,
  TableBorder? border,
  Clip clipBehavior = Clip.none,
})
```

创建一个描述数据表格的组件。

[columns] 参数必须是一个 [DataColumn] 对象列表,数量与表格要拥有的列数相同(不含前置的复选框列)。[columns] 参数的长度必须大于零。

[rows] 参数必须是一个 [DataRow] 对象列表,数量与表格要拥有的行数相同(不含包含列标题的标题行,该标题行由 [columns] 参数推导得出)。行数可以为零,但 rows 参数本身不能为 null。

[rows] 中的每个 [DataRow] 对象,其 [DataRow.cells] 列表中的 [DataCell] 对象数量必须与表格的列数一致。

如果表格已排序,应通过索引在 [sortColumnIndex] 中指定提供当前主排序键的列,0 表示 [columns] 中的第一列,1 表示下一列,依此类推。

实际的排序方向可通过 [sortAscending] 指定;如果排序方向为升序,该值应为 true(默认值),否则应为 false。

## 实例属性

### border

绘制表格边界及内部分隔线时使用的样式。

### checkboxHorizontalMargin

{@template material_ui.dataTable.checkboxHorizontalMargin}
复选框(如果显示)周围的水平外边距。
{@endtemplate}

如果为 null,则使用 [DataTableThemeData.checkboxHorizontalMargin]。如果该值也为 null,则使用 [horizontalMargin] 作为表格边缘与复选框之间的外边距,以及复选框与第一个数据列内容之间的外边距。该值默认为 24.0。

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

可用于在 [DataTable] 的边界内裁剪内容。

默认为 [Clip.none]。

### columnSpacing

{@template material_ui.dataTable.columnSpacing}
各数据列内容之间的水平外边距。
{@endtemplate}

如果为 null,则使用 [DataTableThemeData.columnSpacing]。该值默认为 56.0,以符合 Material Design 规范。

### columns

表格中各列的配置与标签。

### dataRowColor

{@template material_ui.dataTable.dataRowColor}
数据行的背景颜色。

实际生效的背景颜色可以依赖 [WidgetState] 状态,即该行是否处于选中、按下、悬停、聚焦、禁用或启用状态。该颜色会以叠加层的形式绘制在行上。为确保行的 [InkWell](在按下、悬停和聚焦时)可见,建议使用半透明的背景颜色。

如果 [DataRow.onSelectChanged] 或 [DataRow.onLongPress] 为 null,该行的 [InkWell] 将被禁用。
{@endtemplate}

如果为 null,则使用 [DataTableThemeData.dataRowColor]。默认情况下,除非被选中,否则背景颜色为透明。选中的行会呈现半透明灰色。如需为单独的行设置不同颜色,请参见 [DataRow.color]。

{@template material_ui.DataTable.dataRowColor}

```dart
DataTable(
  dataRowColor: WidgetStateProperty.resolveWith<Color?>((Set<WidgetState> states) {
    if (states.contains(WidgetState.selected)) {
      return Theme.of(context).colorScheme.primary.withValues(alpha: 0.08);
    }
    return null;  // 使用默认值。
  }),
  columns: _columns,
  rows: _rows,
)
```

另请参阅:

- 关于叠加层颜色以及它们如何与组件状态对应的 Material Design 规范: <https://material.io/design/interaction/states.html#anatomy>。
  {@endtemplate}

### dataRowHeight

无 setter
{@template material_ui.dataTable.dataRowHeight}
每一行(不含包含列标题的行)的高度。
{@endtemplate}

如果为 null,则使用 [DataTableThemeData.dataRowHeight]。该值默认为 [kMinInteractiveDimension],以符合 Material Design 规范。

### dataRowMaxHeight

{@template material_ui.dataTable.dataRowMaxHeight}
每一行(不含包含列标题的行)的最大高度。
{@endtemplate}

如果为 null,则使用 [DataTableThemeData.dataRowMaxHeight]。该值默认为 [kMinInteractiveDimension],以符合 Material Design 规范。

### dataRowMinHeight

{@template material_ui.dataTable.dataRowMinHeight}
每一行(不含包含列标题的行)的最小高度。
{@endtemplate}

如果为 null,则使用 [DataTableThemeData.dataRowMinHeight]。该值默认为 [kMinInteractiveDimension],以符合 Material Design 规范。

### dataTextStyle

{@template material_ui.dataTable.dataTextStyle}
数据行的文本样式。
{@endtemplate}

如果为 null,则使用 [DataTableThemeData.dataTextStyle]。默认情况下,文本样式为 [TextTheme.bodyMedium]。

### decoration

{@template material_ui.dataTable.decoration}
表格的背景与边框装饰。
{@endtemplate}

如果为 null,则使用 [DataTableThemeData.decoration]。默认情况下没有任何装饰。

### dividerThickness

{@template material_ui.dataTable.dividerThickness}
[TableRow] 之间出现的分隔线宽度。

必须大于或等于零。
{@endtemplate}

如果为 null,则使用 [DataTableThemeData.dividerThickness]。该值默认为 1.0。

### headingRowColor

{@template material_ui.dataTable.headingRowColor}
标题行的背景颜色。

实际生效的背景颜色可以依赖 [WidgetState] 状态,即在排序时该行是否处于按下、悬停或聚焦状态。该颜色会以叠加层的形式绘制在行上。为确保行的 [InkWell](在按下、悬停和聚焦时)可见,建议使用半透明颜色。
{@endtemplate}

如果为 null,则使用 [DataTableThemeData.headingRowColor]。

{@template material_ui.DataTable.headingRowColor}

```dart
DataTable(
  columns: _columns,
  rows: _rows,
  headingRowColor: WidgetStateProperty.resolveWith<Color?>((Set<WidgetState> states) {
    if (states.contains(WidgetState.hovered)) {
      return Theme.of(context).colorScheme.primary.withValues(alpha: 0.08);
    }
    return null;  // 使用默认值。
  }),
)
```

另请参阅:

- 关于叠加层颜色以及它们如何与组件状态对应的 Material Design 规范: <https://material.io/design/interaction/states.html#anatomy>。
  {@endtemplate}

### headingRowHeight

{@template material_ui.dataTable.headingRowHeight}
标题行的高度。
{@endtemplate}

如果为 null,则使用 [DataTableThemeData.headingRowHeight]。该值默认为 56.0,以符合 Material Design 规范。

### headingTextStyle

{@template material_ui.dataTable.headingTextStyle}
标题行的文本样式。
{@endtemplate}

如果为 null,则使用 [DataTableThemeData.headingTextStyle]。默认情况下,文本样式为 [TextTheme.titleSmall]。

### horizontalMargin

{@template material_ui.dataTable.horizontalMargin}
表格边缘与每行第一个及最后一个单元格内容之间的水平外边距。

在显示复选框时,这也是复选框与第一个数据列内容之间的外边距。
{@endtemplate}

如果为 null,则使用 [DataTableThemeData.horizontalMargin]。该值默认为 24.0,以符合 Material Design 规范。

如果 [checkboxHorizontalMargin] 为 null,则 [horizontalMargin] 同时也是表格边缘与复选框之间的外边距,以及复选框与第一个数据列内容之间的外边距。

### onSelectAll

当用户通过标题行中的复选框选中或取消选中所有行时调用。

如果此项为 null,则改为适当地调用表格中每一行的 [DataRow.onSelectChanged] 回调。

如需控制某一行是否可选,请参见 [DataRow.onSelectChanged]。此回调仅在存在可选行时才有意义。

### rows

表格中每一行要显示的数据(不含包含列标题的行)。

该列表可以为空。

### showBottomBorder

是否在表格底部显示边框。

默认情况下,底部不显示边框,以便通过 [decoration] 定义表格周围的边框。

### showCheckboxColumn

{@template material_ui.dataTable.showCheckboxColumn}
该组件是否应为可选行显示复选框。

如果为 true,每个可选行的开头都会放置一个 [Checkbox]。但是,如果任何行都未设置 [DataRow.onSelectChanged],即使该值为 true,也不会放置复选框。

如果为 false,所有行都不会显示 [Checkbox]。
{@endtemplate}

### sortAscending

[sortColumnIndex] 所指的列(如果存在)是否按升序排序。

如果为 true,排序方向为升序(即当前排序列中值最小的行排在表格最前面)。

如果为 false,排序方向为降序(即当前排序列中值最小的行排在表格最后面)。

升序用一个向上的箭头表示。

### sortColumnIndex

当前主排序键所在的列。

如果非 null,表示数据按指定的列排序。该数值必须对应 [columns] 中相关列的索引。

设置此项会使相应的列显示排序指示器。

如果此项为 null,则表示表格的排序顺序不对应任何一列。

排序方向由 [sortAscending] 指定。
