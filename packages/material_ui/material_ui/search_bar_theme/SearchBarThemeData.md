---
title: SearchBarThemeData
slug: SearchBarThemeData-class
---

Defines default property values for descendant [SearchBar] widgets.

Descendant widgets obtain the current [SearchBarThemeData] object using [SearchBarTheme.of]. Instances of [SearchBarThemeData] can be customized with [SearchBarThemeData.copyWith].

Typically a [SearchBarThemeData] is specified as part of the overall [Theme] with [ThemeData.searchBarTheme].

All [SearchBarThemeData] properties are `null` by default. When null, the [SearchBar] will use the values from [ThemeData] if they exist, otherwise it will provide its own defaults based on the overall [Theme]'s colorScheme. See the individual [SearchBar] properties for details.

See also:

- [ThemeData], which describes the overall theme information for the application.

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

Creates a theme that can be used for [ThemeData.searchBarTheme].

## 静态方法

### lerp

```dart
SearchBarThemeData? lerp(
  SearchBarThemeData? a,
  SearchBarThemeData? b,
  double t,
)
```

Linearly interpolate between two [SearchBarThemeData]s.

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

Overrides the default value of the [SearchBar.backgroundColor].

### constraints

Overrides the value of size constraints for [SearchBar].

### elevation

Overrides the default value of the [SearchBar.elevation].

### hintStyle

Overrides the default value for [SearchBar.hintStyle].

### overlayColor

Overrides the default value of the [SearchBar.overlayColor].

### padding

Overrides the default value for [SearchBar.padding].

### shadowColor

Overrides the default value of the [SearchBar.shadowColor].

### shape

Overrides the default value of the [SearchBar.shape].

### side

Overrides the default value of the [SearchBar.side].

### surfaceTintColor

Overrides the default value of the [SearchBar.surfaceTintColor].

### textCapitalization

Overrides the value of [SearchBar.textCapitalization].

### textStyle

Overrides the default value for [SearchBar.textStyle].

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

Creates a copy of this object but with the given fields replaced with the new values.
