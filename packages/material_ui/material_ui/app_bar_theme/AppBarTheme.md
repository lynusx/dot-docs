---
title: AppBarTheme
slug: AppBarTheme-class
---

Defines default property values for descendant [AppBar] widgets.

Descendant widgets obtain the current [AppBarThemeData] object with [AppBarTheme.of]. Instances of [AppBarThemeData] can be customized with [AppBarThemeData.copyWith].

Typically an [AppBarThemeData] is specified as part of the overall [Theme] with [ThemeData.appBarTheme].

All [AppBarTheme] properties are `null` by default. When null, the

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const AppBarTheme({
  super.key,
  @Deprecated(
    'Use backgroundColor instead. '
    'This feature was deprecated after v3.33.0-0.2.pre.',
  )
  Color? color,
  Color? backgroundColor,
  Color? foregroundColor,
  double? elevation,
  double? scrolledUnderElevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  ShapeBorder? shape,
  IconThemeData? iconTheme,
  IconThemeData? actionsIconTheme,
  bool? centerTitle,
  double? titleSpacing,
  double? leadingWidth,
  double? toolbarHeight,
  TextStyle? toolbarTextStyle,
  TextStyle? titleTextStyle,
  SystemUiOverlayStyle? systemOverlayStyle,
  EdgeInsetsGeometry? actionsPadding,
  AppBarThemeData? data,
  Widget? child,
})
```

Creates a theme that can be used for [ThemeData.appBarTheme].

## 静态方法

### lerp

```dart
AppBarTheme lerp(AppBarTheme? a, AppBarTheme? b, double t)
```

Linearly interpolate between two AppBar themes.

{@macro dart.ui.shadow.lerp}

### of

```dart
AppBarThemeData of(BuildContext context)
```

Retrieves the [AppBarThemeData] from the closest ancestor [AppBarTheme].

If there is no enclosing [AppBarTheme] widget, then [ThemeData.appBarTheme] is used.

Typical usage is as follows:

```dart
AppBarThemeData theme = AppBarTheme.of(context);
```

## 实例属性

### actionsIconTheme

no setter
Overrides the default value of [AppBar.actionsIconTheme] in all descendant [AppBar] widgets.

See also:

- [iconTheme], which overrides the default value of [AppBar.iconTheme] in all descendant [AppBar] widgets.
- [foregroundColor], which overrides the default value [AppBar.foregroundColor] in all descendant [AppBar] widgets.

### actionsPadding

no setter
Overrides the default value of [AppBar.actionsPadding] property in all descendant [AppBar] widgets.

### backgroundColor

no setter
Overrides the default value of [AppBar.backgroundColor] in all descendant [AppBar] widgets.

See also:

- [foregroundColor], which overrides the default value of [AppBar.foregroundColor] in all descendant [AppBar] widgets.

### centerTitle

no setter
Overrides the default value of [AppBar.centerTitle] property in all descendant [AppBar] widgets.

### data

no setter
The properties used for all descendant [AppBar] widgets.

### elevation

no setter
Overrides the default value of [AppBar.elevation] in all descendant [AppBar] widgets.

### foregroundColor

no setter
Overrides the default value of [AppBar.foregroundColor] in all descendant [AppBar] widgets.

See also:

- [backgroundColor], which overrides the default value of [AppBar.backgroundColor] in all descendant [AppBar] widgets.

### iconTheme

no setter
Overrides the default value of [AppBar.iconTheme] in all descendant [AppBar] widgets.

See also:

- [actionsIconTheme], which overrides the default value of [AppBar.actionsIconTheme] in all descendant [AppBar] widgets.
- [foregroundColor], which overrides the default value [AppBar.foregroundColor] in all descendant [AppBar] widgets.

### leadingWidth

no setter
Overrides the default value of the [AppBar.leadingWidth] property in all descendant [AppBar] widgets.

### scrolledUnderElevation

no setter
Overrides the default value of [AppBar.scrolledUnderElevation] in all descendant [AppBar] widgets.

### shadowColor

no setter
Overrides the default value of [AppBar.shadowColor] in all descendant [AppBar] widgets.

### shape

no setter
Overrides the default value of [AppBar.shape] in all descendant [AppBar] widgets.

### surfaceTintColor

no setter
Overrides the default value of [AppBar.surfaceTintColor] in all descendant [AppBar] widgets.

### systemOverlayStyle

no setter
Overrides the default value of [AppBar.systemOverlayStyle] property in all descendant [AppBar] widgets.

### titleSpacing

no setter
Overrides the default value of the obsolete [AppBar.titleSpacing] property in all descendant [AppBar] widgets.

If null, [AppBar] uses default value of [NavigationToolbar.kMiddleSpacing].

### titleTextStyle

no setter
Overrides the default value of [AppBar.titleTextStyle] property in all descendant [AppBar] widgets.

See also:

- [toolbarTextStyle], which overrides the default of [AppBar.toolbarTextStyle] in all descendant [AppBar] widgets.

### toolbarHeight

no setter
Overrides the default value of the [AppBar.toolbarHeight] property in all descendant [AppBar] widgets.

See also:

- [AppBar.preferredHeightFor], which computes the overall height of an AppBar widget, taking this value into account.

### toolbarTextStyle

no setter
Overrides the default value of the obsolete [AppBar.toolbarTextStyle] property in all descendant [AppBar] widgets.

See also:

- [titleTextStyle], which overrides the default of [AppBar.titleTextStyle] in all descendant [AppBar] widgets.

## 实例方法

### copyWith

```dart
AppBarTheme copyWith({
  IconThemeData? actionsIconTheme,
  @Deprecated(
    'Use backgroundColor instead. '
    'This feature was deprecated after v3.33.0-0.2.pre.',
  )
  Color? color,
  Color? backgroundColor,
  Color? foregroundColor,
  double? elevation,
  double? scrolledUnderElevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  ShapeBorder? shape,
  IconThemeData? iconTheme,
  bool? centerTitle,
  double? titleSpacing,
  double? leadingWidth,
  double? toolbarHeight,
  TextStyle? toolbarTextStyle,
  TextStyle? titleTextStyle,
  SystemUiOverlayStyle? systemOverlayStyle,
  EdgeInsetsGeometry? actionsPadding,
})
```

Creates a copy of this object with the given fields replaced with the new values.

This method is obsolete and will be deprecated in a future release: please use the [AppBarThemeData.copyWith] method instead.
