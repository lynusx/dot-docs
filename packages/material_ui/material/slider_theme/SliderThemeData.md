---
title: SliderThemeData
slug: SliderThemeData-class
---

Overrides the default values of visual properties for descendant [Slider] widgets.

Descendant widgets obtain the current [SliderThemeData] object with [SliderTheme.of]. Instances of [SliderThemeData] can be customized with [SliderThemeData.copyWith].

Typically a [SliderThemeData] is specified as part of the overall [Theme] with [ThemeData.sliderTheme].

This theme is for both the [Slider] and the [RangeSlider]. The properties that are only for the [Slider] are: [tickMarkShape], [thumbShape], [trackShape], and [valueIndicatorShape]. The properties that are only for the [RangeSlider] are [rangeTickMarkShape], [rangeThumbShape], [rangeTrackShape], [rangeValueIndicatorShape], [overlappingShapeStrokeColor], [minThumbSeparation], and [thumbSelector]. All other properties are used by both the [Slider] and the [RangeSlider].

The parts of a slider are:

- The "thumb", which is a shape that slides horizontally when the user drags it.
- The "track", which is the line that the slider thumb slides along.
- The "tick marks", which are regularly spaced marks that are drawn when using discrete divisions.
- The "value indicator", which appears when the user is dragging the thumb to indicate the value being selected.
- The "overlay", which appears around the thumb, and is shown when the thumb is pressed, focused, or hovered. It is painted underneath the thumb, so it must extend beyond the bounds of the thumb itself to actually be visible.
- The "active" side of the slider is the side between the thumb and the minimum value.
- The "inactive" side of the slider is the side between the thumb and the maximum value.
- The [Slider] is disabled when it is not accepting user input. See [Slider] for details on when this happens.

The thumb, track, tick marks, value indicator, and overlay can be customized by creating subclasses of [SliderTrackShape], [SliderComponentShape], and/or [SliderTickMarkShape]. See [RoundSliderThumbShape], [RectangularSliderTrackShape], [RoundSliderTickMarkShape], [RectangularSliderValueIndicatorShape], and [RoundSliderOverlayShape] for examples.

The track painting can be skipped by specifying 0 for [trackHeight]. The thumb painting can be skipped by specifying [SliderComponentShape.noThumb] for [SliderThemeData.thumbShape]. The overlay painting can be skipped by specifying [SliderComponentShape.noOverlay] for [SliderThemeData.overlayShape]. The tick mark painting can be skipped by specifying [SliderTickMarkShape.noTickMark] for [SliderThemeData.tickMarkShape]. The value indicator painting can be skipped by specifying the appropriate [ShowValueIndicator] for [SliderThemeData.showValueIndicator].

See also:

- [SliderTheme] widget, which can override the slider theme of its children.
- [Theme] widget, which performs a similar function to [SliderTheme], but for overall themes.
- [ThemeData], which has a default [SliderThemeData].
- [SliderComponentShape], which can be used to create custom shapes for the [Slider]'s thumb, overlay, and value indicator and the [RangeSlider]'s overlay.
- [SliderTrackShape], which can be used to create custom shapes for the [Slider]'s track.
- [SliderTickMarkShape], which can be used to create custom shapes for the [Slider]'s tick marks.
- [RangeSliderThumbShape], which can be used to create custom shapes for the [RangeSlider]'s thumb.
- [RangeSliderValueIndicatorShape], which can be used to create custom shapes for the [RangeSlider]'s value indicator.
- [RangeSliderTrackShape], which can be used to create custom shapes for the [RangeSlider]'s track.
- [RangeSliderTickMarkShape], which can be used to create custom shapes for the [RangeSlider]'s tick marks.

## 构造函数

### new

```dart
const SliderThemeData({
  double? trackHeight,
  Color? activeTrackColor,
  Color? inactiveTrackColor,
  Color? secondaryActiveTrackColor,
  Color? disabledActiveTrackColor,
  Color? disabledInactiveTrackColor,
  Color? disabledSecondaryActiveTrackColor,
  Color? activeTickMarkColor,
  Color? inactiveTickMarkColor,
  Color? disabledActiveTickMarkColor,
  Color? disabledInactiveTickMarkColor,
  Color? thumbColor,
  Color? overlappingShapeStrokeColor,
  Color? disabledThumbColor,
  Color? overlayColor,
  Color? valueIndicatorColor,
  Color? valueIndicatorStrokeColor,
  SliderComponentShape? overlayShape,
  SliderTickMarkShape? tickMarkShape,
  SliderComponentShape? thumbShape,
  SliderTrackShape? trackShape,
  SliderComponentShape? valueIndicatorShape,
  RangeSliderTickMarkShape? rangeTickMarkShape,
  RangeSliderThumbShape? rangeThumbShape,
  RangeSliderTrackShape? rangeTrackShape,
  RangeSliderValueIndicatorShape? rangeValueIndicatorShape,
  ShowValueIndicator? showValueIndicator,
  TextStyle? valueIndicatorTextStyle,
  double? minThumbSeparation,
  RangeThumbSelector? thumbSelector,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  SliderInteraction? allowedInteraction,
  EdgeInsetsGeometry? padding,
  WidgetStateProperty<Size?>? thumbSize,
  double? trackGap,
  bool? year2023,
})
```

Create a [SliderThemeData] given a set of exact values.

This will rarely be used directly. It is used by [lerp] to create intermediate themes based on two themes.

The simplest way to create a SliderThemeData is to use [copyWith] on the one you get from [SliderTheme.of], or create an entirely new one with [SliderThemeData.fromPrimaryColors].

{@tool snippet}

```dart
class Blissful extends StatefulWidget {
  const Blissful({super.key});

  @override
  State createState() => BlissfulState();
}

class BlissfulState extends State<Blissful> {
  double _bliss = 0;

  @override
  Widget build(BuildContext context) {
    return SliderTheme(
      data: SliderTheme.of(context).copyWith(activeTrackColor: const Color(0xff404080)),
      child: Slider(
        onChanged: (double value) { setState(() { _bliss = value; }); },
        value: _bliss,
      ),
    );
  }
}
```

{@end-tool}

### fromPrimaryColors

```dart
SliderThemeData.fromPrimaryColors({
  required Color primaryColor,
  required Color primaryColorDark,
  required Color primaryColorLight,
  required TextStyle valueIndicatorTextStyle,
})
```

Generates a SliderThemeData from three main colors.

Usually these are the primary, dark and light colors from a [ThemeData].

The opacities of these colors will be overridden with the Material Design defaults when assigning them to the slider theme component colors.

This is used to generate the default slider theme for a [ThemeData].

## 静态方法

### lerp

```dart
SliderThemeData lerp(SliderThemeData a, SliderThemeData b, double t)
```

Linearly interpolate between two slider themes.

{@macro dart.ui.shadow.lerp}

## 实例属性

### activeTickMarkColor

The color of the track's tick marks that are drawn between the [Slider.min] position and the current thumb position.

### activeTrackColor

The color of the [Slider] track between the [Slider.min] position and the current thumb position.

### allowedInteraction

Allowed way for the user to interact with the [Slider].

If specified, overrides the default value of [Slider.allowedInteraction].

### disabledActiveTickMarkColor

The color of the track's tick marks that are drawn between the [Slider.min] position and the current thumb position when the [Slider] is disabled.

### disabledActiveTrackColor

The color of the [Slider] track between the [Slider.min] position and the current thumb position when the [Slider] is disabled.

### disabledInactiveTickMarkColor

The color of the track's tick marks that are drawn between the current thumb position and the [Slider.max] position when the [Slider] is disabled.

### disabledInactiveTrackColor

The color of the [Slider] track between the current thumb position and the [Slider.max] position when the [Slider] is disabled.

### disabledSecondaryActiveTrackColor

The color of the [Slider] track between the current thumb position and the [Slider.secondaryTrackValue] position when the [Slider] is disabled.

### disabledThumbColor

The color given to the [thumbShape] to draw itself with when the [Slider] is disabled.

### inactiveTickMarkColor

The color of the track's tick marks that are drawn between the current thumb position and the [Slider.max] position.

### inactiveTrackColor

The color of the [Slider] track between the current thumb position and the [Slider.max] position.

### minThumbSeparation

Limits the thumb's separation distance.

Use this only if you want to control the visual appearance of the thumbs in terms of a logical pixel value. This can be done when you want a specific look for thumbs when they are close together. To limit with the real values, rather than logical pixels, the values can be restricted by the parent.

### mouseCursor

{@macro flutter.material.slider.mouseCursor}

If specified, overrides the default value of [Slider.mouseCursor].

### overlappingShapeStrokeColor

The color given to the perimeter of the top [rangeThumbShape] when the thumbs are overlapping and the top [rangeValueIndicatorShape] when the value indicators are overlapping.

### overlayColor

The color of the overlay drawn around the slider thumb when it is pressed, focused, or hovered.

This is typically a semi-transparent color.

### overlayShape

The shape that will be used to draw the [Slider]'s overlay.

Both the [overlayColor] and a non default [overlayShape] may be specified. The default [overlayShape] refers to the [overlayColor].

The default value is [RoundSliderOverlayShape].

### padding

Determines the padding around the [Slider].

If specified, this padding overrides the default vertical padding of the [Slider], defaults to the height of the overlay shape, and the horizontal padding, defaults to the width of the thumb shape or overlay shape, whichever is larger.

### rangeThumbShape

The shape that will be used for the [RangeSlider]'s thumbs.

By default the same shape is used for both thumbs, but strokes the top thumb when it overlaps the bottom thumb. The top thumb is always the last selected thumb.

The default value is [RoundRangeSliderThumbShape].

See also:

- [RoundSliderThumbShape], which is the default thumb shape for the [Slider].

### rangeTickMarkShape

The shape that will be used to draw the [RangeSlider]'s tick marks.

The [RangeSliderTickMarkShape.getPreferredSize] is used to help determine the location of each tick mark on the track. The slider's minimum size will be at least this big.

The default value is [RoundRangeSliderTickMarkShape].

See also:

- [RoundSliderTickMarkShape], which is the default tick mark shape for the [Slider].

### rangeTrackShape

The shape that will be used to draw the [RangeSlider]'s track.

The [SliderTrackShape.getPreferredRect] method is used to map slider-relative gesture coordinates to the correct thumb position on the track. It is also used to horizontally position the tick marks, when the slider is discrete.

The default value is [RoundedRectRangeSliderTrackShape].

See also:

- [RoundedRectSliderTrackShape], which is the default track shape for the [Slider].

### rangeValueIndicatorShape

The shape that will be used for the [RangeSlider]'s value indicators.

The default shape uses the same value indicator for each thumb, but strokes the top value indicator when it overlaps the bottom value indicator. The top indicator corresponds to the top thumb, which is always the most recently selected thumb.

The default value is [PaddleRangeSliderValueIndicatorShape].

See also:

- [PaddleSliderValueIndicatorShape], which is the default value indicator shape for the [Slider].

### secondaryActiveTrackColor

The color of the [Slider] track between the current thumb position and the [Slider.secondaryTrackValue] position.

### showValueIndicator

Whether the value indicator should be shown for different types of sliders.

By default, [showValueIndicator] is set to [ShowValueIndicator.onlyForDiscrete]. The value indicator is only shown when the thumb is being touched.

### thumbColor

The color given to the [thumbShape] to draw itself with.

### thumbSelector

Determines which thumb should be selected when the slider is interacted with.

If null, the default thumb selector finds the closest thumb, excluding taps that are between the thumbs and not within any one touch target. When the selection is within the touch target bounds of both thumbs, no thumb is selected until the selection is moved.

Override this for custom thumb selection.

### thumbShape

The shape that will be used to draw the [Slider]'s thumb.

The default value is [RoundSliderThumbShape].

See also:

- [RoundRangeSliderThumbShape], which is the default thumb shape for the [RangeSlider].

### thumbSize

The size of the [HandleThumbShape] thumb.

If [SliderThemeData.thumbShape] is [HandleThumbShape], this property is used to set the size of the thumb. Otherwise, the default thumb size is 4 pixels for the width and 44 pixels for the height.

### tickMarkShape

The shape that will be used to draw the [Slider]'s tick marks.

The [SliderTickMarkShape.getPreferredSize] is used to help determine the location of each tick mark on the track. The slider's minimum size will be at least this big.

The default value is [RoundSliderTickMarkShape].

See also:

- [RoundRangeSliderTickMarkShape], which is the default tick mark shape for the range slider.

### trackGap

The size of the gap between the active and inactive tracks of the [GappedSliderTrackShape].

If [SliderThemeData.trackShape] is [GappedSliderTrackShape], this property is used to set the gap between the active and inactive tracks. Otherwise, the default gap size is 6.0 pixels.

The Slider defaults to [GappedSliderTrackShape] when the track shape is not specified, and the [trackGap] can be used to adjust the gap size.

If [Slider.year2023] is true or [ThemeData.useMaterial3] is false, then the Slider track shape defaults to [RoundedRectSliderTrackShape] and the [trackGap] is ignored. In this case, set the track shape to [GappedSliderTrackShape] to use the [trackGap].

Defaults to 6.0 pixels of gap between the active and inactive tracks.

### trackHeight

The height of the [Slider] track.

### trackShape

The shape that will be used to draw the [Slider]'s track.

The [SliderTrackShape.getPreferredRect] method is used to map slider-relative gesture coordinates to the correct thumb position on the track. It is also used to horizontally position tick marks, when the slider is discrete.

The default value is [RoundedRectSliderTrackShape].

See also:

- [RoundedRectRangeSliderTrackShape], which is the default track shape for the [RangeSlider].

### valueIndicatorColor

The color given to the [valueIndicatorShape] to draw itself with.

### valueIndicatorShape

The shape that will be used to draw the [Slider]'s value indicator.

The default value is [PaddleSliderValueIndicatorShape].

See also:

- [PaddleRangeSliderValueIndicatorShape], which is the default value indicator shape for the [RangeSlider].

### valueIndicatorStrokeColor

The color given to the [valueIndicatorShape] stroke.

### valueIndicatorTextStyle

The text style for the text on the value indicator.

### year2023

Overrides the default value of [Slider.year2023] and [RangeSlider.year2023].

When true, the [Slider] and [RangeSlider] will use the 2023 Material Design 3 appearance. Defaults to true.

If this is set to false, the [Slider] and [RangeSlider] will use the latest Material Design 3 appearance, which was introduced in December 2023.

If [ThemeData.useMaterial3] is false, then this property is ignored.

## 实例方法

### copyWith

```dart
SliderThemeData copyWith({
  double? trackHeight,
  Color? activeTrackColor,
  Color? inactiveTrackColor,
  Color? secondaryActiveTrackColor,
  Color? disabledActiveTrackColor,
  Color? disabledInactiveTrackColor,
  Color? disabledSecondaryActiveTrackColor,
  Color? activeTickMarkColor,
  Color? inactiveTickMarkColor,
  Color? disabledActiveTickMarkColor,
  Color? disabledInactiveTickMarkColor,
  Color? thumbColor,
  Color? overlappingShapeStrokeColor,
  Color? disabledThumbColor,
  Color? overlayColor,
  Color? valueIndicatorColor,
  Color? valueIndicatorStrokeColor,
  SliderComponentShape? overlayShape,
  SliderTickMarkShape? tickMarkShape,
  SliderComponentShape? thumbShape,
  SliderTrackShape? trackShape,
  SliderComponentShape? valueIndicatorShape,
  RangeSliderTickMarkShape? rangeTickMarkShape,
  RangeSliderThumbShape? rangeThumbShape,
  RangeSliderTrackShape? rangeTrackShape,
  RangeSliderValueIndicatorShape? rangeValueIndicatorShape,
  ShowValueIndicator? showValueIndicator,
  TextStyle? valueIndicatorTextStyle,
  double? minThumbSeparation,
  RangeThumbSelector? thumbSelector,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  SliderInteraction? allowedInteraction,
  EdgeInsetsGeometry? padding,
  WidgetStateProperty<Size?>? thumbSize,
  double? trackGap,
  bool? year2023,
})
```

Creates a copy of this object but with the given fields replaced with the new values.
