---
title: DataTableThemeData
slug: DataTableThemeData-class
---

为后代 [DataTable] 组件定义默认属性值。

后代组件通过 [DataTableTheme.of] 获取当前的 [DataTableThemeData] 对象。可以使用 [DataTableThemeData.copyWith] 自定义 [DataTableThemeData] 实例。

通常通过 [ThemeData.dataTableTheme] 将 [DataTableThemeData] 指定为整体 [Theme] 的一部分。

[DataTableThemeData] 的所有属性默认均为 `null`。当属性为空时，[DataTable] 会使用 [ThemeData] 中的值（如果存在）；否则会基于整体 [Theme] 的 textTheme 和 colorScheme 提供自己的默认值。详情请参阅 [DataTable] 各个属性的说明。

另请参阅：

- [ThemeData]，用于描述应用程序的整体主题信息。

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

创建一个可用于 [ThemeData.dataTableTheme] 的主题。

## 静态方法

### lerp

```dart
DataTableThemeData lerp(
  DataTableThemeData a,
  DataTableThemeData b,
  double t,
)
```

在两个 [DataTableThemeData] 对象之间进行线性插值。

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

如果指定，则覆盖 [DataRow.mouseCursor] 的默认值。

### dataRowHeight

无设置器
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

如果指定，则覆盖 [DataColumn.mouseCursor] 的默认值。

### headingRowAlignment

如果指定，则覆盖 [DataColumn.headingRowAlignment] 的默认值。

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

创建此对象的一个副本，并将给定字段替换为新值。
