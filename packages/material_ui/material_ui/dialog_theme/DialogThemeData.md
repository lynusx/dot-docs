---
title: DialogThemeData
slug: DialogThemeData-class
---

Defines default property values for descendant [Dialog] widgets.

Descendant widgets obtain the current [DialogThemeData] object using [DialogTheme.of]. Instances of [DialogThemeData] can be customized with [DialogThemeData.copyWith].

Typically a [DialogThemeData] is specified as part of the overall [Theme] with [ThemeData.dialogTheme].

All [DialogThemeData] properties are `null` by default. When null, the [Dialog] will use the values from [ThemeData] if they exist, otherwise it will provide its own defaults. See the individual [Dialog] properties for details.

See also:

- [Dialog], a dialog that can be customized using this [DialogTheme].
- [AlertDialog], a dialog that can be customized using this [DialogTheme].
- [SimpleDialog], a dialog that can be customized using this [DialogTheme].
- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const DialogThemeData({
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
  BoxConstraints? constraints,
})
```

Creates a dialog theme that can be used for [ThemeData.dialogTheme].

## 静态方法

### lerp

```dart
DialogThemeData lerp(
  DialogThemeData? a,
  DialogThemeData? b,
  double t,
)
```

Linearly interpolate between two [DialogThemeData].

{@macro dart.ui.shadow.lerp}

## 实例属性

### actionsPadding

Overrides the default value for [AlertDialog.actionsPadding].

### alignment

Overrides the default value for [Dialog.alignment].

### backgroundColor

Overrides the default value for [Dialog.backgroundColor].

### barrierColor

Overrides the default value for [barrierColor] in [showDialog].

### clipBehavior

Overrides the default value of [Dialog.clipBehavior].

### constraints

Constrains the size of the [Dialog].

If null, the bottom sheet's size will be unconstrained.

### contentTextStyle

Overrides the default value for [DefaultTextStyle] for [SimpleDialog.children] and [AlertDialog.content].

### elevation

Overrides the default value for [Dialog.elevation].

### iconColor

Used to configure the [IconTheme] for the [AlertDialog.icon] widget.

### insetPadding

Overrides the default value for [Dialog.insetPadding].

### shadowColor

Overrides the default value for [Dialog.shadowColor].

### shape

Overrides the default value for [Dialog.shape].

### surfaceTintColor

Overrides the default value for [Dialog.surfaceTintColor].

### titleTextStyle

Overrides the default value for [DefaultTextStyle] for [SimpleDialog.title] and [AlertDialog.title].

## 实例方法

### copyWith

```dart
DialogThemeData copyWith({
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
  BoxConstraints? constraints,
})
```

Creates a copy of this object but with the given fields replaced with the new values.
