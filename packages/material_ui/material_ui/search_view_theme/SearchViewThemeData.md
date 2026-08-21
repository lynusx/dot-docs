---
title: SearchViewThemeData
slug: SearchViewThemeData-class
---

定义由 [SearchAnchor] 组件创建的搜索视图的配置。

后代组件通过 [SearchViewTheme.of] 获取当前的 [SearchViewThemeData] 对象。

通常会通过 [ThemeData.searchViewTheme] 将 [SearchViewThemeData] 指定为整体 [Theme] 的一部分。此外，也可以使用 [SearchViewTheme] 为其自身的组件子树配置样式。

[SearchViewThemeData] 的所有属性默认均为 `null`。如果这些属性为 null，搜索视图会提供自己的默认值。

另请参阅：

- [ThemeData]，描述应用的整体主题。
- [SearchBarThemeData]，描述 [SearchBar] 组件中搜索栏本身的主题。
- [SearchAnchor]，用于打开搜索视图路由。

## 构造函数

### new

```dart
const SearchViewThemeData({
  Color? backgroundColor,
  double? elevation,
  Color? surfaceTintColor,
  BoxConstraints? constraints,
  EdgeInsetsGeometry? padding,
  EdgeInsetsGeometry? barPadding,
  bool? shrinkWrap,
  BorderSide? side,
  OutlinedBorder? shape,
  double? headerHeight,
  TextStyle? headerTextStyle,
  TextStyle? headerHintStyle,
  Color? dividerColor,
})
```

创建一个可用于 [ThemeData.searchViewTheme] 的主题。

## 静态方法

### lerp

```dart
SearchViewThemeData? lerp(
  SearchViewThemeData? a,
  SearchViewThemeData? b,
  double t,
)
```

在两个 [SearchViewThemeData] 之间进行线性插值。

## 实例属性

### backgroundColor

覆盖 [SearchAnchor.viewBackgroundColor] 的默认值。

### barPadding

覆盖 [SearchAnchor.viewBarPadding] 的内边距值。

### constraints

覆盖 [SearchAnchor.viewConstraints] 的尺寸约束值。

### dividerColor

覆盖 [SearchAnchor.dividerColor] 的分割线颜色值。

### elevation

覆盖 [SearchAnchor.viewElevation]（阴影高度）的默认值。

### headerHeight

覆盖 [SearchAnchor.headerHeight] 的默认值。

### headerHintStyle

覆盖 [SearchAnchor.headerHintStyle] 的默认值。

### headerTextStyle

覆盖 [SearchAnchor.headerTextStyle] 的默认值。

### padding

覆盖 [SearchAnchor.viewPadding] 的内边距值。

### shape

覆盖 [SearchAnchor.viewShape] 的默认值。

### shrinkWrap

覆盖 [SearchAnchor.shrinkWrap] 的收缩包裹值。

### side

覆盖 [SearchAnchor.viewSide] 的默认值。

### surfaceTintColor

覆盖 [SearchAnchor.viewSurfaceTintColor] 的默认值。

## 实例方法

### copyWith

```dart
SearchViewThemeData copyWith({
  Color? backgroundColor,
  double? elevation,
  Color? surfaceTintColor,
  BorderSide? side,
  OutlinedBorder? shape,
  double? headerHeight,
  TextStyle? headerTextStyle,
  TextStyle? headerHintStyle,
  BoxConstraints? constraints,
  EdgeInsetsGeometry? padding,
  EdgeInsetsGeometry? barPadding,
  bool? shrinkWrap,
  Color? dividerColor,
})
```

创建此对象的一个副本，但给定字段已替换为新值。
