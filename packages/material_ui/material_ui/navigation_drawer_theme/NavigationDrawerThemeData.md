---
title: NavigationDrawerThemeData
slug: NavigationDrawerThemeData-class
---

为后代 [NavigationDrawer] 组件定义默认属性值。

后代组件通过 [NavigationDrawerTheme.of] 获取当前的 [NavigationDrawerThemeData] 对象。可以使用 [NavigationDrawerThemeData.copyWith] 自定义 [NavigationDrawerThemeData] 实例。

通常通过 [ThemeData.navigationDrawerTheme] 将 [NavigationDrawerThemeData] 指定为整体 [Theme] 的一部分。也可以使用继承组件 [NavigationDrawerTheme] 为组件子树中的 [NavigationDrawer] 设置主题。

所有 [NavigationDrawerThemeData] 属性默认都为 `null`。当为 null 时,[NavigationDrawer] 将根据整体 [Theme] 的 textTheme 和 colorScheme 提供自己的默认值。详情请参见各个 [NavigationDrawer] 属性。

另请参阅:

- [ThemeData],描述应用整体主题信息。

## 构造函数

### new

```dart
const NavigationDrawerThemeData({
  double? tileHeight,
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  Color? indicatorColor,
  ShapeBorder? indicatorShape,
  Size? indicatorSize,
  WidgetStateProperty<TextStyle?>? labelTextStyle,
  WidgetStateProperty<IconThemeData?>? iconTheme,
})
```

创建一个可用于 [ThemeData.navigationDrawerTheme] 和 [NavigationDrawerTheme] 的主题。

## 静态方法

### lerp

```dart
NavigationDrawerThemeData? lerp(
  NavigationDrawerThemeData? a,
  NavigationDrawerThemeData? b,
  double t,
)
```

在两个导航栏主题之间进行线性插值。

如果两个参数都为 null,则返回 null。

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

覆盖 [NavigationDrawer.backgroundColor] 的默认值。

### elevation

覆盖 [NavigationDrawer.elevation] 的默认值。

### iconTheme

与 [NavigationDestination] 图标默认图标主题合并的主题。

可用它在图标被选中时指定不同的图标主题。

### indicatorColor

覆盖 [NavigationDrawer] 选中指示器的默认值。

### indicatorShape

覆盖 [NavigationDrawer] 选中指示器的默认形状。

### indicatorSize

覆盖 [NavigationDrawer] 选中指示器的默认尺寸。

### labelTextStyle

与 [NavigationDestination] 标签默认文本样式合并的样式。

可用它在标签被选中时指定不同的样式。

### shadowColor

覆盖 [NavigationDrawer.shadowColor] 的默认值。

### surfaceTintColor

覆盖 [NavigationDrawer.surfaceTintColor] 的默认值。

### tileHeight

覆盖 [NavigationDrawerDestination] 的默认高度。

## 实例方法

### copyWith

```dart
NavigationDrawerThemeData copyWith({
  double? tileHeight,
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  Color? indicatorColor,
  ShapeBorder? indicatorShape,
  Size? indicatorSize,
  WidgetStateProperty<TextStyle?>? labelTextStyle,
  WidgetStateProperty<IconThemeData?>? iconTheme,
})
```

创建此对象的副本,并将给定字段替换为新值。
