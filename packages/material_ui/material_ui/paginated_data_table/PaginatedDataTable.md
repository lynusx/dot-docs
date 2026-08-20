---
title: PaginatedDataTable
slug: PaginatedDataTable-class
---

A table that follows the [Material 2](https://material.io/go/design-data-tables) design specification, using multiple pages to display data.

A paginated data table shows [rowsPerPage] rows of data per page and provides controls for showing other pages.

Data is read lazily from a [DataTableSource]. The widget is presented as a [Card].

If the [key] is a [PageStorageKey], the [initialFirstRowIndex] is persisted to [PageStorage].

<callout-box>

This sample shows how to display a [DataTable] with three columns: name, age, and role. The columns are defined by three [DataColumn] objects. The table contains three rows of data for three example users, the data for which is defined by three [DataRow] objects.

{@macro material_ui.dartpad_guide}

{@example /example/lib/paginated_data_table/paginated_data_table.0.dart#body}

</callout-box>

<callout-box>

This example shows how paginated data tables can supported sorted data.

{@macro material_ui.dartpad_guide}

{@example /example/lib/paginated_data_table/paginated_data_table.1.dart#body}

</callout-box>

See also:

- [DataTable], which is not paginated.
- `TableView` from the [two_dimensional_scrollables](https://pub.dev/packages/two_dimensional_scrollables) package, for displaying large amounts of data without pagination.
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

Creates a widget describing a paginated [DataTable] on a [Card].

The [header] should give the card's header, typically a [Text] widget.

The [columns] argument must be a list of as many [DataColumn] objects as the table is to have columns, ignoring the leading checkbox column if any. The [columns] argument must have a length greater than zero and cannot be null.

If the table is sorted, the column that provides the current primary key should be specified by index in [sortColumnIndex], 0 meaning the first column in [columns], 1 being the next one, and so forth.

The actual sort order can be specified using [sortAscending]; if the sort order is ascending, this should be true (the default), otherwise it should be false.

The [source] should be a long-lived [DataTableSource]. The same source should be provided each time a particular [PaginatedDataTable] widget is created; avoid creating a new [DataTableSource] with each new instance of the [PaginatedDataTable] widget unless the data table really is to now show entirely different data from a new source.

Themed by [DataTableTheme]. [DataTableThemeData.decoration] is ignored. To modify the border or background color of the [PaginatedDataTable], use [CardTheme], since a [Card] wraps the inner [DataTable].

## 静态属性

### defaultRowsPerPage

The default value for [rowsPerPage].

Useful when initializing the field that will hold the current [rowsPerPage], when implemented [onRowsPerPageChanged].

## 实例属性

### actions

Icon buttons to show at the top end side of the table. The [header] must not be null to show the actions.

Typically, the exact actions included in this list will vary based on whether any rows are selected or not.

These should be size 24.0 with default padding (8.0).

### arrowHeadColor

Defines the color of the arrow heads in the footer.

### availableRowsPerPage

The options to offer for the rowsPerPage.

The current [rowsPerPage] must be a value in this list.

The values in this list should be sorted in ascending order.

### checkboxHorizontalMargin

Horizontal margin around the checkbox, if it is displayed.

If null, then [horizontalMargin] is used as the margin between the edge of the table and the checkbox, as well as the margin between the checkbox and the content in the first data column. This value defaults to 24.0.

### columnSpacing

The horizontal margin between the contents of each data column.

This value defaults to 56.0 to adhere to the Material Design specifications.

### columns

The configuration and labels for the columns in the table.

### controller

{@macro flutter.widgets.scroll_view.controller}

### dataRowHeight

no setter
The height of each row (excluding the row that contains column headings).

This value is optional and defaults to kMinInteractiveDimension if not specified.

### dataRowMaxHeight

The maximum height of each row (excluding the row that contains column headings).

This value is optional and defaults to [kMinInteractiveDimension] if not specified.

### dataRowMinHeight

The minimum height of each row (excluding the row that contains column headings).

This value is optional and defaults to [kMinInteractiveDimension] if not specified.

### dividerThickness

{@macro material_ui.dataTable.dividerThickness}

If null, [DataTableThemeData.dividerThickness] is used. This value defaults to 1.0.

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### header

The table card's optional header.

This is typically a [Text] widget, but can also be a [Row] of [TextButton]s. To show icon buttons at the top end side of the table with a header, set the [actions] property.

If items in the table are selectable, then, when the selection is not empty, the header is replaced by a count of the selected items. The [actions] are still visible when items are selected.

### headingRowColor

{@macro material_ui.dataTable.headingRowColor}

### headingRowHeight

The height of the heading row.

This value is optional and defaults to 56.0 if not specified.

### horizontalMargin

The horizontal margin between the edges of the table and the content in the first and last cells of each row.

When a checkbox is displayed, it is also the margin between the checkbox the content in the first data column.

This value defaults to 24.0 to adhere to the Material Design specifications.

If [checkboxHorizontalMargin] is null, then [horizontalMargin] is also the margin between the edge of the table and the checkbox, as well as the margin between the checkbox and the content in the first data column.

### initialFirstRowIndex

The index of the first row to display when the widget is first created.

### onPageChanged

Invoked when the user switches to another page.

The value is the index of the first row on the currently displayed page.

### onRowsPerPageChanged

Invoked when the user selects a different number of rows per page.

If this is null, then the value given by [rowsPerPage] will be used and no affordance will be provided to change the value.

### onSelectAll

Invoked when the user selects or unselects every row, using the checkbox in the heading row.

See [DataTable.onSelectAll].

### primary

{@template material_ui.paginated_data_table.primary}
Whether this is the primary scroll view associated with the parent [PrimaryScrollController].

When this is true, the scroll view is scrollable even if it does not have sufficient content to actually scroll. Otherwise, by default the user can only scroll the view if it has sufficient content. See [physics].

Also when true, the scroll view is used for default [ScrollAction]s. If a ScrollAction is not handled by an otherwise focused part of the application, the ScrollAction will be evaluated using this scroll view, for example, when executing [Shortcuts] key events like page up and down.

On iOS, this also identifies the scroll view that will scroll to top in response to a tap in the status bar.

Cannot be true while a [ScrollController] is provided to `controller`, only one ScrollController can be associated with a ScrollView.

Setting to false will explicitly prevent inheriting any [PrimaryScrollController].

Defaults to null. When null, and a controller is not provided, [PrimaryScrollController.shouldInherit] is used to decide automatic inheritance.

By default, the [PrimaryScrollController] that is injected by each [ModalRoute] is configured to automatically be inherited on mobile platforms for ScrollViews in the [Axis.vertical] scroll direction. Adding another to your app will override the PrimaryScrollController above it.
{@endtemplate}

### rowsPerPage

The number of rows to show on each page.

See also:

- [onRowsPerPageChanged]
- [defaultRowsPerPage]

### showCheckboxColumn

{@macro material_ui.dataTable.showCheckboxColumn}

### showEmptyRows

Controls the visibility of empty rows on the last page of a [PaginatedDataTable].

Defaults to `true`, which means empty rows will be populated on the last page of the table if there is not enough content. When set to `false`, empty rows will not be created.

### showFirstLastButtons

Flag to display the pagination buttons to go to the first and last pages.

### sortAscending

Whether the column mentioned in [sortColumnIndex], if any, is sorted in ascending order.

See [DataTable.sortAscending] for details.

### sortColumnIndex

The current primary sort key's column.

See [DataTable.sortColumnIndex] for details.

The direction of the sort is specified using [sortAscending].

### source

The data source which provides data to show in each row.

This object should generally have a lifetime longer than the [PaginatedDataTable] widget itself; it should be reused each time the [PaginatedDataTable] constructor is called.
