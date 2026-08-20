---
title: InputDecorationTheme
slug: InputDecorationTheme-class
---

Defines the default appearance of [InputDecorator]s.

Descendant widgets obtain the current theme's [InputDecorationThemeData] using [InputDecorationTheme.of]. When a widget uses [InputDecorationTheme.of], it is automatically rebuilt if the theme later changes.

See also:

- [InputDecorationThemeData], which describes the actual configuration of an input decoration theme.
- [ThemeData.inputDecorationTheme], which specifies an input decoration theme as part of the overall Material theme.

## 构造函数

### new

```dart
const InputDecorationTheme({
  super.key,
  TextStyle? labelStyle,
  TextStyle? floatingLabelStyle,
  TextStyle? helperStyle,
  int? helperMaxLines,
  TextStyle? hintStyle,
  Duration? hintFadeDuration,
  int? hintMaxLines,
  TextStyle? errorStyle,
  int? errorMaxLines,
  FloatingLabelBehavior? floatingLabelBehavior,
  FloatingLabelAlignment? floatingLabelAlignment,
  bool? isDense,
  EdgeInsetsGeometry? contentPadding,
  bool? isCollapsed,
  Color? iconColor,
  TextStyle? prefixStyle,
  Color? prefixIconColor,
  BoxConstraints? prefixIconConstraints,
  TextStyle? suffixStyle,
  Color? suffixIconColor,
  BoxConstraints? suffixIconConstraints,
  TextStyle? counterStyle,
  bool? filled,
  Color? fillColor,
  BorderSide? activeIndicatorBorder,
  BorderSide? outlineBorder,
  Color? focusColor,
  Color? hoverColor,
  InputBorder? errorBorder,
  InputBorder? focusedBorder,
  InputBorder? focusedErrorBorder,
  InputBorder? disabledBorder,
  InputBorder? enabledBorder,
  InputBorder? border,
  bool? alignLabelWithHint,
  BoxConstraints? constraints,
  VisualDensity? visualDensity,
  InputDecorationThemeData? data,
  Widget? child,
})
```

Creates a [InputDecorationTheme] that controls visual parameters for descendant [InputDecorator]s.

## 静态方法

### of

```dart
InputDecorationThemeData of(BuildContext context)
```

Returns the closest [InputDecorationThemeData] instance given the build context.

If there is no enclosing [InputDecorationTheme] widget, then [ThemeData.inputDecorationTheme] is used.

Typical usage is as follows:

```dart
InputDecorationThemeData theme = InputDecorationTheme.of(context);
```

## 实例属性

### activeIndicatorBorder

no setter
The borderSide of the UnderlineInputBorder with `color` and `weight`.

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.activeIndicatorBorder] property in [data] instead.

### alignLabelWithHint

no setter
Overrides the default value for [InputDecoration.alignLabelWithHint].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.alignLabelWithHint] property in [data] instead.

### border

no setter
Overrides the default value for [InputDecoration.border].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.border] property in [data] instead.

### constraints

no setter
Overrides the default value for [InputDecoration.constraints].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.constraints] property in [data] instead.

### contentPadding

no setter
Overrides the default value for [InputDecoration.contentPadding].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.contentPadding] property in [data] instead.

### counterStyle

no setter
Overrides the default value for [InputDecoration.counterStyle].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.counterStyle] property in [data] instead.

### data

no setter
The properties used for all descendant [TabBar] widgets.

### disabledBorder

no setter
Overrides the default value for [InputDecoration.disabledBorder].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.disabledBorder] property in [data] instead.

### enabledBorder

no setter
Overrides the default value for [InputDecoration.enabledBorder].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.enabledBorder] property in [data] instead.

### errorBorder

no setter
Overrides the default value for [InputDecoration.errorBorder].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.errorBorder] property in [data] instead.

### errorMaxLines

no setter
Overrides the default value for [InputDecoration.errorMaxLines].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.errorMaxLines] property in [data] instead.

### errorStyle

no setter
Overrides the default value for [InputDecoration.errorStyle].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.errorStyle] property in [data] instead.

### fillColor

no setter
Overrides the default value for [InputDecoration.fillColor].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.fillColor] property in [data] instead.

### filled

no setter
Overrides the default value for [InputDecoration.filled].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.filled] property in [data] instead.

### floatingLabelAlignment

no setter
Overrides the default value for [InputDecoration.floatingLabelAlignment].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.floatingLabelAlignment] property in [data] instead.

### floatingLabelBehavior

no setter
Overrides the default value for [InputDecoration.floatingLabelBehavior].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.floatingLabelBehavior] property in [data] instead.

### floatingLabelStyle

no setter
Overrides the default value for [InputDecoration.floatingLabelStyle].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.floatingLabelStyle] property in [data] instead.

### focusColor

no setter
Overrides the default value for [InputDecoration.focusColor].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.focusColor] property in [data] instead.

### focusedBorder

no setter
Overrides the default value for [InputDecoration.focusedBorder].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.focusedBorder] property in [data] instead.

### focusedErrorBorder

no setter
Overrides the default value for [InputDecoration.focusedErrorBorder].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.focusedErrorBorder] property in [data] instead.

### helperMaxLines

no setter
Overrides the default value for [InputDecoration.helperMaxLines].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.helperMaxLines] property in [data] instead.

### helperStyle

no setter
Overrides the default value for [InputDecoration.floatingLabelStyle].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.helperStyle] property in [data] instead.

### hintFadeDuration

no setter
Overrides the default value for [InputDecoration.hintFadeDuration].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.hintFadeDuration] property in [data] instead.

### hintMaxLines

no setter
Overrides the default value for [InputDecoration.hintMaxLines].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.hintMaxLines] property in [data] instead.

### hintStyle

no setter
Overrides the default value for [InputDecoration.hintStyle].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.hintStyle] property in [data] instead.

### hoverColor

no setter
Overrides the default value for [InputDecoration.hoverColor].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.hoverColor] property in [data] instead.

### iconColor

no setter
Overrides the default value for [InputDecoration.iconColor].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.iconColor] property in [data] instead.

### isCollapsed

no setter
Overrides the default value for [InputDecoration.isCollapsed].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.isCollapsed] property in [data] instead.

### isDense

no setter
Overrides the default value for [InputDecoration.isDense].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.isDense] property in [data] instead.

### labelStyle

no setter
Overrides the default value for [InputDecoration.labelStyle].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.labelStyle] property in [data] instead.

### outlineBorder

no setter
The borderSide of the OutlineInputBorder with `color` and `weight`.

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.outlineBorder] property in [data] instead.

### prefixIconColor

no setter
Overrides the default value for [InputDecoration.prefixIconColor].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.prefixIconColor] property in [data] instead.

### prefixIconConstraints

no setter
Overrides the default value for [InputDecoration.prefixIconConstraints].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.prefixIconConstraints] property in [data] instead.

### prefixStyle

no setter
Overrides the default value for [InputDecoration.prefixStyle].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.prefixStyle] property in [data] instead.

### suffixIconColor

no setter
Overrides the default value for [InputDecoration.suffixIconColor].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.suffixIconColor] property in [data] instead.

### suffixIconConstraints

no setter
Overrides the default value for [InputDecoration.suffixIconConstraints].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.suffixIconConstraints] property in [data] instead.

### suffixStyle

no setter
Overrides the default value for [InputDecoration.suffixStyle].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.suffixStyle] property in [data] instead.

### visualDensity

no setter
Overrides the default value for [InputDecoration.visualDensity].

This property is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.visualDensity] property in [data] instead.

## 实例方法

### copyWith

```dart
InputDecorationTheme copyWith({
  TextStyle? labelStyle,
  TextStyle? floatingLabelStyle,
  TextStyle? helperStyle,
  int? helperMaxLines,
  TextStyle? hintStyle,
  Duration? hintFadeDuration,
  int? hintMaxLines,
  TextStyle? errorStyle,
  int? errorMaxLines,
  FloatingLabelBehavior? floatingLabelBehavior,
  FloatingLabelAlignment? floatingLabelAlignment,
  bool? isDense,
  EdgeInsetsGeometry? contentPadding,
  bool? isCollapsed,
  Color? iconColor,
  TextStyle? prefixStyle,
  Color? prefixIconColor,
  BoxConstraints? prefixIconConstraints,
  TextStyle? suffixStyle,
  Color? suffixIconColor,
  BoxConstraints? suffixIconConstraints,
  TextStyle? counterStyle,
  bool? filled,
  Color? fillColor,
  BorderSide? activeIndicatorBorder,
  BorderSide? outlineBorder,
  Color? focusColor,
  Color? hoverColor,
  InputBorder? errorBorder,
  InputBorder? focusedBorder,
  InputBorder? focusedErrorBorder,
  InputBorder? disabledBorder,
  InputBorder? enabledBorder,
  InputBorder? border,
  bool? alignLabelWithHint,
  BoxConstraints? constraints,
  VisualDensity? visualDensity,
})
```

Creates a copy of this object but with the given fields replaced with the new values.

This method is obsolete and will be deprecated in a future release: please use the [InputDecorationThemeData.copyWith] instead.

### merge

```dart
InputDecorationTheme merge(InputDecorationTheme? other)
```

Returns a copy of this InputDecorationTheme where the non-null fields in the given InputDecorationTheme override the corresponding nullable fields in this InputDecorationTheme.

The non-nullable fields of InputDecorationTheme, such as [floatingLabelBehavior], [isDense], [isCollapsed], [filled], and [alignLabelWithHint] cannot be overridden.

In other words, the fields of the provided [InputDecorationTheme] are used to fill in the unspecified and nullable fields of this InputDecorationTheme.
