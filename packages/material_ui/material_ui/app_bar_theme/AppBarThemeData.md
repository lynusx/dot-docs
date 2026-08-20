---
title: AppBarThemeData
slug: AppBarThemeData-class
---

Defines default property values for descendant [AppBar] widgets.

Descendant widgets obtain the current [AppBarThemeData] object using [AppBarTheme.of]. Instances of [AppBarThemeData] can be customized with [AppBarThemeData.copyWith].

Typically an [AppBarThemeData] is specified as part of the overall [Theme] with [ThemeData.appBarTheme].

All [AppBarThemeData] properties are `null` by default. When null, the [AppBar] will use the values from [ThemeData] if they exist, otherwise it will provide its own defaults. See the individual [AppBar] properties for details.

See also:

- [AppBar], which is the widget that this theme configures.
- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const AppBarThemeData({
  Color? backgroundColor,
  Color? foregroundColor,
  @Deprecated(
    'Use backgroundColor instead. '
    'This feature was deprecated after v3.33.0-0.2.pre.',
  )
  Color? color,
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
})
```

Creates an app bar theme that can be used with [ThemeData.appBarTheme].

## 静态方法

### lerp

```dart
AppBarThemeData lerp(AppBarThemeData a, AppBarThemeData b, double t)
```

Linearly interpolate between two app bar themes.

{@macro dart.ui.shadow.lerp}

## 实例属性

### actionsIconTheme

Overrides the default value of [AppBar.actionsIconTheme].

### actionsPadding

Overrides the default value of [AppBar.actionsPadding].

### backgroundColor

Overrides the default value of [AppBar.backgroundColor].

### centerTitle

Overrides the default value of [AppBar.centerTitle].

### elevation

Overrides the default value of [AppBar.elevation].

### foregroundColor

Overrides the default value of [AppBar.foregroundColor].

### iconTheme

Overrides the default value of [AppBar.iconTheme].

### leadingWidth

Overrides the default value of [AppBar.leadingWidth].

### scrolledUnderElevation

Overrides the default value of [AppBar.scrolledUnderElevation].

### shadowColor

Overrides the default value of [AppBar.shadowColor].

### shape

Overrides the default value of [AppBar.shape].

### surfaceTintColor

Overrides the default value of [AppBar.surfaceTintColor].

### systemOverlayStyle

Overrides the default value of [AppBar.systemOverlayStyle].

### titleSpacing

Overrides the default value of [AppBar.titleSpacing].

### titleTextStyle

Overrides the default value of [AppBar.titleTextStyle].

### toolbarHeight

Overrides the default value of [AppBar.toolbarHeight].

### toolbarTextStyle

Overrides the default value of [AppBar.toolbarTextStyle].

## 实例方法

### copyWith

```dart
AppBarThemeData copyWith({
  Color? backgroundColor,
  Color? foregroundColor,
  @Deprecated(
    'Use backgroundColor instead. '
    'This feature was deprecated after v3.33.0-0.2.pre.',
  )
  Color? color,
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
})
```

Creates a copy of this object but with the given fields replaced with the new values.
