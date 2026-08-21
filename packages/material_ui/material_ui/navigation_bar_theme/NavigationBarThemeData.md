---
title: NavigationBarThemeData
slug: NavigationBarThemeData-class
---

为后代 [NavigationBar] 组件定义默认属性值。

后代组件通过 [NavigationBarTheme.of] 获取当前的 [NavigationBarThemeData] 对象。可以使用 [NavigationBarThemeData.copyWith] 定制 [NavigationBarThemeData] 实例。

通常会通过 [ThemeData.navigationBarTheme] 将 [NavigationBarThemeData] 指定为整体 [Theme] 的一部分。此外，也可以使用 [NavigationBarTheme] 这个 InheritedWidget，为组件子树中的 [NavigationBar] 设置主题。

[NavigationBarThemeData] 的所有属性默认均为 `null`。为 null 时，[NavigationBar] 会根据整体 [Theme] 的 textTheme 和 colorScheme 提供自己的默认值。详情请参阅各个 [NavigationBar] 属性。

另请参阅：

- [ThemeData]，描述应用的整体主题信息。

## 构造函数

### new

```dart
const NavigationBarThemeData({
  double? height,
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  Color? indicatorColor,
  ShapeBorder? indicatorShape,
  WidgetStateProperty<TextStyle?>? labelTextStyle,
  WidgetStateProperty<IconThemeData?>? iconTheme,
  NavigationDestinationLabelBehavior? labelBehavior,
  WidgetStateProperty<Color?>? overlayColor,
  EdgeInsetsGeometry? labelPadding,
})
```

创建一个可用于 [ThemeData.navigationBarTheme] 和 [NavigationBarTheme] 的主题。

## 静态方法

### lerp

```dart
NavigationBarThemeData? lerp(
  NavigationBarThemeData? a,
  NavigationBarThemeData? b,
  double t,
)
```

在两个导航栏（navigation rail）主题之间进行线性插值。

如果两个参数均为 null，则返回 null。

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

覆盖 [NavigationBar.backgroundColor] 的默认值。

### elevation

覆盖 [NavigationBar.elevation]（阴影高度）的默认值。

### height

覆盖 [NavigationBar.height] 的默认值。

### iconTheme

用于与 [NavigationDestination] 图标的默认图标主题合并的主题。

可用它在图标被选中时指定不同的图标主题。

### indicatorColor

覆盖 [NavigationBar] 选中指示器的默认值。

### indicatorShape

覆盖 [NavigationBar] 选中指示器的默认形状。

### labelBehavior

覆盖 [NavigationBar.labelBehavior] 的默认值。

### labelPadding

覆盖 [NavigationBar.labelPadding] 的默认值。

### labelTextStyle

用于与 [NavigationDestination] 标签的默认文本样式合并的样式。

可用它在标签被选中时指定不同的样式。

### overlayColor

覆盖 [NavigationBar.overlayColor] 的默认值。

### shadowColor

覆盖 [NavigationBar.shadowColor] 的默认值。

### surfaceTintColor

覆盖 [NavigationBar.surfaceTintColor] 的默认值。

## 实例方法

### copyWith

```dart
NavigationBarThemeData copyWith({
  double? height,
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  Color? indicatorColor,
  ShapeBorder? indicatorShape,
  WidgetStateProperty<TextStyle?>? labelTextStyle,
  WidgetStateProperty<IconThemeData?>? iconTheme,
  NavigationDestinationLabelBehavior? labelBehavior,
  WidgetStateProperty<Color?>? overlayColor,
  EdgeInsetsGeometry? labelPadding,
})
```

创建此对象的一个副本，其中给定字段已替换为新值。
