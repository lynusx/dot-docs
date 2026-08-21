---
title: SearchBarThemeData
slug: SearchBarThemeData-class
---

为后代 [SearchBar] 组件定义默认属性值。

后代组件通过 [SearchBarTheme.of] 获取当前的 [SearchBarThemeData] 对象。可以使用 [SearchBarThemeData.copyWith] 自定义 [SearchBarThemeData] 实例。

通常通过 [ThemeData.searchBarTheme] 将 [SearchBarThemeData] 指定为整体 [Theme] 的一部分。

[SearchBarThemeData] 的所有属性默认均为 `null`。当属性为空时，[SearchBar] 会使用 [ThemeData] 中的值（如果存在）；否则会基于整体 [Theme] 的 colorScheme 提供自己的默认值。详情请参阅 [SearchBar] 各个属性的说明。

另请参阅：

- [ThemeData]，用于描述应用程序的整体主题信息。

## 构造函数

### new

```dart
const SearchBarThemeData({
  WidgetStateProperty<double?>? elevation,
  WidgetStateProperty<Color?>? backgroundColor,
  WidgetStateProperty<Color?>? shadowColor,
  WidgetStateProperty<Color?>? surfaceTintColor,
  WidgetStateProperty<Color?>? overlayColor,
  WidgetStateProperty<BorderSide?>? side,
  WidgetStateProperty<OutlinedBorder?>? shape,
  WidgetStateProperty<EdgeInsetsGeometry?>? padding,
  WidgetStateProperty<TextStyle?>? textStyle,
  WidgetStateProperty<TextStyle?>? hintStyle,
  BoxConstraints? constraints,
  TextCapitalization? textCapitalization,
})
```

创建一个可用于 [ThemeData.searchBarTheme] 的主题。

## 静态方法

### lerp

```dart
SearchBarThemeData? lerp(
  SearchBarThemeData? a,
  SearchBarThemeData? b,
  double t,
)
```

在两个 [SearchBarThemeData] 对象之间进行线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

覆盖 [SearchBar.backgroundColor] 的默认值。

### constraints

覆盖 [SearchBar] 的尺寸约束值。

### elevation

覆盖 [SearchBar.elevation]（阴影高度）的默认值。

### hintStyle

覆盖 [SearchBar.hintStyle] 的默认值。

### overlayColor

覆盖 [SearchBar.overlayColor] 的默认值。

### padding

覆盖 [SearchBar.padding] 的默认值。

### shadowColor

覆盖 [SearchBar.shadowColor] 的默认值。

### shape

覆盖 [SearchBar.shape] 的默认值。

### side

覆盖 [SearchBar.side] 的默认值。

### surfaceTintColor

覆盖 [SearchBar.surfaceTintColor] 的默认值。

### textCapitalization

覆盖 [SearchBar.textCapitalization] 的值。

### textStyle

覆盖 [SearchBar.textStyle] 的默认值。

## 实例方法

### copyWith

```dart
SearchBarThemeData copyWith({
  WidgetStateProperty<double?>? elevation,
  WidgetStateProperty<Color?>? backgroundColor,
  WidgetStateProperty<Color?>? shadowColor,
  WidgetStateProperty<Color?>? surfaceTintColor,
  WidgetStateProperty<Color?>? overlayColor,
  WidgetStateProperty<BorderSide?>? side,
  WidgetStateProperty<OutlinedBorder?>? shape,
  WidgetStateProperty<EdgeInsetsGeometry?>? padding,
  WidgetStateProperty<TextStyle?>? textStyle,
  WidgetStateProperty<TextStyle?>? hintStyle,
  BoxConstraints? constraints,
  TextCapitalization? textCapitalization,
})
```

创建此对象的一个副本，并将给定字段替换为新值。
