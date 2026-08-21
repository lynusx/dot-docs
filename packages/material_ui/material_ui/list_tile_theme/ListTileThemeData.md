---
title: ListTileThemeData
slug: ListTileThemeData-class
---

与 [ListTileTheme] 配合使用，用于为后代 [ListTile] 组件、以及构建 [ListTile] 的类（如 [CheckboxListTile]、[RadioListTile] 和 [SwitchListTile]）定义默认属性值。

后代组件通过 [ListTileTheme.of] 获取当前的 [ListTileThemeData] 对象。可以使用 [ListTileThemeData.copyWith] 自定义 [ListTileThemeData] 实例。

[ListTileThemeData] 通常会作为整体 [Theme] 的一部分，通过 [ThemeData.listTileTheme] 指定。

[ListTileThemeData] 的所有属性默认均为 `null`。当某个主题属性为 null 时，[ListTile] 会根据整体 [Theme] 的 textTheme 和 colorScheme 提供自己的默认值。详情请参阅各个 [ListTile] 属性。

[Drawer] 组件为其子组件指定了一个 list tile 主题，将 [style] 定义为 [ListTileStyle.drawer]。

另请参阅：

- [ThemeData]，用于描述应用程序的整体主题信息。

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

创建一个 [ListTileThemeData]。

## 静态方法

### lerp

```dart
ListTileThemeData? lerp(
  ListTileThemeData? a,
  ListTileThemeData? b,
  double t,
)
```

在两个 ListTileThemeData 对象之间进行线性插值。

## 实例属性

### contentPadding

覆盖 [ListTile.contentPadding] 的默认值。

### controlAffinity

如果指定，则覆盖 [CheckboxListTile.controlAffinity]、[ExpansionTile.controlAffinity]、[SwitchListTile.controlAffinity] 或 [RadioListTile.controlAffinity] 的默认值。

### dense

覆盖 [ListTile.dense] 的默认值。

### enableFeedback

覆盖 [ListTile.enableFeedback] 的默认值。

### horizontalTitleGap

覆盖 [ListTile.horizontalTitleGap] 的默认值。

### iconColor

覆盖 [ListTile.iconColor] 的默认值。

### isThreeLine

如果指定，则覆盖 [ListTile.isThreeLine]、[CheckboxListTile.isThreeLine]、[RadioListTile.isThreeLine] 或 [SwitchListTile.isThreeLine] 的默认值。

### leadingAndTrailingTextStyle

覆盖 [ListTile.leadingAndTrailingTextStyle] 的默认值。

### minLeadingWidth

覆盖 [ListTile.minLeadingWidth] 的默认值。

### minTileHeight

覆盖 [ListTile.minTileHeight] 的默认值。

### minVerticalPadding

覆盖 [ListTile.minVerticalPadding] 的默认值。

### mouseCursor

如果指定，则覆盖 [ListTile.mouseCursor] 的默认值。

### selectedColor

覆盖 [ListTile.selectedColor] 的默认值。

### selectedTileColor

覆盖 [ListTile.selectedTileColor] 的默认值。

### shape

覆盖 [ListTile.shape] 的默认值。

### style

覆盖 [ListTile.style] 的默认值。

### subtitleTextStyle

覆盖 [ListTile.subtitleTextStyle] 的默认值。

### textColor

覆盖 [ListTile.textColor] 的默认值。

### tileColor

覆盖 [ListTile.tileColor] 的默认值。

### titleAlignment

如果指定，则覆盖 [ListTile.titleAlignment] 的默认值。

### titleTextStyle

覆盖 [ListTile.titleTextStyle] 的默认值。

### visualDensity

如果指定，则覆盖 [ListTile.visualDensity] 的默认值。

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

创建此对象的副本，并将给定字段替换为新值。
