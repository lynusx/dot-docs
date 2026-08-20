---
title: DropdownMenuThemeData
slug: DropdownMenuThemeData-class
---

Overrides the default values of visual properties for descendant [DropdownMenu] widgets.

Descendant widgets obtain the current [DropdownMenuThemeData] object with [DropdownMenuTheme.of]. Instances of [DropdownMenuThemeData] can be customized with [DropdownMenuThemeData.copyWith].

Typically a [DropdownMenuTheme] is specified as part of the overall [Theme] with [ThemeData.dropdownMenuTheme].

All [DropdownMenuThemeData] properties are null by default. When null, the [DropdownMenu] computes its own default values, typically based on the overall theme's [ThemeData.colorScheme], [ThemeData.textTheme], and [ThemeData.iconTheme].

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

Creates a [DropdownMenuThemeData] that can be used to override default properties in a [DropdownMenuTheme] widget.

## 静态方法

### lerp

```dart
DropdownMenuThemeData lerp(
  DropdownMenuThemeData? a,
  DropdownMenuThemeData? b,
  double t,
)
```

Linearly interpolates between two dropdown menu themes.

## 实例属性

### disabledColor

The color used for disabled DropdownMenu. This color is applied to the text of the selected item on TextField.

### inputDecorationTheme

no setter
The input decoration theme for the [TextField]s in a [DropdownMenu].

If this is null, the [DropdownMenu] provides its own defaults.

### menuStyle

Overrides the menu's default style in a [DropdownMenu].

Any values not set in the [MenuStyle] will use the menu default for that property.

### textStyle

Overrides the default value for [DropdownMenu.textStyle].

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

Creates a copy of this object with the given fields replaced with the new values.
