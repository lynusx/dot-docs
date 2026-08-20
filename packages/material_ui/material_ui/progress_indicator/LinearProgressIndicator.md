---
title: LinearProgressIndicator
slug: LinearProgressIndicator-class
---

A Material Design linear progress indicator, also known as a progress bar.

Learn more about [LinearProgressIndicator] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=O-rhXZLtpv0).

A widget that shows progress along a line. There are two kinds of linear progress indicators:

- _Determinate_. Determinate progress indicators have a specific value at each point in time, and the value should increase monotonically from 0.0 to 1.0, at which time the indicator is complete. To create a determinate progress indicator, use a non-null [value] between 0.0 and 1.0.
- _Indeterminate_. Indeterminate progress indicators do not have a specific value at each point in time and instead indicate that progress is being made without indicating how much progress remains. To create an indeterminate progress indicator, use a null [value].

The indicator line is displayed with [valueColor], an animated value. To specify a constant color value use: `AlwaysStoppedAnimation<Color>(color)`.

The minimum height of the indicator can be specified using [minHeight]. The indicator can be made taller by wrapping the widget with a [SizedBox].

<callout-box>

This example showcases determinate and indeterminate [LinearProgressIndicator]s. The [LinearProgressIndicator]s will use the ![updated Material 3 Design appearance](https://m3.material.io/components/progress-indicators/overview) when setting the [LinearProgressIndicator.year2023] flag to false.

{@macro material_ui.dartpad_guide}

{@example /example/lib/progress_indicator/linear_progress_indicator.0.dart#body}

</callout-box>

<callout-box>

This sample shows the creation of a [LinearProgressIndicator] with a changing value. When toggling the switch, [LinearProgressIndicator] uses a determinate value. As described in: https://m3.material.io/components/progress-indicators/overview

{@macro material_ui.dartpad_guide}

{@example /example/lib/progress_indicator/linear_progress_indicator.1.dart#body}

</callout-box>

{@macro material_ui.ProgressIndicator.AnimationSynchronization}

See the documentation of [CircularProgressIndicator] for an example on this topic.

See also:

- [CircularProgressIndicator], which shows progress along a circular arc.
- [RefreshIndicator], which automatically displays a [CircularProgressIndicator] when the underlying vertical scrollable is overscrolled.
- <https://material.io/design/components/progress-indicators.html#linear-progress-indicators>

## 构造函数

### new

```dart
const LinearProgressIndicator({
  super.key,
  double? value,
  Color? backgroundColor,
  Color? color,
  Animation<Color?>? valueColor,
  double? minHeight,
  String? semanticsLabel,
  String? semanticsValue,
  BorderRadiusGeometry? borderRadius,
  Color? stopIndicatorColor,
  double? stopIndicatorRadius,
  double? trackGap,
  bool? year2023,
  AnimationController? controller,
})
```

Creates a linear progress indicator.

{@macro material_ui.ProgressIndicator.ProgressIndicator}

## 静态属性

### defaultAnimationDuration

The default duration for one full cycle of the indeterminate animation.

This duration is used when the widget creates its own [AnimationController] because no [controller] was provided, either directly or through a [ProgressIndicatorTheme].

## 实例属性

### backgroundColor

override
no setter
{@template material_ui.LinearProgressIndicator.trackColor}
Color of the track being filled by the linear indicator.

If [LinearProgressIndicator.backgroundColor] is null then the ambient [ProgressIndicatorThemeData.linearTrackColor] will be used. If that is null, then the ambient theme's [ColorScheme.background] will be used to draw the track.
{@endtemplate}

### borderRadius

The border radius of both the indicator and the track.

If null, then the [ProgressIndicatorThemeData.borderRadius] will be used. If that is also null, then defaults to radius of 2, which produces a rounded shape with a rounded indicator. If [ThemeData.useMaterial3] is false, then defaults to [BorderRadius.zero], which produces a rectangular shape with a rectangular indicator.

### controller

{@template material_ui.ProgressIndicator.controller}
An optional [AnimationController] that controls the animation of this indeterminate progress indicator.

This controller is only used when the indicator is indeterminate (i.e., when [value] is null). If this property is non-null, [value] must be null.

The controller's value is expected to be a linear progression from 0.0 to 1.0, which represents one full cycle of the indeterminate animation.

If this controller is null (and [value] is also null), the widget will look for a [ProgressIndicatorThemeData.controller]. If that is also null, the widget will create and manage its own internal [AnimationController] to drive the default indeterminate animation.
{@endtemplate}

See also:

- [LinearProgressIndicator.defaultAnimationDuration], default duration for one full cycle of the indeterminate animation.

### minHeight

{@template material_ui.LinearProgressIndicator.minHeight}
The minimum height of the line used to draw the linear indicator.

If [LinearProgressIndicator.minHeight] is null then it will use the ambient [ProgressIndicatorThemeData.linearMinHeight]. If that is null it will use 4dp.
{@endtemplate}

### stopIndicatorColor

The color of the stop indicator.

If [year2023] is true or [ThemeData.useMaterial3] is false, then no stop indicator will be drawn.

If null, then the [ProgressIndicatorThemeData.stopIndicatorColor] will be used. If that is null, then the [ColorScheme.primary] will be used.

### stopIndicatorRadius

The radius of the stop indicator.

If [year2023] is true or [ThemeData.useMaterial3] is false, then no stop indicator will be drawn.

Set [stopIndicatorRadius] to 0 to hide the stop indicator.

If null, then the [ProgressIndicatorThemeData.stopIndicatorRadius] will be used. If that is null, then defaults to 2.

### trackGap

The gap between the indicator and the track.

If [year2023] is true or [ThemeData.useMaterial3] is false, then no track gap will be drawn.

Set [trackGap] to 0 to hide the track gap.

If null, then the [ProgressIndicatorThemeData.trackGap] will be used. If that is null, then defaults to 4.

### year2023

When true, the [LinearProgressIndicator] will use the 2023 Material Design 3 appearance.

If null, then the [ProgressIndicatorThemeData.year2023] will be used. If that is null, then defaults to true.

If this is set to false, the [LinearProgressIndicator] will use the latest Material Design 3 appearance, which was introduced in December 2023.

If [ThemeData.useMaterial3] is false, then this property is ignored.
