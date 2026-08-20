---
title: DialogTheme
slug: DialogTheme-class
---

Defines a theme for [Dialog] widgets.

Descendant widgets obtain the current [DialogThemeData] object using [DialogTheme.of]. Instances of [DialogThemeData] can be customized with [DialogThemeData.copyWith].

[titleTextStyle] and [contentTextStyle] are used in [AlertDialog]s and [SimpleDialog]s.

See also:

- [Dialog], a dialog that can be customized using this [DialogTheme].
- [AlertDialog], a dialog that can be customized using this [DialogTheme].
- [SimpleDialog], a dialog that can be customized using this [DialogTheme].
- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const DialogTheme({
  super.key,
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  ShapeBorder? shape,
  AlignmentGeometry? alignment,
  Color? iconColor,
  TextStyle? titleTextStyle,
  TextStyle? contentTextStyle,
  EdgeInsetsGeometry? actionsPadding,
  Color? barrierColor,
  EdgeInsets? insetPadding,
  Clip? clipBehavior,
  DialogThemeData? data,
  Widget? child,
})
```

Creates a dialog theme that can be used for [ThemeData.dialogTheme].

## 静态方法

### lerp

```dart
DialogTheme lerp(DialogTheme? a, DialogTheme? b, double t)
```

Linearly interpolate between two dialog themes.

{@macro dart.ui.shadow.lerp}

This method is obsolete and will be deprecated in a future release: please use the [DialogThemeData.lerp] instead.

### of

```dart
DialogThemeData of(BuildContext context)
```

Retrieves the [DialogThemeData] from the closest ancestor [DialogTheme].

If there is no enclosing [DialogTheme] widget, then [ThemeData.dialogTheme] is used.

Typical usage is as follows:

```dart
DialogThemeData theme = DialogTheme.of(context);
```

## 实例属性

### actionsPadding

no setter
Overrides the default value for [AlertDialog.actionsPadding].

This property is obsolete and will be deprecated in a future release: please use the [DialogThemeData.actionsPadding] property in [data] instead.

### alignment

no setter
Overrides the default value for [Dialog.alignment].

This property is obsolete and will be deprecated in a future release: please use the [DialogThemeData.alignment] property in [data] instead.

### backgroundColor

no setter
Overrides the default value for [Dialog.backgroundColor].

This property is obsolete and will be deprecated in a future release: please use the [DialogThemeData.backgroundColor] property in [data] instead.

### barrierColor

no setter
Overrides the default value for [barrierColor] in [showDialog].

This property is obsolete and will be deprecated in a future release: please use the [DialogThemeData.barrierColor] property in [data] instead.

### clipBehavior

no setter
Overrides the default value of [Dialog.clipBehavior].

This property is obsolete and will be deprecated in a future release: please use the [DialogThemeData.clipBehavior] property in [data] instead.

### contentTextStyle

no setter
Overrides the default value for [DefaultTextStyle] for [SimpleDialog.children] and [AlertDialog.content].

This property is obsolete and will be deprecated in a future release: please use the [DialogThemeData.contentTextStyle] property in [data] instead.

### data

no setter
The properties used for all descendant [Dialog] widgets.

### elevation

no setter
Overrides the default value for [Dialog.elevation].

This property is obsolete and will be deprecated in a future release: please use the [DialogThemeData.elevation] property in [data] instead.

### iconColor

no setter
Used to configure the [IconTheme] for the [AlertDialog.icon] widget.

This property is obsolete and will be deprecated in a future release: please use the [DialogThemeData.iconColor] property in [data] instead.

### insetPadding

no setter
Overrides the default value for [Dialog.insetPadding].

### shadowColor

no setter
Overrides the default value for [Dialog.shadowColor].

This property is obsolete and will be deprecated in a future release: please use the [DialogThemeData.shadowColor] property in [data] instead.

### shape

no setter
Overrides the default value for [Dialog.shape].

This property is obsolete and will be deprecated in a future release: please use the [DialogThemeData.shape] property in [data] instead.

### surfaceTintColor

no setter
Overrides the default value for [Dialog.surfaceTintColor].

This property is obsolete and will be deprecated in a future release: please use the [DialogThemeData.surfaceTintColor] property in [data] instead.

### titleTextStyle

no setter
Overrides the default value for [DefaultTextStyle] for [SimpleDialog.title] and [AlertDialog.title].

This property is obsolete and will be deprecated in a future release: please use the [DialogThemeData.titleTextStyle] property in [data] instead.

## 实例方法

### copyWith

```dart
DialogTheme copyWith({
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  ShapeBorder? shape,
  AlignmentGeometry? alignment,
  Color? iconColor,
  TextStyle? titleTextStyle,
  TextStyle? contentTextStyle,
  EdgeInsetsGeometry? actionsPadding,
  Color? barrierColor,
  EdgeInsets? insetPadding,
  Clip? clipBehavior,
})
```

Creates a copy of this object but with the given fields replaced with the new values.

This method is obsolete and will be deprecated in a future release: please use the [DialogThemeData.copyWith] instead.
