---
title: BottomAppBarTheme
slug: BottomAppBarTheme-class
---

Defines default property values for descendant [BottomAppBar] widgets.

Descendant widgets obtain the current [BottomAppBarThemeData] object using [BottomAppBarTheme.of]. Instances of [BottomAppBarThemeData] can be customized with [BottomAppBarThemeData.copyWith].

Typically a [BottomAppBarThemeData] is specified as part of the overall [Theme] with [ThemeData.bottomAppBarTheme].

All [BottomAppBarTheme] properties are `null` by default. When null, the [BottomAppBar] constructor provides defaults.

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const BottomAppBarTheme({
  super.key,
  Color? color,
  double? elevation,
  NotchedShape? shape,
  double? height,
  Color? surfaceTintColor,
  Color? shadowColor,
  EdgeInsetsGeometry? padding,
  BottomAppBarThemeData? data,
  Widget? child,
})
```

Creates a theme that can be used for [ThemeData.bottomAppBarTheme].

## 静态方法

### lerp

```dart
BottomAppBarTheme lerp(
  BottomAppBarTheme? a,
  BottomAppBarTheme? b,
  double t,
)
```

Linearly interpolate between two bottom app bar themes.

{@macro dart.ui.shadow.lerp}

This method is obsolete and will be deprecated in a future release: please use the [BottomAppBarThemeData.lerp] instead.

### of

```dart
BottomAppBarThemeData of(BuildContext context)
```

Returns the closest [BottomAppBarThemeData] instance given the build context.

## 实例属性

### color

no setter
Overrides the default value for [BottomAppBar.color].

This property is obsolete and will be deprecated in a future release: please use the [BottomAppBarThemeData.color] property in [data] instead.

### data

no setter
The properties used for all descendant [BottomAppBar] widgets.

### elevation

no setter
Overrides the default value for [BottomAppBar.elevation].

This property is obsolete and will be deprecated in a future release: please use the [BottomAppBarThemeData.elevation] property in [data] instead.

### height

no setter
Overrides the default value for [BottomAppBar.height].

This property is obsolete and will be deprecated in a future release: please use the [BottomAppBarThemeData.height] property in [data] instead.

### padding

no setter
Overrides the default value for [BottomAppBar.padding].

This property is obsolete and will be deprecated in a future release: please use the [BottomAppBarThemeData.padding] property in [data] instead.

### shadowColor

no setter
Overrides the default value for [BottomAppBar.shadowColor].

This property is obsolete and will be deprecated in a future release: please use the [BottomAppBarThemeData.shadowColor] property in [data] instead.

### shape

no setter
Overrides the default value for [BottomAppBar.shape].

This property is obsolete and will be deprecated in a future release: please use the [BottomAppBarThemeData.shape] property in [data] instead.

### surfaceTintColor

no setter
Overrides the default value for [BottomAppBar.surfaceTintColor].

This property is obsolete and will be deprecated in a future release: please use the [BottomAppBarThemeData.surfaceTintColor] property in [data] instead.

If null, [BottomAppBar] will not display an overlay color.

See [Material.surfaceTintColor] for more details.

## 实例方法

### copyWith

```dart
BottomAppBarTheme copyWith({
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

This method is obsolete and will be deprecated in a future release: please use the [BottomAppBarThemeData.copyWith] method instead.
