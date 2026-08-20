---
title: CircularProgressIndicator
slug: CircularProgressIndicator-class
---

A Material Design circular progress indicator, which spins to indicate that the application is busy.

Learn more about [CircularProgressIndicator] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=O-rhXZLtpv0).

A widget that shows progress along a circle. There are two kinds of circular progress indicators:

- _Determinate_. Determinate progress indicators have a specific value at each point in time, and the value should increase monotonically from 0.0 to 1.0, at which time the indicator is complete. To create a determinate progress indicator, use a non-null [value] between 0.0 and 1.0.
- _Indeterminate_. Indeterminate progress indicators do not have a specific value at each point in time and instead indicate that progress is being made without indicating how much progress remains. To create an indeterminate progress indicator, use a null [value].

The indicator arc is displayed with [valueColor], an animated value. To specify a constant color use: `AlwaysStoppedAnimation<Color>(color)`.

<callout-box>

This example showcases determinate and indeterminate [CircularProgressIndicator]s. The [CircularProgressIndicator]s will use the ![updated Material 3 Design appearance](https://m3.material.io/components/progress-indicators/overview) when setting the [CircularProgressIndicator.year2023] flag to false.

{@macro material_ui.dartpad_guide}

{@example /example/lib/progress_indicator/circular_progress_indicator.0.dart#body}

</callout-box>

<callout-box>

This sample shows the creation of a [CircularProgressIndicator] with a changing value. When toggling the switch, [CircularProgressIndicator] uses a determinate value. As described in: https://m3.material.io/components/progress-indicators/overview

{@macro material_ui.dartpad_guide}

{@example /example/lib/progress_indicator/circular_progress_indicator.1.dart#body}

</callout-box>

{@template material_ui.ProgressIndicator.AnimationSynchronization}

## Animation synchronization

When multiple [CircularProgressIndicator]s or [LinearProgressIndicator]s are animating on screen simultaneously (e.g., in a list of loading items), their uncoordinated animations can appear visually cluttered. To address this, the animation of an indicator can be driven by a custom [AnimationController].

This allows multiple indicators to be synchronized to a single animation source. The most convenient way to achieve this for a group of indicators is by providing a controller via [ProgressIndicatorTheme] (see [ProgressIndicatorThemeData.controller]). All [CircularProgressIndicator]s or [LinearProgressIndicator]s within that theme's subtree will then share the same animation, resulting in a more coordinated and visually pleasing effect.

Alternatively, a specific [AnimationController] can be passed directly to the [controller] property of an individual indicator.
{@endtemplate}

<callout-box>

This sample demonstrates how to synchronize the indeterminate animations of multiple [CircularProgressIndicator]s using a [Theme].

Tapping the buttons adds or removes indicators. By default, they all share a [ProgressIndicatorThemeData.controller], which keeps their animations in sync.

Tapping the "Toggle" button sets the theme's controller to null. This forces each indicator to create its own internal controller, causing their animations to become desynchronized.

{@macro material_ui.dartpad_guide}

{@example /example/lib/progress_indicator/circular_progress_indicator.2.dart#body}

</callout-box>

See also:

- [LinearProgressIndicator], which displays progress along a line.
- [RefreshIndicator], which automatically displays a [CircularProgressIndicator] when the underlying vertical scrollable is overscrolled.
- <https://material.io/design/components/progress-indicators.html#circular-progress-indicators>

## 构造函数

### new

```dart
const CircularProgressIndicator({
  super.key,
  double? value,
  Color? backgroundColor,
  Color? color,
  Animation<Color?>? valueColor,
  double? strokeWidth,
  double? strokeAlign,
  String? semanticsLabel,
  String? semanticsValue,
  StrokeCap? strokeCap,
  BoxConstraints? constraints,
  double? trackGap,
  bool? year2023,
  EdgeInsetsGeometry? padding,
  AnimationController? controller,
})
```

Creates a circular progress indicator.

{@macro material_ui.ProgressIndicator.ProgressIndicator}

### adaptive

```dart
const CircularProgressIndicator.adaptive({
  super.key,
  double? value,
  Color? backgroundColor,
  Animation<Color?>? valueColor,
  double? strokeWidth,
  String? semanticsLabel,
  String? semanticsValue,
  StrokeCap? strokeCap,
  double? strokeAlign,
  BoxConstraints? constraints,
  double? trackGap,
  bool? year2023,
  EdgeInsetsGeometry? padding,
  AnimationController? controller,
})
```

Creates an adaptive progress indicator that is a [CupertinoActivityIndicator] on [TargetPlatform.iOS] & [TargetPlatform.macOS] and a [CircularProgressIndicator] in material theme/non-Apple platforms.

The [valueColor], [strokeWidth], [strokeAlign], [strokeCap], [semanticsLabel], [semanticsValue], [trackGap], [year2023] will be ignored on iOS & macOS.

{@macro material_ui.ProgressIndicator.ProgressIndicator}

## 静态属性

### defaultAnimationDuration

The default duration for one full cycle of the indeterminate animation.

During this period, the indicator completes several full rotations.

This duration is used when the widget creates its own [AnimationController] because no [controller] was provided, either directly or through a [ProgressIndicatorTheme].

### strokeAlignCenter

The indicator stroke is drawn on the center of the indicator path, with half of the [strokeWidth] on the inside, and the other half on the outside of the path.

This is a constant for use with [strokeAlign].

This is the default value for [strokeAlign].

### strokeAlignInside

The indicator stroke is drawn fully inside of the indicator path.

This is a constant for use with [strokeAlign].

### strokeAlignOutside

The indicator stroke is drawn on the outside of the indicator path.

This is a constant for use with [strokeAlign].

## 实例属性

### backgroundColor

override
no setter
{@template material_ui.CircularProgressIndicator.trackColor}
Color of the circular track being filled by the circular indicator.

If [CircularProgressIndicator.backgroundColor] is null then the ambient [ProgressIndicatorThemeData.circularTrackColor] will be used. If that is null, then the track will not be painted.
{@endtemplate}

### constraints

Defines minimum and maximum sizes for a [CircularProgressIndicator].

If null, then the [ProgressIndicatorThemeData.constraints] will be used. Otherwise, defaults to a minimum width and height of 36 pixels.

### controller

{@macro material_ui.ProgressIndicator.controller}

See also:

- [CircularProgressIndicator.defaultAnimationDuration], default duration for one full cycle of the indeterminate animation.

### padding

The padding around the indicator track.

If null, then the [ProgressIndicatorThemeData.circularTrackPadding] will be used. If that is null and [year2023] is false, then defaults to `EdgeInsets.all(4.0)` padding. Otherwise, defaults to zero padding.

### strokeAlign

The relative position of the stroke on a [CircularProgressIndicator].

Values typically range from -1.0 ([strokeAlignInside], inside stroke) to 1.0 ([strokeAlignOutside], outside stroke), without any bound constraints (e.g., a value of -2.0 is not typical, but allowed). A value of 0 ([strokeAlignCenter]) will center the border on the edge of the widget.

If [year2023] is true, then the default value is [strokeAlignCenter]. Otherwise, the default value is [strokeAlignInside].

### strokeCap

The progress indicator's line ending.

This determines the shape of the stroke ends of the progress indicator. By default, [strokeCap] is null. When [value] is null (indeterminate), the stroke ends are set to [StrokeCap.square]. When [value] is not null, the stroke ends are set to [StrokeCap.butt].

Setting [strokeCap] to [StrokeCap.round] will result in a rounded end. Setting [strokeCap] to [StrokeCap.butt] with [value] == null will result in a slightly different indeterminate animation; the indicator completely disappears and reappears on its minimum value. Setting [strokeCap] to [StrokeCap.square] with [value] != null will result in a different display of [value]. The indicator will start drawing from slightly less than the start, and end slightly after the end. This will produce an alternative result, as the default behavior, for example, that a [value] of 0.5 starts at 90 degrees and ends at 270 degrees. With [StrokeCap.square], it could start 85 degrees and end at 275 degrees.

### strokeWidth

The width of the line used to draw the circle.

### trackGap

The gap between the active indicator and the background track.

If [year2023] is true or [ThemeData.useMaterial3] is false, then no track gap will be drawn.

Set [trackGap] to 0 to hide the track gap.

If null, then the [ProgressIndicatorThemeData.trackGap] will be used. If that is null, then defaults to 4.

### year2023

When true, the [CircularProgressIndicator] will use the 2023 Material Design 3 appearance.

If null, then the [ProgressIndicatorThemeData.year2023] will be used. If that is null, then defaults to true.

If this is set to false, the [CircularProgressIndicator] will use the latest Material Design 3 appearance, which was introduced in December 2023.

If [ThemeData.useMaterial3] is false, then this property is ignored.
