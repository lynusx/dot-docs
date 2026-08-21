---
title: PaginatedDataTable
slug: PaginatedDataTable-class
---

一种遵循 [Material 2](https://material.io/go/design-data-tables) 设计规范的表格，使用多页来显示数据。

分页数据表在每页显示 [rowsPerPage] 行数据，并提供切换到其他页面的控件。

数据从 [DataTableSource] 中惰性读取。此组件以 [Card] 的形式呈现。

如果 [key] 是 [PageStorageKey]，则 [initialFirstRowIndex] 会被持久化到 [PageStorage]。

<callout-box>

此示例展示了如何显示一个包含三列（姓名、年龄和角色）的 [DataTable]。这些列由三个 [DataColumn] 对象定义。该表格包含三行数据，对应三个示例用户，这些数据由三个 [DataRow] 对象定义。

{@macro material_ui.dartpad_guide}

{@example /example/lib/paginated_data_table/paginated_data_table.0.dart#body}

</callout-box>

<callout-box>

此示例展示了分页数据表如何支持排序数据。

{@macro material_ui.dartpad_guide}

{@example /example/lib/paginated_data_table/paginated_data_table.1.dart#body}

</callout-box>

另请参阅：

- [DataTable]，不支持分页的表格。
- [two_dimensional_scrollables](https://pub.dev/packages/two_dimensional_scrollables) 包中的 `TableView`，用于在不分页的情况下显示大量数据。
- <https://material.io/go/design-data-tables>

## 构造函数

### new

```dart
PaginatedDataTable({
  super.key,
  Widget? header,
  List<Widget>? actions,
  required List<DataColumn> columns,
  int? sortColumnIndex,
  bool sortAscending = true,
  ValueSetter<bool?>? onSelectAll,
  @Deprecated(
    'Migrate to use dataRowMinHeight and dataRowMaxHeight instead. '
    'This feature was deprecated after v3.7.0-5.0.pre.',
  )
  double? dataRowHeight,
  double? dataRowMinHeight,
  double? dataRowMaxHeight,
  double headingRowHeight = 56.0,
  double horizontalMargin = 24.0,
  double columnSpacing = 56.0,
  bool showCheckboxColumn = true,
  bool showFirstLastButtons = false,
  int? initialFirstRowIndex = 0,
  ValueChanged<int>? onPageChanged,
  int rowsPerPage = defaultRowsPerPage,
  List<int> availableRowsPerPage = const <int>[
    defaultRowsPerPage,
    defaultRowsPerPage * 2,
    defaultRowsPerPage * 5,
    defaultRowsPerPage * 10,
  ],
  ValueChanged<int?>? onRowsPerPageChanged,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  Color? arrowHeadColor,
  required DataTableSource source,
  double? checkboxHorizontalMargin,
  ScrollController? controller,
  bool? primary,
  WidgetStateProperty<Color?>? headingRowColor,
  double? dividerThickness,
  bool showEmptyRows = true,
})
```

创建一个组件，用于在 [Card] 上描述一个分页的 [DataTable]。

[header] 应给出卡片的页眉，通常是一个 [Text] 组件。

[columns] 参数必须是一个 [DataColumn] 对象列表，其数量与表格应有的列数相同（不含前导的复选框列，如果有的话）。[columns] 参数的长度必须大于零，且不能为 null。

如果表格已排序，应通过 [sortColumnIndex] 以索引形式指定提供当前主键的列，0 表示 [columns] 中的第一列，1 表示下一列，依此类推。

实际的排序方向可通过 [sortAscending] 指定；如果是升序排列，此值应为 true（默认值），否则应为 false。

[source] 应是一个生命周期较长的 [DataTableSource]。每次创建特定的 [PaginatedDataTable] 组件时，都应提供同一个数据源；除非数据表确实要显示来自新数据源的完全不同的数据，否则应避免在 [PaginatedDataTable] 组件每次创建新实例时都创建一个新的 [DataTableSource]。

主题由 [DataTableTheme] 控制。[DataTableThemeData.decoration] 会被忽略。要修改 [PaginatedDataTable] 的边框或背景颜色，请使用 [CardTheme]，因为 [Card] 包裹着内部的 [DataTable]。

## 静态属性

### defaultRowsPerPage

[rowsPerPage] 的默认值。

在初始化用于保存当前 [rowsPerPage] 的字段、以及实现 [onRowsPerPageChanged] 时很有用。

## 实例属性

### actions

显示在表格顶端一侧的图标按钮。要显示这些操作按钮，[header] 不能为 null。

通常，此列表中包含的具体操作会根据是否有行被选中而变化。

这些图标的尺寸应为 24.0，并使用默认内边距（8.0）。

### arrowHeadColor

定义页脚中箭头的颜色。

### availableRowsPerPage

可供选择的 rowsPerPage 选项。

当前的 [rowsPerPage] 必须是此列表中的一个值。

此列表中的值应按升序排列。

### checkboxHorizontalMargin

复选框周围的水平外边距（如果显示了复选框）。

如果为 null，则使用 [horizontalMargin] 作为表格边缘与复选框之间的外边距，以及复选框与第一个数据列内容之间的外边距。此值默认为 24.0。

### columnSpacing

每个数据列内容之间的水平间距。

此值默认为 56.0，以符合 Material Design 规范。

### columns

表格中各列的配置和标签。

### controller

{@macro flutter.widgets.scroll_view.controller}

### dataRowHeight

无 setter
每行的高度（不含包含列标题的那一行）。

此值是可选的，如果未指定，默认为 kMinInteractiveDimension。

### dataRowMaxHeight

每行的最大高度（不含包含列标题的那一行）。

此值是可选的，如果未指定，默认为 [kMinInteractiveDimension]。

### dataRowMinHeight

每行的最小高度（不含包含列标题的那一行）。

此值是可选的，如果未指定，默认为 [kMinInteractiveDimension]。

### dividerThickness

{@macro material_ui.dataTable.dividerThickness}

如果为 null，则使用 [DataTableThemeData.dividerThickness]。此值默认为 1.0。

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### header

数据表卡片的可选页眉。

通常是一个 [Text] 组件，但也可以是由多个 [TextButton] 组成的 [Row]。要在表格顶端一侧显示带页眉的图标按钮，需设置 [actions] 属性。

如果表格中的项可选中，那么在有选中项时，页眉会被替换为已选项的计数。选中项时，[actions] 仍然可见。

### headingRowColor

{@macro material_ui.dataTable.headingRowColor}

### headingRowHeight

标题行的高度。

此值是可选的，如果未指定，默认为 56.0。

### horizontalMargin

表格边缘与每行第一个和最后一个单元格内容之间的水平外边距。

显示复选框时，这也是复选框与第一个数据列内容之间的外边距。

此值默认为 24.0，以符合 Material Design 规范。

如果 [checkboxHorizontalMargin] 为 null，则 [horizontalMargin] 同时也是表格边缘与复选框之间的外边距，以及复选框与第一个数据列内容之间的外边距。

### initialFirstRowIndex

此组件首次创建时要显示的第一行的索引。

### onPageChanged

用户切换到另一页时调用。

该值为当前显示页面上第一行的索引。

### onRowsPerPageChanged

用户选择不同的每页行数时调用。

如果为 null，则使用 [rowsPerPage] 给定的值，且不提供更改该值的入口。

### onSelectAll

用户使用标题行中的复选框选中或取消选中所有行时调用。

参见 [DataTable.onSelectAll]。

### primary

{@template material_ui.paginated_data_table.primary}
是否为与父级 [PrimaryScrollController] 关联的主滚动视图。

当此值为 true 时，即使内容不足以实际滚动，滚动视图也是可滚动的。否则，默认情况下用户只有在内容足够多时才能滚动该视图。参见 [physics]。

同样，当此值为 true 时，此滚动视图会用于默认的 [ScrollAction]。如果某个 ScrollAction 未被应用中其他获得焦点的部分处理，则会使用此滚动视图来求值该 ScrollAction，例如在处理 [Shortcuts] 中 Page Up 和 Page Down 之类的按键事件时。

在 iOS 上，这还会标识出响应状态栏点击而滚动到顶部的滚动视图。

在向 `controller` 提供了 [ScrollController] 时不能为 true，因为一个 ScrollView 只能关联一个 ScrollController。

设置为 false 会显式阻止继承任何 [PrimaryScrollController]。

默认值为 null。当此值为 null 且未提供 controller 时，会使用 [PrimaryScrollController.shouldInherit] 决定是否自动继承。

默认情况下，每个 [ModalRoute] 注入的 [PrimaryScrollController] 都配置为在移动平台上自动被滚动方向为 [Axis.vertical] 的 ScrollView 继承。在应用中再添加一个会覆盖其上层的 PrimaryScrollController。
{@endtemplate}

### rowsPerPage

每页显示的行数。

另请参阅：

- [onRowsPerPageChanged]
- [defaultRowsPerPage]

### showCheckboxColumn

{@macro material_ui.dataTable.showCheckboxColumn}

### showEmptyRows

控制 [PaginatedDataTable] 最后一页空行的可见性。

默认为 `true`，表示如果内容不足，表格最后一页会填充空行。设置为 `false` 时，不会创建空行。

### showFirstLastButtons

用于显示跳转到第一页和最后一页的分页按钮的标志。

### sortAscending

[sortColumnIndex] 中提及的列（如果有）是否按升序排序。

详情参见 [DataTable.sortAscending]。

### sortColumnIndex

当前主排序键所在的列。

详情参见 [DataTable.sortColumnIndex]。

排序方向由 [sortAscending] 指定。

### source

为每行提供要显示数据的数据源。

此对象的生命周期通常应比 [PaginatedDataTable] 组件本身更长；每次调用 [PaginatedDataTable] 构造函数时都应复用它。
