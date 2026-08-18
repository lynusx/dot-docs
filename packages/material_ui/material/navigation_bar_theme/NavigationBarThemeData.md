---
title: NavigationBarThemeData
slug: NavigationBarThemeData-class
---

Defines default property values for descendant [NavigationBar] widgets.

Descendant widgets obtain the current [NavigationBarThemeData] object using [NavigationBarTheme.of]. Instances of [NavigationBarThemeData] can be customized with [NavigationBarThemeData.copyWith].

Typically a [NavigationBarThemeData] is specified as part of the overall [Theme] with [ThemeData.navigationBarTheme]. Alternatively, a [NavigationBarTheme] inherited widget can be used to theme [NavigationBar]s in a subtree of widgets.

All [NavigationBarThemeData] properties are `null` by default. When null, the [NavigationBar] will provide its own defaults based on the overall [Theme]'s textTheme and colorScheme. See the individual [NavigationBar] properties for details.

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const NavigationBarThemeData({
  double? height,
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  Color? indicatorColor,
  ShapeBorder? indicatorShape,
  WidgetStateProperty<TextStyle?>? labelTextStyle,
  WidgetStateProperty<IconThemeData?>? iconTheme,
  NavigationDestinationLabelBehavior? labelBehavior,
  WidgetStateProperty<Color?>? overlayColor,
  EdgeInsetsGeometry? labelPadding,
})
```

Creates a theme that can be used for [ThemeData.navigationBarTheme] and [NavigationBarTheme].

## 静态方法

### lerp

```dart
NavigationBarThemeData? lerp(
  NavigationBarThemeData? a,
  NavigationBarThemeData? b,
  double t,
)
```

Linearly interpolate between two navigation rail themes.

If both arguments are null then null is returned.

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

Overrides the default value of [NavigationBar.backgroundColor].

### elevation

Overrides the default value of [NavigationBar.elevation].

### height

Overrides the default value of [NavigationBar.height].

### iconTheme

The theme to merge with the default icon theme for [NavigationDestination] icons.

You can use this to specify a different icon theme when the icon is selected.

### indicatorColor

Overrides the default value of [NavigationBar]'s selection indicator.

### indicatorShape

Overrides the default shape of the [NavigationBar]'s selection indicator.

### labelBehavior

Overrides the default value of [NavigationBar.labelBehavior].

### labelPadding

Overrides the default value of [NavigationBar.labelPadding].

### labelTextStyle

The style to merge with the default text style for [NavigationDestination] labels.

You can use this to specify a different style when the label is selected.

### overlayColor

Overrides the default value of [NavigationBar.overlayColor].

### shadowColor

Overrides the default value of [NavigationBar.shadowColor].

### surfaceTintColor

Overrides the default value of [NavigationBar.surfaceTintColor].

## 实例方法

### copyWith

```dart
NavigationBarThemeData copyWith({
  double? height,
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  Color? indicatorColor,
  ShapeBorder? indicatorShape,
  WidgetStateProperty<TextStyle?>? labelTextStyle,
  WidgetStateProperty<IconThemeData?>? iconTheme,
  NavigationDestinationLabelBehavior? labelBehavior,
  WidgetStateProperty<Color?>? overlayColor,
  EdgeInsetsGeometry? labelPadding,
})
```

Creates a copy of this object with the given fields replaced with the new values.
