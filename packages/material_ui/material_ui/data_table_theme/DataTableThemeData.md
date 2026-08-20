---
title: DataTableThemeData
slug: DataTableThemeData-class
---

Defines default property values for descendant [DataTable] widgets.

Descendant widgets obtain the current [DataTableThemeData] object using [DataTableTheme.of]. Instances of [DataTableThemeData] can be customized with [DataTableThemeData.copyWith].

Typically a [DataTableThemeData] is specified as part of the overall [Theme] with [ThemeData.dataTableTheme].

All [DataTableThemeData] properties are `null` by default. When null, the [DataTable] will use the values from [ThemeData] if they exist, otherwise it will provide its own defaults based on the overall [Theme]'s textTheme and colorScheme. See the individual [DataTable] properties for details.

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const DataTableThemeData({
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
  double? dividerThickness,
  double? checkboxHorizontalMargin,
  WidgetStateProperty<MouseCursor?>? headingCellCursor,
  WidgetStateProperty<MouseCursor?>? dataRowCursor,
  MainAxisAlignment? headingRowAlignment,
})
```

Creates a theme that can be used for [ThemeData.dataTableTheme].

## 静态方法

### lerp

```dart
DataTableThemeData lerp(
  DataTableThemeData a,
  DataTableThemeData b,
  double t,
)
```

Linearly interpolate between two [DataTableThemeData]s.

{@macro dart.ui.shadow.lerp}

## 实例属性

### checkboxHorizontalMargin

{@macro material_ui.dataTable.checkboxHorizontalMargin}

### columnSpacing

{@macro material_ui.dataTable.columnSpacing}

### dataRowColor

{@macro material_ui.dataTable.dataRowColor}
{@macro material_ui.DataTable.dataRowColor}

### dataRowCursor

If specified, overrides the default value of [DataRow.mouseCursor].

### dataRowHeight

no setter
{@macro material_ui.dataTable.dataRowHeight}

### dataRowMaxHeight

{@macro material_ui.dataTable.dataRowMaxHeight}

### dataRowMinHeight

{@macro material_ui.dataTable.dataRowMinHeight}

### dataTextStyle

{@macro material_ui.dataTable.dataTextStyle}

### decoration

{@macro material_ui.dataTable.decoration}

### dividerThickness

{@macro material_ui.dataTable.dividerThickness}

### headingCellCursor

If specified, overrides the default value of [DataColumn.mouseCursor].

### headingRowAlignment

If specified, overrides the default value of [DataColumn.headingRowAlignment].

### headingRowColor

{@macro material_ui.dataTable.headingRowColor}
{@macro material_ui.DataTable.headingRowColor}

### headingRowHeight

{@macro material_ui.dataTable.headingRowHeight}

### headingTextStyle

{@macro material_ui.dataTable.headingTextStyle}

### horizontalMargin

{@macro material_ui.dataTable.horizontalMargin}

## 实例方法

### copyWith

```dart
DataTableThemeData copyWith({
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
  double? dividerThickness,
  double? checkboxHorizontalMargin,
  WidgetStateProperty<MouseCursor?>? headingCellCursor,
  WidgetStateProperty<MouseCursor?>? dataRowCursor,
  MainAxisAlignment? headingRowAlignment,
})
```

Creates a copy of this object but with the given fields replaced with the new values.
