---
title: DialogTheme
slug: DialogTheme-class
---

为 [Dialog] 组件定义主题。

后代组件通过 [DialogTheme.of] 获取当前的 [DialogThemeData] 对象。可以使用 [DialogThemeData.copyWith] 自定义 [DialogThemeData] 实例。

[titleTextStyle] 和 [contentTextStyle] 用于 [AlertDialog] 和 [SimpleDialog]。

另请参阅:

- [Dialog],一种可以使用此 [DialogTheme] 自定义的对话框。
- [AlertDialog],一种可以使用此 [DialogTheme] 自定义的对话框。
- [SimpleDialog],一种可以使用此 [DialogTheme] 自定义的对话框。
- [ThemeData],描述应用整体主题信息。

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

创建一个可用于 [ThemeData.dialogTheme] 的对话框主题。

## 静态方法

### lerp

```dart
DialogTheme lerp(DialogTheme? a, DialogTheme? b, double t)
```

在两个对话框主题之间进行线性插值。

{@macro dart.ui.shadow.lerp}

此方法已过时,将在未来版本中弃用:请改用 [DialogThemeData.lerp]。

### of

```dart
DialogThemeData of(BuildContext context)
```

从最近的祖先 [DialogTheme] 获取 [DialogThemeData]。

如果没有外层的 [DialogTheme] 组件,则使用 [ThemeData.dialogTheme]。

典型用法如下:

```dart
DialogThemeData theme = DialogTheme.of(context);
```

## 实例属性

### actionsPadding

无 setter
覆盖 [AlertDialog.actionsPadding] 的默认值。

此属性已过时,将在未来版本中弃用:请改用 [data] 中的 [DialogThemeData.actionsPadding] 属性。

### alignment

无 setter
覆盖 [Dialog.alignment] 的默认值。

此属性已过时,将在未来版本中弃用:请改用 [data] 中的 [DialogThemeData.alignment] 属性。

### backgroundColor

无 setter
覆盖 [Dialog.backgroundColor] 的默认值。

此属性已过时,将在未来版本中弃用:请改用 [data] 中的 [DialogThemeData.backgroundColor] 属性。

### barrierColor

无 setter
覆盖 [showDialog] 中 [barrierColor] 的默认值。

此属性已过时,将在未来版本中弃用:请改用 [data] 中的 [DialogThemeData.barrierColor] 属性。

### clipBehavior

无 setter
覆盖 [Dialog.clipBehavior] 的默认值。

此属性已过时,将在未来版本中弃用:请改用 [data] 中的 [DialogThemeData.clipBehavior] 属性。

### contentTextStyle

无 setter
覆盖 [SimpleDialog.children] 和 [AlertDialog.content] 的 [DefaultTextStyle] 默认值。

此属性已过时,将在未来版本中弃用:请改用 [data] 中的 [DialogThemeData.contentTextStyle] 属性。

### data

无 setter
用于所有后代 [Dialog] 组件的属性。

### elevation

无 setter
覆盖 [Dialog.elevation] 的默认值。

此属性已过时,将在未来版本中弃用:请改用 [data] 中的 [DialogThemeData.elevation] 属性。

### iconColor

无 setter
用于配置 [AlertDialog.icon] 组件的 [IconTheme]。

此属性已过时,将在未来版本中弃用:请改用 [data] 中的 [DialogThemeData.iconColor] 属性。

### insetPadding

无 setter
覆盖 [Dialog.insetPadding] 的默认值。

### shadowColor

无 setter
覆盖 [Dialog.shadowColor] 的默认值。

此属性已过时,将在未来版本中弃用:请改用 [data] 中的 [DialogThemeData.shadowColor] 属性。

### shape

无 setter
覆盖 [Dialog.shape] 的默认值。

此属性已过时,将在未来版本中弃用:请改用 [data] 中的 [DialogThemeData.shape] 属性。

### surfaceTintColor

无 setter
覆盖 [Dialog.surfaceTintColor] 的默认值。

此属性已过时,将在未来版本中弃用:请改用 [data] 中的 [DialogThemeData.surfaceTintColor] 属性。

### titleTextStyle

无 setter
覆盖 [SimpleDialog.title] 和 [AlertDialog.title] 的 [DefaultTextStyle] 默认值。

此属性已过时,将在未来版本中弃用:请改用 [data] 中的 [DialogThemeData.titleTextStyle] 属性。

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

创建此对象的副本,并将给定字段替换为新值。

此方法已过时,将在未来版本中弃用:请改用 [DialogThemeData.copyWith]。
