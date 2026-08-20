---
title: SnackBarThemeData
slug: SnackBarThemeData-class
---

Customizes default property values for [SnackBar] widgets.

Descendant widgets obtain the current [SnackBarThemeData] object using [SnackBarTheme.of]. Instances of [SnackBarThemeData] can be customized with [SnackBarThemeData.copyWith].

Typically a [SnackBarThemeData] is specified as part of the overall [Theme] with [ThemeData.snackBarTheme]. The default for [ThemeData.snackBarTheme] provides all `null` properties.

All [SnackBarThemeData] properties are `null` by default. When null, the [SnackBar] will provide its own defaults.

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const SnackBarThemeData({
  Color? backgroundColor,
  Color? actionTextColor,
  Color? disabledActionTextColor,
  TextStyle? contentTextStyle,
  double? elevation,
  ShapeBorder? shape,
  SnackBarBehavior? behavior,
  double? width,
  EdgeInsets? insetPadding,
  bool? showCloseIcon,
  Color? closeIconColor,
  double? actionOverflowThreshold,
  Color? actionBackgroundColor,
  Color? disabledActionBackgroundColor,
  DismissDirection? dismissDirection,
})
```

Creates a theme that can be used for [ThemeData.snackBarTheme].

The [elevation] must be null or non-negative.

## 静态方法

### lerp

```dart
SnackBarThemeData lerp(
  SnackBarThemeData? a,
  SnackBarThemeData? b,
  double t,
)
```

Linearly interpolate between two SnackBar Themes.

{@macro dart.ui.shadow.lerp}

## 实例属性

### actionBackgroundColor

Overrides default value for [SnackBarAction.backgroundColor].

If null, [SnackBarAction] falls back to [Colors.transparent].

### actionOverflowThreshold

Overrides the default value for [SnackBar.actionOverflowThreshold].

Must be a value between 0 and 1, if present.

### actionTextColor

Overrides the default value for [SnackBarAction.textColor].

If null, [SnackBarAction] defaults to [ColorScheme.secondary] of [ThemeData.colorScheme].

### backgroundColor

Overrides the default value for [SnackBar.backgroundColor].

If null, [SnackBar] defaults to dark grey: `Color(0xFF323232)`.

### behavior

Overrides the default value for [SnackBar.behavior].

If null, [SnackBar] will default to [SnackBarBehavior.fixed].

### closeIconColor

Overrides the default value for [SnackBar.closeIconColor].

This value is only used if [showCloseIcon] is true.

### contentTextStyle

Used to configure the [DefaultTextStyle] for the [SnackBar.content] widget.

If null, [SnackBar] defines its default.

### disabledActionBackgroundColor

Overrides default value for [SnackBarAction.disabledBackgroundColor].

If null, [SnackBarAction] falls back to [Colors.transparent].

### disabledActionTextColor

Overrides the default value for [SnackBarAction.disabledTextColor].

If null, [SnackBarAction] defaults to [ColorScheme.onSurface] with its opacity set to 0.30 if the [Theme]'s brightness is [Brightness.dark], 0.38 otherwise.

### dismissDirection

Overrides the default value for [SnackBar.dismissDirection].

If null, [SnackBar] will default to [DismissDirection.down].

### elevation

Overrides the default value for [SnackBar.elevation].

If null, [SnackBar] uses a default of 6.0.

### insetPadding

Overrides the default value for [SnackBar.margin].

This value is only used when [behavior] is [SnackBarBehavior.floating].

### shape

Overrides the default value for [SnackBar.shape].

If null, [SnackBar] provides different defaults depending on the [SnackBarBehavior]. For [SnackBarBehavior.fixed], no overriding shape is specified, so the [SnackBar] is rectangular. For [SnackBarBehavior.floating], it uses a [RoundedRectangleBorder] with a circular corner radius of 4.0.

### showCloseIcon

Overrides the default value for [SnackBar.showCloseIcon].

Whether to show an optional "Close" icon.

### width

Overrides the default value for [SnackBar.width].

If this property is null, then the snack bar will take up the full device width less the margin. This value is only used when [behavior] is [SnackBarBehavior.floating].

## 实例方法

### copyWith

```dart
SnackBarThemeData copyWith({
  Color? backgroundColor,
  Color? actionTextColor,
  Color? disabledActionTextColor,
  TextStyle? contentTextStyle,
  double? elevation,
  ShapeBorder? shape,
  SnackBarBehavior? behavior,
  double? width,
  EdgeInsets? insetPadding,
  bool? showCloseIcon,
  Color? closeIconColor,
  double? actionOverflowThreshold,
  Color? actionBackgroundColor,
  Color? disabledActionBackgroundColor,
  DismissDirection? dismissDirection,
})
```

Creates a copy of this object with the given fields replaced with the new values.
