---
title: RangeSliderTrackShape
slug: RangeSliderTrackShape-class
---

Base class for [RangeSlider] track shapes.

The slider's thumbs move along the track. A discrete slider's tick marks are drawn after the track, but before the thumb, and are aligned with the track.

The [getPreferredRect] helps position the slider thumbs and tick marks relative to the track.

See also:

- [RoundedRectRangeSliderTrackShape] for the default [RangeSlider]'s track shape that paints a stadium-like track.
- [RangeSliderTickMarkShape], which can be used to create custom shapes for the [RangeSlider]'s tick marks.
- [RangeSliderThumbShape], which can be used to create custom shapes for the [RangeSlider]'s thumb.
- [RangeSliderValueIndicatorShape], which can be used to create custom shapes for the [RangeSlider]'s value indicator.
- [SliderComponentShape], which can be used to create custom shapes for the [Slider]'s thumb, overlay, and value indicator and the [RangeSlider]'s overlay.

## 构造函数

### new

```dart
const RangeSliderTrackShape()
```

This abstract const constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例属性

### isRounded

no setter
Whether the track shape is rounded. This is used to determine the correct position of the thumbs in relation to the track. Defaults to false.

## 实例方法

### getPreferredRect

```dart
Rect getPreferredRect({
  required RenderBox parentBox,
  Offset offset = Offset.zero,
  required SliderThemeData sliderTheme,
  bool isEnabled,
  bool isDiscrete,
})
```

Returns the preferred bounds of the shape.

It is used to provide horizontal boundaries for the position of the thumbs, and to help position the slider thumbs and tick marks relative to the track.

The `parentBox` argument can be used to help determine the preferredRect relative to attributes of the render box of the slider itself, such as size.

The `offset` argument is relative to the caller's bounding box. It can be used to convert gesture coordinates from global to slider-relative coordinates.

{@macro flutter.material.RangeSliderThumbShape.paint.sliderTheme}

{@macro flutter.material.RangeSliderThumbShape.getPreferredSize.isEnabled}

{@macro flutter.material.RangeSliderThumbShape.getPreferredSize.isDiscrete}

### paint

```dart
void paint(
  PaintingContext context,
  Offset offset, {
  required RenderBox parentBox,
  required SliderThemeData sliderTheme,
  required Animation<double> enableAnimation,
  required Offset startThumbCenter,
  required Offset endThumbCenter,
  bool isEnabled = false,
  bool isDiscrete = false,
  required TextDirection textDirection,
})
```

Paints the track shape based on the state passed to it.

{@macro flutter.material.SliderComponentShape.paint.context}

The `offset` argument is the offset of the origin of the `parentBox` to the origin of its `context` canvas. This shape must be painted relative to this offset. See [PaintingContextCallback].

{@macro flutter.material.RangeSliderValueIndicatorShape.paint.parentBox}

{@macro flutter.material.RangeSliderThumbShape.paint.sliderTheme}

{@macro flutter.material.RangeSliderThumbShape.paint.enableAnimation}

The `startThumbCenter` argument is the offset of the center of the start thumb relative to the origin of the [PaintingContext.canvas]. It can be used as one point that divides the track between inactive and active.

The `endThumbCenter` argument is the offset of the center of the end thumb relative to the origin of the [PaintingContext.canvas]. It can be used as one point that divides the track between inactive and active.

{@macro flutter.material.RangeSliderThumbShape.getPreferredSize.isEnabled}

{@macro flutter.material.RangeSliderThumbShape.getPreferredSize.isDiscrete}

The `textDirection` argument can be used to determine how the track segments are painted depending on whether they are on an active track segment or not.

{@macro flutter.material.RangeSliderTickMarkShape.paint.trackSegment}
