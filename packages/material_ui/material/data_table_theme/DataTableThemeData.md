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

{@macro flutter.material.dataTable.checkboxHorizontalMargin}

### columnSpacing

{@macro flutter.material.dataTable.columnSpacing}

### dataRowColor

{@macro flutter.material.dataTable.dataRowColor}
{@macro flutter.material.DataTable.dataRowColor}

### dataRowCursor

If specified, overrides the default value of [DataRow.mouseCursor].

### dataRowHeight

no setter
{@macro flutter.material.dataTable.dataRowHeight}

### dataRowMaxHeight

{@macro flutter.material.dataTable.dataRowMaxHeight}

### dataRowMinHeight

{@macro flutter.material.dataTable.dataRowMinHeight}

### dataTextStyle

{@macro flutter.material.dataTable.dataTextStyle}

### decoration

{@macro flutter.material.dataTable.decoration}

### dividerThickness

{@macro flutter.material.dataTable.dividerThickness}

### headingCellCursor

If specified, overrides the default value of [DataColumn.mouseCursor].

### headingRowAlignment

If specified, overrides the default value of [DataColumn.headingRowAlignment].

### headingRowColor

{@macro flutter.material.dataTable.headingRowColor}
{@macro flutter.material.DataTable.headingRowColor}

### headingRowHeight

{@macro flutter.material.dataTable.headingRowHeight}

### headingTextStyle

{@macro flutter.material.dataTable.headingTextStyle}

### horizontalMargin

{@macro flutter.material.dataTable.horizontalMargin}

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
