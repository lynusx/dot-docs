---
title: PopupMenuThemeData
slug: PopupMenuThemeData-class
---

定义用于显示弹出菜单的路由、以及 [PopupMenuItem] 和 [PopupMenuDivider] 组件的视觉属性。

后代组件通过 [PopupMenuTheme.of] 获取当前的 [PopupMenuThemeData] 对象。[PopupMenuThemeData] 的实例可以通过 [PopupMenuThemeData.copyWith] 进行自定义。

通常，[PopupMenuThemeData] 会作为整体 [Theme] 的一部分通过 [ThemeData.popupMenuTheme] 指定。此外，也可以使用 [PopupMenuTheme] 为其自身的组件子树单独配置。

[PopupMenuThemeData] 的所有属性默认均为 `null`。如果其中任何属性为 null，弹出菜单会使用自己的默认值。

另请参阅：

- [ThemeData]，描述应用程序的整体主题信息。

## 构造函数

### new

```dart
const PopupMenuThemeData({
  Color? color,
  ShapeBorder? shape,
  EdgeInsetsGeometry? menuPadding,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  TextStyle? textStyle,
  WidgetStateProperty<TextStyle?>? labelTextStyle,
  bool? enableFeedback,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  PopupMenuPosition? position,
  Color? iconColor,
  double? iconSize,
})
```

创建用于配置 [PopupMenuTheme] 的一组属性。

## 静态方法

### lerp

```dart
PopupMenuThemeData? lerp(
  PopupMenuThemeData? a,
  PopupMenuThemeData? b,
  double t,
)
```

在两个弹出菜单主题之间进行线性插值。

如果两个参数均为 null，则返回 null。

{@macro dart.ui.shadow.lerp}

## 实例属性

### color

弹出菜单的背景颜色。

### elevation

弹出菜单的阴影高度（elevation）。

### enableFeedback

如果指定，定义 [PopupMenuButton] 的反馈属性。

如果提供了 [PopupMenuButton.enableFeedback]，则忽略 [enableFeedback]。

### iconColor

弹出菜单按钮中图标的颜色。

### iconSize

弹出菜单按钮中图标的大小。

### labelTextStyle

可以用此属性为弹出菜单项在启用和禁用状态下指定不同的标签样式。

### menuPadding

如果指定，表示弹出菜单的内边距。

如果提供了 [PopupMenuButton.menuPadding]，则忽略 [menuPadding]。

### mouseCursor

{@macro material_ui.popupmenu.mouseCursor}

如果指定，会覆盖 [PopupMenuItem.mouseCursor] 的默认值。

### position

弹出菜单是位于弹出菜单按钮的上方还是下方。

如果未设置，位置默认使用 [PopupMenuPosition.over]，使弹出菜单直接显示在用于创建它的按钮上方。

### shadowColor

用于绘制弹出菜单下方阴影的颜色。

### shape

弹出菜单的形状。

### surfaceTintColor

用作弹出菜单 [color] 之上叠加层的颜色。

### textStyle

弹出菜单中菜单项的文本样式。

## 实例方法

### copyWith

```dart
PopupMenuThemeData copyWith({
  Color? color,
  ShapeBorder? shape,
  EdgeInsetsGeometry? menuPadding,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  TextStyle? textStyle,
  WidgetStateProperty<TextStyle?>? labelTextStyle,
  bool? enableFeedback,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  PopupMenuPosition? position,
  Color? iconColor,
  double? iconSize,
})
```

创建此对象的一个副本，并用给定的新值替换指定字段。
