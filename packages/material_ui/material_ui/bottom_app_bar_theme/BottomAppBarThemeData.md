---
title: BottomAppBarThemeData
slug: BottomAppBarThemeData-class
---

Defines default property values for descendant [BottomAppBar] widgets.

Descendant widgets obtain the current [BottomAppBarThemeData] object using [BottomAppBarTheme.of]. Instances of [BottomAppBarThemeData] can be customized with [BottomAppBarThemeData.copyWith].

Typically a [BottomAppBarThemeData] is specified as part of the overall [Theme] with [ThemeData.bottomAppBarTheme].

All [BottomAppBarThemeData] properties are `null` by default. When null, the [BottomAppBar] will use the values from [ThemeData] if they exist, otherwise it will provide its own defaults. See the individual [BottomAppBar] properties for details.

See also:

- [BottomAppBar], which is the widget that this theme configures.
- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const BottomAppBarThemeData({
  Color? color,
  double? elevation,
  NotchedShape? shape,
  double? height,
  Color? surfaceTintColor,
  Color? shadowColor,
  EdgeInsetsGeometry? padding,
})
```

Creates a bottom app bar theme that can be used with [ThemeData.bottomAppBarTheme].

## 静态方法

### lerp

```dart
BottomAppBarThemeData lerp(
  BottomAppBarThemeData? a,
  BottomAppBarThemeData? b,
  double t,
)
```

Linearly interpolate between two bottom app bar themes.

{@macro dart.ui.shadow.lerp}

## 实例属性

### color

Overrides the default value for [BottomAppBar.color].

### elevation

Overrides the default value for [BottomAppBar.elevation].

### height

Overrides the default value for [BottomAppBar.height].

### padding

Overrides the default value for [BottomAppBar.padding].

### shadowColor

Overrides the default value for [BottomAppBar.shadowColor].

### shape

Overrides the default value for [BottomAppBar.shape].

### surfaceTintColor

Overrides the default value for [BottomAppBar.surfaceTintColor].

If null, [BottomAppBar] will not display an overlay color.

See [Material.surfaceTintColor] for more details.

## 实例方法

### copyWith

```dart
BottomAppBarThemeData copyWith({
  Color? color,
  double? elevation,
  NotchedShape? shape,
  double? height,
  Color? surfaceTintColor,
  Color? shadowColor,
  EdgeInsetsGeometry? padding,
})
```

Creates a copy of this object but with the given fields replaced with the new values.
