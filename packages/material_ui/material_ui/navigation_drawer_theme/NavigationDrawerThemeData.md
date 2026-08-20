---
title: NavigationDrawerThemeData
slug: NavigationDrawerThemeData-class
---

Defines default property values for descendant [NavigationDrawer] widgets.

Descendant widgets obtain the current [NavigationDrawerThemeData] object using [NavigationDrawerTheme.of]. Instances of [NavigationDrawerThemeData] can be customized with [NavigationDrawerThemeData.copyWith].

Typically a [NavigationDrawerThemeData] is specified as part of the overall [Theme] with [ThemeData.navigationDrawerTheme]. Alternatively, a [NavigationDrawerTheme] inherited widget can be used to theme [NavigationDrawer]s in a subtree of widgets.

All [NavigationDrawerThemeData] properties are `null` by default. When null, the [NavigationDrawer] will provide its own defaults based on the overall [Theme]'s textTheme and colorScheme. See the individual [NavigationDrawer] properties for details.

See also:

- [ThemeData], which describes the overall theme information for the application.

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

Creates a theme that can be used for [ThemeData.navigationDrawerTheme] and [NavigationDrawerTheme].

## 静态方法

### lerp

```dart
NavigationDrawerThemeData? lerp(
  NavigationDrawerThemeData? a,
  NavigationDrawerThemeData? b,
  double t,
)
```

Linearly interpolate between two navigation rail themes.

If both arguments are null then null is returned.

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

Overrides the default value of [NavigationDrawer.backgroundColor].

### elevation

Overrides the default value of [NavigationDrawer.elevation].

### iconTheme

The theme to merge with the default icon theme for [NavigationDestination] icons.

You can use this to specify a different icon theme when the icon is selected.

### indicatorColor

Overrides the default value of [NavigationDrawer]'s selection indicator.

### indicatorShape

Overrides the default shape of the [NavigationDrawer]'s selection indicator.

### indicatorSize

Overrides the default size of the [NavigationDrawer]'s selection indicator.

### labelTextStyle

The style to merge with the default text style for [NavigationDestination] labels.

You can use this to specify a different style when the label is selected.

### shadowColor

Overrides the default value of [NavigationDrawer.shadowColor].

### surfaceTintColor

Overrides the default value of [NavigationDrawer.surfaceTintColor].

### tileHeight

Overrides the default height of [NavigationDrawerDestination].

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

Creates a copy of this object with the given fields replaced with the new values.
