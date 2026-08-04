---
title: RangeSliderThumbShape
slug: RangeSliderThumbShape-class
---

Base class for [RangeSlider] thumb shapes.

See also:

- [RoundRangeSliderThumbShape] for the default [RangeSlider]'s thumb shape that paints a solid circle.
- [RangeSliderTickMarkShape], which can be used to create custom shapes for the [RangeSlider]'s tick marks.
- [RangeSliderTrackShape], which can be used to create custom shapes for the [RangeSlider]'s track.
- [RangeSliderValueIndicatorShape], which can be used to create custom shapes for the [RangeSlider]'s value indicator.
- [SliderComponentShape], which can be used to create custom shapes for the [Slider]'s thumb, overlay, and value indicator and the [RangeSlider]'s overlay.

## 构造函数

### new

```dart
const RangeSliderThumbShape()
```

This abstract const constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例方法

### getPreferredSize

```dart
Size getPreferredSize(bool isEnabled, bool isDiscrete)
```

Returns the preferred size of the shape, based on the given conditions.

{@template flutter.material.RangeSliderThumbShape.getPreferredSize.isDiscrete}
The `isDiscrete` argument is true if [RangeSlider.divisions] is non-null. When true, the slider will render tick marks on top of the track.
{@endtemplate}

{@template flutter.material.RangeSliderThumbShape.getPreferredSize.isEnabled}
The `isEnabled` argument is false when [RangeSlider.onChanged] is null and true otherwise. When true, the slider will respond to input.
{@endtemplate}

### paint

```dart
void paint(
  PaintingContext context,
  Offset center, {
  required Animation<double> activationAnimation,
  required Animation<double> enableAnimation,
  bool isDiscrete,
  bool isEnabled,
  bool isOnTop,
  TextDirection textDirection,
  required SliderThemeData sliderTheme,
  Thumb thumb,
  bool isPressed,
})
```

Paints the thumb shape based on the state passed to it.

{@template flutter.material.RangeSliderThumbShape.paint.context}
The `context` argument represents the [RangeSlider]'s render box.
{@endtemplate}

{@macro flutter.material.SliderComponentShape.paint.center}

{@template flutter.material.RangeSliderThumbShape.paint.activationAnimation}
The `activationAnimation` argument is an animation triggered when the user begins to interact with the [RangeSlider]. It reverses when the user stops interacting with the slider.
{@endtemplate}

{@template flutter.material.RangeSliderThumbShape.paint.enableAnimation}
The `enableAnimation` argument is an animation triggered when the [RangeSlider] is enabled, and it reverses when the slider is disabled. The [RangeSlider] is enabled when [RangeSlider.onChanged] is not null. Use this to paint intermediate frames for this shape when the slider changes enabled state.
{@endtemplate}

{@macro flutter.material.RangeSliderThumbShape.getPreferredSize.isDiscrete}

{@macro flutter.material.RangeSliderThumbShape.getPreferredSize.isEnabled}

If the `isOnTop` argument is true, this thumb is painted on top of the other slider thumb because this thumb is the one that was most recently selected.

{@template flutter.material.RangeSliderThumbShape.paint.sliderTheme}
The `sliderTheme` argument is the theme assigned to the [RangeSlider] that this shape belongs to.
{@endtemplate}

The `textDirection` argument can be used to determine how the orientation of either slider thumb should be changed, such as drawing different shapes for the left and right thumb.

{@template flutter.material.RangeSliderThumbShape.paint.thumb}
The `thumb` argument is the specifier for which of the two thumbs this method should paint (start or end).
{@endtemplate}

The `isPressed` argument can be used to give the selected thumb additional selected or pressed state visual feedback, such as a larger shadow.

