---
title: SliderTickMarkShape
slug: SliderTickMarkShape-class
---

Base class for [Slider] tick mark shapes.

Create a subclass of this if you would like a custom slider tick mark shape.

The tick mark painting can be skipped by specifying [noTickMark] for [SliderThemeData.tickMarkShape].

See also:

- [RoundSliderTickMarkShape], which is the default [Slider]'s tick mark shape that paints a solid circle.
- [SliderTrackShape], which can be used to create custom shapes for the [Slider]'s track.
- [SliderComponentShape], which can be used to create custom shapes for the [Slider]'s thumb, overlay, and value indicator and the [RangeSlider]'s overlay.

## 构造函数

### new

```dart
const SliderTickMarkShape()
```

This abstract const constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 静态属性

### noTickMark

Special instance of [SliderTickMarkShape] to skip the tick mark painting.

See also:

- [SliderThemeData.tickMarkShape], which is the shape that the [Slider] uses when painting tick marks.

## 实例方法

### getPreferredSize

```dart
Size getPreferredSize({
  required SliderThemeData sliderTheme,
  required bool isEnabled,
})
```

Returns the preferred size of the shape.

It is used to help position the tick marks within the slider.

{@macro material_ui.SliderComponentShape.paint.sliderTheme}

{@template material_ui.SliderTickMarkShape.getPreferredSize.isEnabled}
The `isEnabled` argument is false when [Slider.onChanged] is null and true otherwise. When true, the slider will respond to input.
{@endtemplate}

### paint

```dart
void paint(
  PaintingContext context,
  Offset center, {
  required RenderBox parentBox,
  required SliderThemeData sliderTheme,
  required Animation<double> enableAnimation,
  required Offset thumbCenter,
  required bool isEnabled,
  required TextDirection textDirection,
})
```

Paints the slider track.

{@macro material_ui.SliderComponentShape.paint.context}

{@macro material_ui.SliderComponentShape.paint.center}

{@macro material_ui.SliderComponentShape.paint.parentBox}

{@macro material_ui.SliderComponentShape.paint.sliderTheme}

{@macro material_ui.SliderComponentShape.paint.enableAnimation}

{@macro material_ui.SliderTickMarkShape.getPreferredSize.isEnabled}

The `textDirection` argument can be used to determine how the tick marks are painting depending on whether they are on an active track segment or not. The track segment between the start of the slider and the thumb is the active track segment. The track segment between the thumb and the end of the slider is the inactive track segment. In LTR text direction, the start of the slider is on the left, and in RTL text direction, the start of the slider is on the right.
