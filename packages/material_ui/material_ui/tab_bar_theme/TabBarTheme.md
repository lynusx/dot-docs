---
title: TabBarTheme
slug: TabBarTheme-class
---

Defines default property values for descendant [TabBar] widgets.

Descendant widgets obtain the current [TabBarThemeData] object using [TabBarTheme.of]. Instances of [TabBarThemeData] can be customized with [TabBarThemeData.copyWith].

Typically a [TabBarThemeData] is specified as part of the overall [Theme] with [ThemeData.tabBarTheme].

See also:

- [TabBarThemeData], which describes the actual configuration of a tab bar theme.

## 构造函数

### new

```dart
const TabBarTheme({
  super.key,
  Decoration? indicator,
  Color? indicatorColor,
  TabBarIndicatorSize? indicatorSize,
  Color? dividerColor,
  double? dividerHeight,
  Color? labelColor,
  EdgeInsetsGeometry? labelPadding,
  TextStyle? labelStyle,
  Color? unselectedLabelColor,
  TextStyle? unselectedLabelStyle,
  WidgetStateProperty<Color?>? overlayColor,
  InteractiveInkFeatureFactory? splashFactory,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  TabAlignment? tabAlignment,
  TextScaler? textScaler,
  TabIndicatorAnimation? indicatorAnimation,
  TabBarThemeData? data,
  Widget? child,
})
```

Creates a tab bar theme that can be used with [ThemeData.tabBarTheme].

## 静态方法

### lerp

```dart
TabBarTheme lerp(TabBarTheme a, TabBarTheme b, double t)
```

Linearly interpolate between two tab bar themes.

{@macro dart.ui.shadow.lerp}

This method is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.lerp] instead.

### of

```dart
TabBarThemeData of(BuildContext context)
```

Returns the configuration [data] from the closest [TabBarTheme] ancestor. If there is no ancestor, it returns [ThemeData.tabBarTheme].

Typical usage is as follows:

```dart
TabBarThemeData theme = TabBarTheme.of(context);
```

## 实例属性

### data

no setter
The properties used for all descendant [TabBar] widgets.

### dividerColor

no setter
Overrides the default value for [TabBar.dividerColor].

This property is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.dividerColor] property in [data] instead.

### dividerHeight

no setter
Overrides the default value for [TabBar.dividerHeight].

This property is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.dividerHeight] property in [data] instead.

### indicator

no setter
Overrides the default value for [TabBar.indicator].

This property is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.indicator] property in [data] instead.

### indicatorAnimation

no setter
Overrides the default value for [TabBar.indicatorAnimation].

This property is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.indicatorAnimation] property in [data] instead.

### indicatorColor

no setter
Overrides the default value for [TabBar.indicatorColor].

This property is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.indicatorColor] property in [data] instead.

### indicatorSize

no setter
Overrides the default value for [TabBar.indicatorSize].

This property is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.indicatorSize] property in [data] instead.

### labelColor

no setter
Overrides the default value for [TabBar.labelColor].

This property is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.labelColor] property in [data] instead.

### labelPadding

no setter
Overrides the default value for [TabBar.labelPadding].

This property is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.labelPadding] property in [data] instead.

### labelStyle

no setter
Overrides the default value for [TabBar.labelStyle].

This property is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.labelStyle] property in [data] instead.

### mouseCursor

no setter
Overrides the default value of [TabBar.mouseCursor].

This property is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.mouseCursor] property in [data] instead.

### overlayColor

no setter
Overrides the default value for [TabBar.overlayColor].

This property is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.overlayColor] property in [data] instead.

### splashFactory

no setter
Overrides the default value for [TabBar.splashFactory].

This property is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.splashFactory] property in [data] instead.

### tabAlignment

no setter
Overrides the default value for [TabBar.tabAlignment].

This property is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.tabAlignment] property in [data] instead.

### textScaler

no setter
Overrides the default value for [TabBar.textScaler].

This property is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.textScaler] property in [data] instead.

### unselectedLabelColor

no setter
Overrides the default value for [TabBar.unselectedLabelColor].

This property is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.unselectedLabelColor] property in [data] instead.

### unselectedLabelStyle

no setter
Overrides the default value for [TabBar.unselectedLabelStyle].

This property is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.unselectedLabelStyle] property in [data] instead.

## 实例方法

### copyWith

```dart
TabBarTheme copyWith({
  Decoration? indicator,
  Color? indicatorColor,
  TabBarIndicatorSize? indicatorSize,
  Color? dividerColor,
  double? dividerHeight,
  Color? labelColor,
  EdgeInsetsGeometry? labelPadding,
  TextStyle? labelStyle,
  Color? unselectedLabelColor,
  TextStyle? unselectedLabelStyle,
  WidgetStateProperty<Color?>? overlayColor,
  InteractiveInkFeatureFactory? splashFactory,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  TabAlignment? tabAlignment,
  TextScaler? textScaler,
  TabIndicatorAnimation? indicatorAnimation,
})
```

Creates a copy of this object but with the given fields replaced with the new values.

This method is obsolete and will be deprecated in a future release: please use the [TabBarThemeData.copyWith] instead.
