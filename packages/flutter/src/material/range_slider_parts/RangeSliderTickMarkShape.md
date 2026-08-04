---
title: RangeSliderTickMarkShape
slug: RangeSliderTickMarkShape-class
---

Base class for [RangeSlider] tick mark shapes.

This is a simplified version of [SliderComponentShape] with a [SliderThemeData] passed when getting the preferred size.

See also:

- [RoundRangeSliderTickMarkShape] for the default [RangeSlider]'s tick mark shape that paints a solid circle.
- [RangeSliderThumbShape], which can be used to create custom shapes for the [RangeSlider]'s thumb.
- [RangeSliderTrackShape], which can be used to create custom shapes for the [RangeSlider]'s track.
- [RangeSliderValueIndicatorShape], which can be used to create custom shapes for the [RangeSlider]'s value indicator.
- [SliderComponentShape], which can be used to create custom shapes for the [Slider]'s thumb, overlay, and value indicator and the [RangeSlider]'s overlay.

## 构造函数

### new

```dart
const RangeSliderTickMarkShape()
```

This abstract const constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例方法

### getPreferredSize

```dart
Size getPreferredSize({
  required SliderThemeData sliderTheme,
  bool isEnabled,
})
```

Returns the preferred size of the shape.

It is used to help position the tick marks within the slider.

{@macro flutter.material.RangeSliderThumbShape.paint.sliderTheme}

{@macro flutter.material.RangeSliderThumbShape.getPreferredSize.isEnabled}

### paint

```dart
void paint(
  PaintingContext context,
  Offset center, {
  required RenderBox parentBox,
  required SliderThemeData sliderTheme,
  required Animation<double> enableAnimation,
  required Offset startThumbCenter,
  required Offset endThumbCenter,
  bool isEnabled,
  required TextDirection textDirection,
})
```

Paints the slider track.

{@macro flutter.material.RangeSliderThumbShape.paint.context}

{@macro flutter.material.SliderComponentShape.paint.center}

{@macro flutter.material.RangeSliderValueIndicatorShape.paint.parentBox}

{@macro flutter.material.RangeSliderThumbShape.paint.sliderTheme}

{@macro flutter.material.RangeSliderThumbShape.paint.enableAnimation}

{@macro flutter.material.RangeSliderThumbShape.getPreferredSize.isEnabled}

The `textDirection` argument can be used to determine how the tick marks are painted depending on whether they are on an active track segment or not.

{@template flutter.material.RangeSliderTickMarkShape.paint.trackSegment}
The track segment between the two thumbs is the active track segment. The track segments between the thumb and each end of the slider are the inactive track segments. In [TextDirection.ltr], the start of the slider is on the left, and in [TextDirection.rtl], the start of the slider is on the right.
{@endtemplate}

