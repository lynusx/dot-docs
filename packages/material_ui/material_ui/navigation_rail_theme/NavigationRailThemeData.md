---
title: NavigationRailThemeData
slug: NavigationRailThemeData-class
---

为后代 [NavigationRail] 组件定义默认属性值。

后代组件通过 [NavigationRailTheme.of] 获取当前的 [NavigationRailThemeData] 对象。可以使用 [NavigationRailThemeData.copyWith] 自定义 [NavigationRailThemeData] 实例。

通常，[NavigationRailThemeData] 会通过 [ThemeData.navigationRailTheme] 作为整体 [Theme] 的一部分来指定。

所有 [NavigationRailThemeData] 属性默认均为 `null`。当为 null 时，如果 [ThemeData] 中存在对应的值，[NavigationRail] 会使用这些值；否则会根据整体 [Theme] 的 textTheme 和 colorScheme 提供自己的默认值。详情请参阅各个 [NavigationRail] 属性。

另请参阅：

- [ThemeData]，描述应用整体主题信息的类。

## 构造函数

### new

```dart
const NavigationRailThemeData({
  Color? backgroundColor,
  double? elevation,
  TextStyle? unselectedLabelTextStyle,
  TextStyle? selectedLabelTextStyle,
  IconThemeData? unselectedIconTheme,
  IconThemeData? selectedIconTheme,
  double? groupAlignment,
  NavigationRailLabelType? labelType,
  bool? useIndicator,
  Color? indicatorColor,
  ShapeBorder? indicatorShape,
  double? minWidth,
  double? minExtendedWidth,
})
```

创建一个可用于 [ThemeData.navigationRailTheme] 的主题。

## 静态方法

### lerp

```dart
NavigationRailThemeData? lerp(
  NavigationRailThemeData? a,
  NavigationRailThemeData? b,
  double t,
)
```

在两个导航栏主题之间进行线性插值。

如果两个参数都为 null，则返回 null。

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

用于 [NavigationRail] 背景的颜色。

### elevation

用于 [NavigationRail] 层级高度的 z 坐标。

### groupAlignment

[NavigationRailDestination] 在 [NavigationRail] 内定位时使用的对齐方式。

### indicatorColor

当 [useIndicator] 为 true 时，覆盖 [NavigationRail] 选中指示器颜色的默认值。

### indicatorShape

覆盖 [NavigationRail] 选中指示器的默认形状。

### labelType

定义 [NavigationRail] 中标签布局和行为的类型。

### minExtendedWidth

覆盖 [NavigationRail] 处于展开状态时最小宽度的默认值。

### minWidth

覆盖 [NavigationRail] 处于非展开状态时最小宽度的默认值。

### selectedIconTheme

当目的地被选中时，与 [NavigationRailDestination] 图标的默认图标主题合并的主题。

### selectedLabelTextStyle

当目的地被选中时，与 [NavigationRailDestination] 标签的默认文本样式合并的样式。

### unselectedIconTheme

当目的地未被选中时，与 [NavigationRailDestination] 图标的默认图标主题合并的主题。

### unselectedLabelTextStyle

当目的地未被选中时，与 [NavigationRailDestination] 标签的默认文本样式合并的样式。

### useIndicator

被选中的 [NavigationRailDestination] 是否应包含 [NavigationIndicator]。

## 实例方法

### copyWith

```dart
NavigationRailThemeData copyWith({
  Color? backgroundColor,
  double? elevation,
  TextStyle? unselectedLabelTextStyle,
  TextStyle? selectedLabelTextStyle,
  IconThemeData? unselectedIconTheme,
  IconThemeData? selectedIconTheme,
  double? groupAlignment,
  NavigationRailLabelType? labelType,
  bool? useIndicator,
  Color? indicatorColor,
  ShapeBorder? indicatorShape,
  double? minWidth,
  double? minExtendedWidth,
})
```

创建此对象的副本，并将给定字段替换为新值。
