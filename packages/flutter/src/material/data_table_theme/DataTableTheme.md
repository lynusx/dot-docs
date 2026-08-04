---
title: DataTableTheme
slug: DataTableTheme-class
---

Applies a data table theme to descendant [DataTable] widgets.

Descendant widgets obtain the current theme's [DataTableTheme] object using [DataTableTheme.of]. When a widget uses [DataTableTheme.of], it is automatically rebuilt if the theme later changes.

A data table theme can be specified as part of the overall Material theme using [ThemeData.dataTableTheme].

See also:

- [DataTableThemeData], which describes the actual configuration of a data table theme.

## 构造函数

### new

```dart
const DataTableTheme({
  Key? key,
  required DataTableThemeData data,
  required Widget child,
})
```

Constructs a data table theme that configures all descendant [DataTable] widgets.

## 静态方法

### of

```dart
DataTableThemeData of(BuildContext context)
```

Returns the configuration [data] from the closest [DataTableTheme] ancestor. If there is no ancestor, it returns [ThemeData.dataTableTheme]. Applications can assume that the returned value will not be null.

Typical usage is as follows:

```dart
DataTableThemeData theme = DataTableTheme.of(context);
```

## 实例属性

### data
The properties used for all descendant [DataTable] widgets.

