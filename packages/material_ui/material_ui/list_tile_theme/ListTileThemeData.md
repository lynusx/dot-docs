---
title: ListTileThemeData
slug: ListTileThemeData-class
---

Used with [ListTileTheme] to define default property values for descendant [ListTile] widgets, as well as classes that build [ListTile]s, like [CheckboxListTile], [RadioListTile], and [SwitchListTile].

Descendant widgets obtain the current [ListTileThemeData] object using [ListTileTheme.of]. Instances of [ListTileThemeData] can be customized with [ListTileThemeData.copyWith].

A [ListTileThemeData] is often specified as part of the overall [Theme] with [ThemeData.listTileTheme].

All [ListTileThemeData] properties are `null` by default. When a theme property is null, the [ListTile] will provide its own default based on the overall [Theme]'s textTheme and colorScheme. See the individual [ListTile] properties for details.

The [Drawer] widget specifies a list tile theme for its children that defines [style] to be [ListTileStyle.drawer].

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const ListTileThemeData({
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
  double? horizontalTitleGap,
  double? minVerticalPadding,
  double? minLeadingWidth,
  bool? enableFeedback,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  VisualDensity? visualDensity,
  double? minTileHeight,
  ListTileTitleAlignment? titleAlignment,
  ListTileControlAffinity? controlAffinity,
  bool? isThreeLine,
})
```

Creates a [ListTileThemeData].

## 静态方法

### lerp

```dart
ListTileThemeData? lerp(
  ListTileThemeData? a,
  ListTileThemeData? b,
  double t,
)
```

Linearly interpolate between ListTileThemeData objects.

## 实例属性

### contentPadding

Overrides the default value of [ListTile.contentPadding].

### controlAffinity

If specified, overrides the default value of [CheckboxListTile.controlAffinity] or [ExpansionTile.controlAffinity] or [SwitchListTile.controlAffinity] or [RadioListTile.controlAffinity].

### dense

Overrides the default value of [ListTile.dense].

### enableFeedback

Overrides the default value of [ListTile.enableFeedback].

### horizontalTitleGap

Overrides the default value of [ListTile.horizontalTitleGap].

### iconColor

Overrides the default value of [ListTile.iconColor].

### isThreeLine

If specified, overrides the default value of [ListTile.isThreeLine] or [CheckboxListTile.isThreeLine] or [RadioListTile.isThreeLine] or [SwitchListTile.isThreeLine].

### leadingAndTrailingTextStyle

Overrides the default value of [ListTile.leadingAndTrailingTextStyle].

### minLeadingWidth

Overrides the default value of [ListTile.minLeadingWidth].

### minTileHeight

Overrides the default value of [ListTile.minTileHeight].

### minVerticalPadding

Overrides the default value of [ListTile.minVerticalPadding].

### mouseCursor

If specified, overrides the default value of [ListTile.mouseCursor].

### selectedColor

Overrides the default value of [ListTile.selectedColor].

### selectedTileColor

Overrides the default value of [ListTile.selectedTileColor].

### shape

Overrides the default value of [ListTile.shape].

### style

Overrides the default value of [ListTile.style].

### subtitleTextStyle

Overrides the default value of [ListTile.subtitleTextStyle].

### textColor

Overrides the default value of [ListTile.textColor].

### tileColor

Overrides the default value of [ListTile.tileColor].

### titleAlignment

If specified, overrides the default value of [ListTile.titleAlignment].

### titleTextStyle

Overrides the default value of [ListTile.titleTextStyle].

### visualDensity

If specified, overrides the default value of [ListTile.visualDensity].

## 实例方法

### copyWith

```dart
ListTileThemeData copyWith({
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
  double? horizontalTitleGap,
  double? minVerticalPadding,
  double? minLeadingWidth,
  double? minTileHeight,
  bool? enableFeedback,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  bool? isThreeLine,
  VisualDensity? visualDensity,
  ListTileTitleAlignment? titleAlignment,
  ListTileControlAffinity? controlAffinity,
})
```

Creates a copy of this object with the given fields replaced with the new values.
