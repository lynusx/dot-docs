---
title: ProgressIndicatorThemeData
slug: ProgressIndicatorThemeData-class
---

Overrides the default values of visual properties for descendant [ProgressIndicator] widgets.

Descendant widgets obtain the current [ProgressIndicatorThemeData] object with [ProgressIndicatorTheme.of]. Instances of [ProgressIndicatorThemeData] can be customized with [ProgressIndicatorThemeData.copyWith].

Typically a [ProgressIndicatorThemeData] is specified as part of the overall [Theme] with [ThemeData.progressIndicatorTheme].

See also:

- [ProgressIndicatorTheme], an [InheritedWidget] that propagates the theme down its subtree.
- [ThemeData.progressIndicatorTheme], which describes the defaults for any progress indicators as part of the application's [ThemeData].

## 构造函数

### new

```dart
const ProgressIndicatorThemeData({
  Color? color,
  Color? linearTrackColor,
  double? linearMinHeight,
  Color? circularTrackColor,
  Color? refreshBackgroundColor,
  BorderRadiusGeometry? borderRadius,
  Color? stopIndicatorColor,
  double? stopIndicatorRadius,
  double? strokeWidth,
  double? strokeAlign,
  StrokeCap? strokeCap,
  BoxConstraints? constraints,
  double? trackGap,
  EdgeInsetsGeometry? circularTrackPadding,
  bool? year2023,
  AnimationController? controller,
})
```

Creates the set of properties used to configure [ProgressIndicator] widgets.

## 静态方法

### lerp

```dart
ProgressIndicatorThemeData? lerp(
  ProgressIndicatorThemeData? a,
  ProgressIndicatorThemeData? b,
  double t,
)
```

Linearly interpolate between two progress indicator themes.

If both arguments are null, then null is returned.

## 实例属性

### borderRadius

Overrides the border radius of the [ProgressIndicator].

### circularTrackColor

{@macro flutter.material.CircularProgressIndicator.trackColor}

### circularTrackPadding

Overrides the padding of the [CircularProgressIndicator].

### color

The color of the [ProgressIndicator]'s indicator.

If null, then it will use [ColorScheme.primary] of the ambient [ThemeData.colorScheme].

See also:

- [ProgressIndicator.color], which specifies the indicator color for a specific progress indicator.
- [ProgressIndicator.valueColor], which specifies the indicator color a an animated color.

### constraints

Overrides the constraints of the [CircularProgressIndicator].

### controller

Defines a default [AnimationController] for descendant [CircularProgressIndicator] and [LinearProgressIndicator] widgets.

If a descendant progress indicator's `controller` property is null, this controller will be used to drive its indeterminate animation. This allows a single controller to synchronize the animations of multiple indicators.

If this property is also null, the progress indicator will create and manage its own internal [AnimationController].

### linearMinHeight

{@macro flutter.material.LinearProgressIndicator.minHeight}

### linearTrackColor

{@macro flutter.material.LinearProgressIndicator.trackColor}

### refreshBackgroundColor

{@macro flutter.material.RefreshProgressIndicator.backgroundColor}

### stopIndicatorColor

Overrides the stop indicator color of the [LinearProgressIndicator].

If [LinearProgressIndicator.year2023] is true or [ThemeData.useMaterial3] is false, then no stop indicator will be drawn.

### stopIndicatorRadius

Overrides the stop indicator radius of the [LinearProgressIndicator].

If [LinearProgressIndicator.year2023] is true or [ThemeData.useMaterial3] is false, then no stop indicator will be drawn.

### strokeAlign

Overrides the stroke align of the [CircularProgressIndicator].

### strokeCap

Overrides the stroke cap of the [CircularProgressIndicator].

### strokeWidth

Overrides the stroke width of the [CircularProgressIndicator].

### trackGap

Overrides the active indicator and the background track.

If [CircularProgressIndicator.year2023] is true or [ThemeData.useMaterial3] is false, then no track gap will be drawn.

If [LinearProgressIndicator.year2023] is true or [ThemeData.useMaterial3] is false, then no track gap will be drawn.

### year2023

Overrides the [CircularProgressIndicator.year2023] and [LinearProgressIndicator.year2023] properties.

When true, the [CircularProgressIndicator] and [LinearProgressIndicator] will use the 2023 Material Design 3 appearance. Defaults to true.

If this is set to false, the [CircularProgressIndicator] and [LinearProgressIndicator] will use the latest Material Design 3 appearance, which was introduced in December 2023.

If [ThemeData.useMaterial3] is false, then this property is ignored.

## 实例方法

### copyWith

```dart
ProgressIndicatorThemeData copyWith({
  Color? color,
  Color? linearTrackColor,
  double? linearMinHeight,
  Color? circularTrackColor,
  Color? refreshBackgroundColor,
  BorderRadiusGeometry? borderRadius,
  Color? stopIndicatorColor,
  double? stopIndicatorRadius,
  double? strokeWidth,
  double? strokeAlign,
  StrokeCap? strokeCap,
  BoxConstraints? constraints,
  double? trackGap,
  EdgeInsetsGeometry? circularTrackPadding,
  bool? year2023,
  AnimationController? controller,
})
```

Creates a copy of this object but with the given fields replaced with the new values.
