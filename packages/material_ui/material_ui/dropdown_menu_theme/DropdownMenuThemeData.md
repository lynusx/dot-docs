---
title: DropdownMenuThemeData
slug: DropdownMenuThemeData-class
---

覆盖后代 [DropdownMenu] 组件的视觉属性默认值。

后代组件通过 [DropdownMenuTheme.of] 获取当前的 [DropdownMenuThemeData] 对象。可以使用 [DropdownMenuThemeData.copyWith] 自定义 [DropdownMenuThemeData] 实例。

通常，[DropdownMenuTheme] 会通过 [ThemeData.dropdownMenuTheme] 作为整体 [Theme] 的一部分来指定。

[DropdownMenuThemeData] 的所有属性默认均为 null。为 null 时，[DropdownMenu] 会计算自己的默认值，通常基于整体主题的 [ThemeData.colorScheme]、[ThemeData.textTheme] 和 [ThemeData.iconTheme]。

## 构造函数

### new

```dart
const DropdownMenuThemeData({
  TextStyle? textStyle,
  Object? inputDecorationTheme,
  MenuStyle? menuStyle,
  Color? disabledColor,
})
```

创建一个 [DropdownMenuThemeData]，可用于覆盖 [DropdownMenuTheme] 组件中的默认属性。

## 静态方法

### lerp

```dart
DropdownMenuThemeData lerp(
  DropdownMenuThemeData? a,
  DropdownMenuThemeData? b,
  double t,
)
```

在两个下拉菜单主题之间进行线性插值。

## 实例属性

### disabledColor

用于禁用状态 DropdownMenu 的颜色。此颜色应用于 TextField 上所选项的文本。

### inputDecorationTheme

无设置器（setter）
[DropdownMenu] 中 [TextField] 的输入装饰主题。

如果此值为 null，[DropdownMenu] 会提供自己的默认值。

### menuStyle

覆盖 [DropdownMenu] 中菜单的默认样式。

[MenuStyle] 中未设置的值都将使用该属性的菜单默认值。

### textStyle

覆盖 [DropdownMenu.textStyle] 的默认值。

## 实例方法

### copyWith

```dart
DropdownMenuThemeData copyWith({
  TextStyle? textStyle,
  Object? inputDecorationTheme,
  MenuStyle? menuStyle,
  Color? disabledColor,
})
```

创建此对象的一个副本，并将给定字段替换为新值。
