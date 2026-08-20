---
title: NavigationRailThemeData
slug: NavigationRailThemeData-class
---

Defines default property values for descendant [NavigationRail] widgets.

Descendant widgets obtain the current [NavigationRailThemeData] object using [NavigationRailTheme.of]. Instances of [NavigationRailThemeData] can be customized with [NavigationRailThemeData.copyWith].

Typically a [NavigationRailThemeData] is specified as part of the overall [Theme] with [ThemeData.navigationRailTheme].

All [NavigationRailThemeData] properties are `null` by default. When null, the [NavigationRail] will use the values from [ThemeData] if they exist, otherwise it will provide its own defaults based on the overall [Theme]'s textTheme and colorScheme. See the individual [NavigationRail] properties for details.

See also:

- [ThemeData], which describes the overall theme information for the application.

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

Creates a theme that can be used for [ThemeData.navigationRailTheme].

## 静态方法

### lerp

```dart
NavigationRailThemeData? lerp(
  NavigationRailThemeData? a,
  NavigationRailThemeData? b,
  double t,
)
```

Linearly interpolate between two navigation rail themes.

If both arguments are null then null is returned.

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

Color to be used for the [NavigationRail]'s background.

### elevation

The z-coordinate to be used for the [NavigationRail]'s elevation.

### groupAlignment

The alignment for the [NavigationRailDestination]s as they are positioned within the [NavigationRail].

### indicatorColor

Overrides the default value of [NavigationRail]'s selection indicator color, when [useIndicator] is true.

### indicatorShape

Overrides the default shape of the [NavigationRail]'s selection indicator.

### labelType

The type that defines the layout and behavior of the labels in the [NavigationRail].

### minExtendedWidth

Overrides the default value of [NavigationRail]'s minimum width when it is extended.

### minWidth

Overrides the default value of [NavigationRail]'s minimum width when it is not extended.

### selectedIconTheme

The theme to merge with the default icon theme for [NavigationRailDestination] icons, when the destination is selected.

### selectedLabelTextStyle

The style to merge with the default text style for [NavigationRailDestination] labels, when the destination is selected.

### unselectedIconTheme

The theme to merge with the default icon theme for [NavigationRailDestination] icons, when the destination is not selected.

### unselectedLabelTextStyle

The style to merge with the default text style for [NavigationRailDestination] labels, when the destination is not selected.

### useIndicator

Whether or not the selected [NavigationRailDestination] should include a [NavigationIndicator].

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

Creates a copy of this object with the given fields replaced with the new values.
