---
title: RoundRangeSliderThumbShape
slug: RoundRangeSliderThumbShape-class
---

The default shape of a [RangeSlider]'s thumbs.

There is a shadow for the resting and pressed state.

![A slider widget, consisting of 5 divisions and showing the round range slider thumb shape.](https://flutter.github.io/assets-for-api-docs/assets/material/round_range_slider_thumb_shape.png)

See also:

- [RangeSlider], which includes thumbs defined by this shape.
- [SliderTheme], which can be used to configure the thumb shapes of all range sliders in a widget subtree.

## 构造函数

### new

```dart
const RoundRangeSliderThumbShape({
  double enabledThumbRadius = 10.0,
  double? disabledThumbRadius,
  double elevation = 1.0,
  double pressedElevation = 6.0,
})
```

Create a slider thumb that draws a circle.

## 实例属性

### disabledThumbRadius

The preferred radius of the round thumb shape when the slider is disabled.

If no disabledRadius is provided, then it is equal to the [enabledThumbRadius].

### elevation

The resting elevation adds shadow to the unpressed thumb.

The default is 1.

### enabledThumbRadius

The preferred radius of the round thumb shape when the slider is enabled.

If it is not provided, then the Material Design default of 10 is used.

### pressedElevation

The pressed elevation adds shadow to the pressed thumb.

The default is 6.
