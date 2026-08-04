---
title: RangeSliderValueIndicatorShape
slug: RangeSliderValueIndicatorShape-class
---

Base class for [RangeSlider] value indicator shapes.

See also:

- [PaddleRangeSliderValueIndicatorShape] for the default [RangeSlider]'s value indicator shape that paints a custom path with text in it.
- [RangeSliderTickMarkShape], which can be used to create custom shapes for the [RangeSlider]'s tick marks.
- [RangeSliderThumbShape], which can be used to create custom shapes for the [RangeSlider]'s thumb.
- [RangeSliderTrackShape], which can be used to create custom shapes for the [RangeSlider]'s track.
- [SliderComponentShape], which can be used to create custom shapes for the [Slider]'s thumb, overlay, and value indicator and the [RangeSlider]'s overlay.

## 构造函数

### new

```dart
const RangeSliderValueIndicatorShape()
```

This abstract const constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例方法

### getHorizontalShift

```dart
double getHorizontalShift({
  RenderBox? parentBox,
  Offset? center,
  TextPainter? labelPainter,
  Animation<double>? activationAnimation,
  double? textScaleFactor,
  Size? sizeWithOverflow,
})
```

Determines the best offset to keep this shape on the screen.

Override this method when the center of the value indicator should be shifted from the vertical center of the thumb.

### getPreferredSize

```dart
Size getPreferredSize(
  bool isEnabled,
  bool isDiscrete, {
  required TextPainter labelPainter,
  required double textScaleFactor,
})
```

Returns the preferred size of the shape, based on the given conditions.

{@macro flutter.material.RangeSliderThumbShape.getPreferredSize.isEnabled}

{@macro flutter.material.RangeSliderThumbShape.getPreferredSize.isDiscrete}

The `labelPainter` argument helps determine the width of the shape. It is variable width because it is derived from a formatted string.

{@macro flutter.material.SliderComponentShape.paint.textScaleFactor}

### paint

```dart
void paint(
  PaintingContext context,
  Offset center, {
  required Animation<double> activationAnimation,
  required Animation<double> enableAnimation,
  bool isDiscrete,
  bool isOnTop,
  required TextPainter labelPainter,
  double textScaleFactor,
  Size sizeWithOverflow,
  required RenderBox parentBox,
  required SliderThemeData sliderTheme,
  TextDirection textDirection,
  double value,
  Thumb thumb,
})
```

Paints the value indicator shape based on the state passed to it.

{@macro flutter.material.RangeSliderThumbShape.paint.context}

{@macro flutter.material.SliderComponentShape.paint.center}

{@macro flutter.material.RangeSliderThumbShape.paint.activationAnimation}

{@macro flutter.material.RangeSliderThumbShape.paint.enableAnimation}

{@macro flutter.material.RangeSliderThumbShape.getPreferredSize.isDiscrete}

The `isOnTop` argument is the top-most value indicator between the two value indicators, which is always the indicator for the most recently selected thumb. In the default case, this is used to paint a stroke around the top indicator for better visibility between the two indicators.

{@macro flutter.material.SliderComponentShape.paint.textScaleFactor}

{@macro flutter.material.SliderComponentShape.paint.sizeWithOverflow}

{@template flutter.material.RangeSliderValueIndicatorShape.paint.parentBox}
The `parentBox` argument is the [RenderBox] of the [RangeSlider]. Its attributes, such as size, can be used to assist in painting this shape.
{@endtemplate}

{@macro flutter.material.RangeSliderThumbShape.paint.sliderTheme}

The `textDirection` argument can be used to determine how any extra text or graphics, besides the text painted by the [labelPainter] should be positioned. The `labelPainter` argument already has the `textDirection` set.

The `value` argument is the current parametric value (from 0.0 to 1.0) of the slider.

{@macro flutter.material.RangeSliderThumbShape.paint.thumb}

