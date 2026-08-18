---
title: TabBarThemeData
slug: TabBarThemeData-class
---

Defines default property values for descendant [TabBar] widgets.

Descendant widgets obtain the current [TabBarThemeData] object using [TabBarTheme.of]. Instances of [TabBarThemeData] can be customized with [TabBarThemeData.copyWith].

Typically a [TabBarThemeData] is specified as part of the overall [Theme] with [ThemeData.tabBarTheme].

All [TabBarThemeData] properties are `null` by default. When null, the [TabBar] will use the values from [ThemeData] if they exist, otherwise it will provide its own defaults. See the individual [TabBar] properties for details.

See also:

- [TabBar], which displays a row of tabs.
- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const TabBarThemeData({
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
  BorderRadius? splashBorderRadius,
})
```

Creates a tab bar theme that can be used with [ThemeData.tabBarTheme].

## 静态方法

### lerp

```dart
TabBarThemeData lerp(TabBarThemeData a, TabBarThemeData b, double t)
```

Linearly interpolate between two tab bar themes.

{@macro dart.ui.shadow.lerp}

## 实例属性

### dividerColor

Overrides the default value for [TabBar.dividerColor].

### dividerHeight

Overrides the default value for [TabBar.dividerHeight].

### indicator

Overrides the default value for [TabBar.indicator].

### indicatorAnimation

Overrides the default value for [TabBar.indicatorAnimation].

### indicatorColor

Overrides the default value for [TabBar.indicatorColor].

### indicatorSize

Overrides the default value for [TabBar.indicatorSize].

### labelColor

Overrides the default value for [TabBar.labelColor].

If [labelColor] is a [WidgetStateColor], then the effective color will depend on the [WidgetState.selected] state, i.e. if the [Tab] is selected or not. In case of unselected state, this [WidgetStateColor]'s resolved color will be used even if [TabBar.unselectedLabelColor] or [unselectedLabelColor] is non-null.

### labelPadding

Overrides the default value for [TabBar.labelPadding].

If there are few tabs with both icon and text and few tabs with only icon or text, this padding is vertically adjusted to provide uniform padding to all tabs.

### labelStyle

Overrides the default value for [TabBar.labelStyle].

### mouseCursor

{@macro flutter.material.tabs.mouseCursor}

If specified, overrides the default value of [TabBar.mouseCursor].

### overlayColor

Overrides the default value for [TabBar.overlayColor].

### splashBorderRadius

Defines the clipping radius of splashes that extend outside the bounds of the tab.

### splashFactory

Overrides the default value for [TabBar.splashFactory].

### tabAlignment

Overrides the default value for [TabBar.tabAlignment].

### textScaler

Overrides the default value for [TabBar.textScaler].

### unselectedLabelColor

Overrides the default value for [TabBar.unselectedLabelColor].

### unselectedLabelStyle

Overrides the default value for [TabBar.unselectedLabelStyle].

## 实例方法

### copyWith

```dart
TabBarThemeData copyWith({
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
  BorderRadius? splashBorderRadius,
})
```

Creates a copy of this object but with the given fields replaced with the new values.
