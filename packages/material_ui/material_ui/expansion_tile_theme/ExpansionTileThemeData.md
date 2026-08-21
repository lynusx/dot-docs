---
title: ExpansionTileThemeData
slug: ExpansionTileThemeData-class
---

与 [ExpansionTileTheme] 搭配使用，用于为后代 [ExpansionTile] 组件定义默认属性值。

后代组件通过 [ExpansionTileTheme.of] 获取当前的 [ExpansionTileThemeData] 对象。可以使用 [ExpansionTileThemeData.copyWith] 自定义 [ExpansionTileThemeData] 实例。

[ExpansionTileThemeData] 通常会通过 [ThemeData.expansionTileTheme] 作为整体 [Theme] 的一部分来指定。

[ExpansionTileThemeData] 的所有属性默认均为 `null`。当某个主题属性为 null 时，[ExpansionTile] 会根据整体 [Theme] 的 textTheme 和 colorScheme 提供自己的默认值。详情请参阅各个 [ExpansionTile] 属性的说明。

另请参阅：

- [ThemeData]，用于描述应用程序的整体主题信息。
- [ExpansionTileTheme]，用于覆盖其 [ExpansionTile] 后代组件的默认 [ExpansionTileTheme]。
- [ThemeData.textTheme]，文本颜色与卡片和画布颜色形成对比。
- [ThemeData.colorScheme]，大多数 Material 组件默认颜色所依据的十三种颜色。

## 构造函数

### new

```dart
const ExpansionTileThemeData({
  Color? backgroundColor,
  Color? collapsedBackgroundColor,
  EdgeInsetsGeometry? tilePadding,
  AlignmentGeometry? expandedAlignment,
  EdgeInsetsGeometry? childrenPadding,
  Color? iconColor,
  Color? collapsedIconColor,
  Color? textColor,
  Color? collapsedTextColor,
  ShapeBorder? shape,
  ShapeBorder? collapsedShape,
  Clip? clipBehavior,
  AnimationStyle? expansionAnimationStyle,
})
```

创建一个 [ExpansionTileThemeData]。

## 静态方法

### lerp

```dart
ExpansionTileThemeData? lerp(
  ExpansionTileThemeData? a,
  ExpansionTileThemeData? b,
  double t,
)
```

在多个 ExpansionTileThemeData 对象之间进行线性插值。

## 实例属性

### backgroundColor

覆盖 [ExpansionTile.backgroundColor] 的默认值。

### childrenPadding

覆盖 [ExpansionTile.childrenPadding] 的默认值。

### clipBehavior

覆盖 [ExpansionTile.clipBehavior] 的默认值。

### collapsedBackgroundColor

覆盖 [ExpansionTile.collapsedBackgroundColor] 的默认值。

### collapsedIconColor

覆盖 [ExpansionTile.collapsedIconColor] 的默认值。

### collapsedShape

覆盖 [ExpansionTile.collapsedShape] 的默认值。

### collapsedTextColor

覆盖 [ExpansionTile.collapsedTextColor] 的默认值。

### expandedAlignment

覆盖 [ExpansionTile.expandedAlignment] 的默认值。

### expansionAnimationStyle

覆盖 [ExpansionTile.expansionAnimationStyle] 的默认值。

### iconColor

覆盖 [ExpansionTile.iconColor] 的默认值。

### shape

覆盖 [ExpansionTile.shape] 的默认值。

### textColor

覆盖 [ExpansionTile.textColor] 的默认值。

### tilePadding

覆盖 [ExpansionTile.tilePadding] 的默认值。

## 实例方法

### copyWith

```dart
ExpansionTileThemeData copyWith({
  Color? backgroundColor,
  Color? collapsedBackgroundColor,
  EdgeInsetsGeometry? tilePadding,
  AlignmentGeometry? expandedAlignment,
  EdgeInsetsGeometry? childrenPadding,
  Color? iconColor,
  Color? collapsedIconColor,
  Color? textColor,
  Color? collapsedTextColor,
  ShapeBorder? shape,
  ShapeBorder? collapsedShape,
  Clip? clipBehavior,
  AnimationStyle? expansionAnimationStyle,
})
```

创建此对象的一个副本，并将给定字段替换为新值。
