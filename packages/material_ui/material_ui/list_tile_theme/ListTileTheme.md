---
title: ListTileTheme
slug: ListTileTheme-class
---

An inherited widget that defines color and style parameters for [ListTile]s in this widget's subtree.

Values specified here are used for [ListTile] properties that are not given an explicit non-null value.

The [Drawer] widget specifies a tile theme for its children which sets [style] to [ListTileStyle.drawer].

## 构造函数

### new

```dart
const ListTileTheme({
  super.key,
  ListTileThemeData? data,
  bool? _dense,
  ShapeBorder? shape,
  ListTileStyle? _style,
  Color? selectedColor,
  Color? iconColor,
  Color? textColor,
  EdgeInsetsGeometry? contentPadding,
  Color? tileColor,
  Color? selectedTileColor,
  bool? enableFeedback,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  double? horizontalTitleGap,
  double? minVerticalPadding,
  double? minLeadingWidth,
  ListTileControlAffinity? controlAffinity,
  required super.child,
})
```

Creates a list tile theme that defines the color and style parameters for descendant [ListTile]s.

Only the [data] parameter should be used. The other parameters are redundant (are now obsolete) and will be deprecated in a future update.

## 静态方法

### merge

```dart
Widget merge({
  Key? key,
  bool? dense,
  ShapeBorder? shape,
  ListTileStyle? style,
  Color? selectedColor,
  Color? iconColor,
  Color? textColor,
  TextStyle? titleTextStyle,
  TextStyle? subtitleTextStyle,
  TextStyle? leadingAndTrailingTextStyle,
  EdgeInsetsGeometry? contentPadding,
  Color? tileColor,
  Color? selectedTileColor,
  bool? enableFeedback,
  double? horizontalTitleGap,
  double? minVerticalPadding,
  double? minLeadingWidth,
  double? minTileHeight,
  ListTileTitleAlignment? titleAlignment,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  VisualDensity? visualDensity,
  ListTileControlAffinity? controlAffinity,
  bool? isThreeLine,
  required Widget child,
})
```

Creates a list tile theme that controls the color and style parameters for [ListTile]s, and merges in the current list tile theme, if any.

### of

```dart
ListTileThemeData of(BuildContext context)
```

The [data] property of the closest instance of this class that encloses the given context.

If there is no enclosing [ListTileTheme] widget, then [ThemeData.listTileTheme] is used (see [Theme.of]).

Typical usage is as follows:

```dart
ListTileThemeData theme = ListTileTheme.of(context);
```

## 实例属性

### contentPadding

no setter
Overrides the default value of [ListTile.contentPadding].

This property is obsolete: please use the [data] [ListTileThemeData.contentPadding] property instead.

### controlAffinity

no setter
Overrides the default value of [CheckboxListTile.controlAffinity] or [ExpansionTile.controlAffinity] or [SwitchListTile.controlAffinity] or [RadioListTile.controlAffinity]

This property is obsolete: please use the [ListTileThemeData.controlAffinity] property instead.

### data

no setter
The configuration of this theme.

### dense

no setter
Overrides the default value of [ListTile.dense].

This property is obsolete: please use the [data] [ListTileThemeData.dense] property instead.

### enableFeedback

no setter
Overrides the default value of [ListTile.enableFeedback].

This property is obsolete: please use the [data] [ListTileThemeData.enableFeedback] property instead.

### horizontalTitleGap

no setter
Overrides the default value of [ListTile.horizontalTitleGap].

This property is obsolete: please use the [data] [ListTileThemeData.horizontalTitleGap] property instead.

### iconColor

no setter
Overrides the default value of [ListTile.iconColor].

This property is obsolete: please use the [data] [ListTileThemeData.iconColor] property instead.

### minLeadingWidth

no setter
Overrides the default value of [ListTile.minLeadingWidth].

This property is obsolete: please use the [data] [ListTileThemeData.minLeadingWidth] property instead.

### minVerticalPadding

no setter
Overrides the default value of [ListTile.minVerticalPadding].

This property is obsolete: please use the [data] [ListTileThemeData.minVerticalPadding] property instead.

### selectedColor

no setter
Overrides the default value of [ListTile.selectedColor].

This property is obsolete: please use the [data] [ListTileThemeData.selectedColor] property instead.

### selectedTileColor

no setter
Overrides the default value of [ListTile.selectedTileColor].

This property is obsolete: please use the [data] [ListTileThemeData.selectedTileColor] property instead.

### shape

no setter
Overrides the default value of [ListTile.shape].

This property is obsolete: please use the [data] [ListTileThemeData.shape] property instead.

### style

no setter
Overrides the default value of [ListTile.style].

This property is obsolete: please use the [data] [ListTileThemeData.style] property instead.

### textColor

no setter
Overrides the default value of [ListTile.textColor].

This property is obsolete: please use the [data] [ListTileThemeData.textColor] property instead.

### tileColor

no setter
Overrides the default value of [ListTile.tileColor].

This property is obsolete: please use the [data] [ListTileThemeData.tileColor] property instead.
