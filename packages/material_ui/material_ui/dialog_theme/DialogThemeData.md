---
title: DialogThemeData
slug: DialogThemeData-class
---

为后代 [Dialog] 组件定义默认属性值。

后代组件通过 [DialogTheme.of] 获取当前的 [DialogThemeData] 对象。可以使用 [DialogThemeData.copyWith] 自定义 [DialogThemeData] 实例。

通常通过 [ThemeData.dialogTheme] 将 [DialogThemeData] 指定为整体 [Theme] 的一部分。

所有 [DialogThemeData] 属性默认都为 `null`。当为 null 时,如果 [ThemeData] 中存在相应的值,[Dialog] 将使用这些值,否则将提供自己的默认值。详情请参见各个 [Dialog] 属性。

另请参阅:

- [Dialog],一种可以使用此 [DialogTheme] 自定义的对话框。
- [AlertDialog],一种可以使用此 [DialogTheme] 自定义的对话框。
- [SimpleDialog],一种可以使用此 [DialogTheme] 自定义的对话框。
- [ThemeData],描述应用整体主题信息。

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

创建一个可用于 [ThemeData.dialogTheme] 的对话框主题。

## 静态方法

### lerp

```dart
DialogThemeData lerp(
  DialogThemeData? a,
  DialogThemeData? b,
  double t,
)
```

在两个 [DialogThemeData] 之间进行线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### actionsPadding

覆盖 [AlertDialog.actionsPadding] 的默认值。

### alignment

覆盖 [Dialog.alignment] 的默认值。

### backgroundColor

覆盖 [Dialog.backgroundColor] 的默认值。

### barrierColor

覆盖 [showDialog] 中 [barrierColor] 的默认值。

### clipBehavior

覆盖 [Dialog.clipBehavior] 的默认值。

### constraints

约束 [Dialog] 的尺寸。

如果为 null,底部动作条(bottom sheet)的尺寸将不受约束。

### contentTextStyle

覆盖 [SimpleDialog.children] 和 [AlertDialog.content] 的 [DefaultTextStyle] 默认值。

### elevation

覆盖 [Dialog.elevation] 的默认值。

### iconColor

用于配置 [AlertDialog.icon] 组件的 [IconTheme]。

### insetPadding

覆盖 [Dialog.insetPadding] 的默认值。

### shadowColor

覆盖 [Dialog.shadowColor] 的默认值。

### shape

覆盖 [Dialog.shape] 的默认值。

### surfaceTintColor

覆盖 [Dialog.surfaceTintColor] 的默认值。

### titleTextStyle

覆盖 [SimpleDialog.title] 和 [AlertDialog.title] 的 [DefaultTextStyle] 默认值。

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

创建此对象的副本,并将给定字段替换为新值。
