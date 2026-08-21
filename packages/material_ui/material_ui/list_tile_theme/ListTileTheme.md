---
title: ListTileTheme
slug: ListTileTheme-class
---

一个继承组件（inherited widget），用于为其组件子树中的 [ListTile] 定义颜色和样式参数。

此处指定的值会用于 [ListTile] 未显式指定非空值的属性。

[Drawer] 组件为其子组件指定了一个 tile 主题，将 [style] 设为 [ListTileStyle.drawer]。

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

创建一个 list tile 主题，用于定义后代 [ListTile] 的颜色和样式参数。

应该只使用 [data] 参数。其他参数是多余的（现已过时），将在未来版本中被废弃。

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

创建一个 list tile 主题，用于控制 [ListTile] 的颜色和样式参数，并与当前的 list tile 主题（如果有）合并。

### of

```dart
ListTileThemeData of(BuildContext context)
```

包含给定 context 的最近实例的 [data] 属性。

如果没有外层的 [ListTileTheme] 组件，则使用 [ThemeData.listTileTheme]（参见 [Theme.of]）。

典型用法如下：

```dart
ListTileThemeData theme = ListTileTheme.of(context);
```

## 实例属性

### contentPadding

no setter
覆盖 [ListTile.contentPadding] 的默认值。

此属性已过时：请改用 [data] 中的 [ListTileThemeData.contentPadding] 属性。

### controlAffinity

no setter
覆盖 [CheckboxListTile.controlAffinity]、[ExpansionTile.controlAffinity]、[SwitchListTile.controlAffinity] 或 [RadioListTile.controlAffinity] 的默认值。

此属性已过时：请改用 [ListTileThemeData.controlAffinity] 属性。

### data

no setter
此主题的配置。

### dense

no setter
覆盖 [ListTile.dense] 的默认值。

此属性已过时：请改用 [data] 中的 [ListTileThemeData.dense] 属性。

### enableFeedback

no setter
覆盖 [ListTile.enableFeedback] 的默认值。

此属性已过时：请改用 [data] 中的 [ListTileThemeData.enableFeedback] 属性。

### horizontalTitleGap

no setter
覆盖 [ListTile.horizontalTitleGap] 的默认值。

此属性已过时：请改用 [data] 中的 [ListTileThemeData.horizontalTitleGap] 属性。

### iconColor

no setter
覆盖 [ListTile.iconColor] 的默认值。

此属性已过时：请改用 [data] 中的 [ListTileThemeData.iconColor] 属性。

### minLeadingWidth

no setter
覆盖 [ListTile.minLeadingWidth] 的默认值。

此属性已过时：请改用 [data] 中的 [ListTileThemeData.minLeadingWidth] 属性。

### minVerticalPadding

no setter
覆盖 [ListTile.minVerticalPadding] 的默认值。

此属性已过时：请改用 [data] 中的 [ListTileThemeData.minVerticalPadding] 属性。

### selectedColor

no setter
覆盖 [ListTile.selectedColor] 的默认值。

此属性已过时：请改用 [data] 中的 [ListTileThemeData.selectedColor] 属性。

### selectedTileColor

no setter
覆盖 [ListTile.selectedTileColor] 的默认值。

此属性已过时：请改用 [data] 中的 [ListTileThemeData.selectedTileColor] 属性。

### shape

no setter
覆盖 [ListTile.shape] 的默认值。

此属性已过时：请改用 [data] 中的 [ListTileThemeData.shape] 属性。

### style

no setter
覆盖 [ListTile.style] 的默认值。

此属性已过时：请改用 [data] 中的 [ListTileThemeData.style] 属性。

### textColor

no setter
覆盖 [ListTile.textColor] 的默认值。

此属性已过时：请改用 [data] 中的 [ListTileThemeData.textColor] 属性。

### tileColor

no setter
覆盖 [ListTile.tileColor] 的默认值。

此属性已过时：请改用 [data] 中的 [ListTileThemeData.tileColor] 属性。
