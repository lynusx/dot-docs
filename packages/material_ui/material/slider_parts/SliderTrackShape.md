---
title: SliderTrackShape
slug: SliderTrackShape-class
---

Base class for slider track shapes.

The slider's thumb moves along the track. A discrete slider's tick marks are drawn after the track, but before the thumb, and are aligned with the track.

The [getPreferredRect] helps position the slider thumb and tick marks relative to the track.

See also:

- [RoundedRectSliderTrackShape] for the default [Slider]'s track shape that paints a stadium-like track.
- [SliderTickMarkShape], which can be used to create custom shapes for the [Slider]'s tick marks.
- [SliderComponentShape], which can be used to create custom shapes for the [Slider]'s thumb, overlay, and value indicator and the [RangeSlider]'s overlay.

## 构造函数

### new

```dart
const SliderTrackShape()
```

This abstract const constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例属性

### isRounded

no setter
Whether the track shape is rounded.

This is used to determine the correct position of the thumb in relation to the track.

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

It is used to provide horizontal boundaries for the thumb's position, and to help position the slider thumb and tick marks relative to the track.

The `parentBox` argument can be used to help determine the preferredRect relative to attributes of the render box of the slider itself, such as size.

The `offset` argument is relative to the caller's bounding box. It can be used to convert gesture coordinates from global to slider-relative coordinates.

{@macro flutter.material.SliderComponentShape.paint.sliderTheme}

{@macro flutter.material.SliderTickMarkShape.getPreferredSize.isEnabled}

{@macro flutter.material.SliderComponentShape.paint.isDiscrete}

### paint

```dart
void paint(
  PaintingContext context,
  Offset offset, {
  required RenderBox parentBox,
  required SliderThemeData sliderTheme,
  required Animation<double> enableAnimation,
  required Offset thumbCenter,
  Offset? secondaryOffset,
  bool isEnabled,
  bool isDiscrete,
  required TextDirection textDirection,
})
```

Paints the track shape based on the state passed to it.

{@macro flutter.material.SliderComponentShape.paint.context}

The `offset` argument the offset of the origin of the `parentBox` to the origin of its `context` canvas. This shape must be painted relative to this offset. See [PaintingContextCallback].

{@macro flutter.material.SliderComponentShape.paint.parentBox}

{@macro flutter.material.SliderComponentShape.paint.sliderTheme}

{@macro flutter.material.SliderComponentShape.paint.enableAnimation}

The `thumbCenter` argument is the offset of the center of the thumb relative to the origin of the [PaintingContext.canvas]. It can be used as the point that divides the track into 2 segments.

The `secondaryOffset` argument is the offset of the secondary value relative to the origin of the [PaintingContext.canvas].

If not null, the track is divided into 3 segments.

{@macro flutter.material.SliderTickMarkShape.getPreferredSize.isEnabled}

{@macro flutter.material.SliderComponentShape.paint.isDiscrete}

The `textDirection` argument can be used to determine how the track segments are painted depending on whether they are active or not.

{@template flutter.material.SliderTrackShape.paint.trackSegment}
The track segment between the start of the slider and the thumb is the active track segment. The track segment between the thumb and the end of the slider is the inactive track segment. In [TextDirection.ltr], the start of the slider is on the left, and in [TextDirection.rtl], the start of the slider is on the right.
{@endtemplate}
