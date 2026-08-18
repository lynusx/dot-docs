---
title: RoundRangeSliderTickMarkShape
slug: RoundRangeSliderTickMarkShape-class
---

The default shape of each [RangeSlider] tick mark.

Tick marks are only displayed if the slider is discrete, which can be done by setting the [RangeSlider.divisions] to an integer value.

It paints a solid circle, centered on the track. The color is determined by the [Slider]'s enabled state and track's active states. These colors are defined in: [SliderThemeData.activeTrackColor], [SliderThemeData.inactiveTrackColor], [SliderThemeData.disabledActiveTrackColor], [SliderThemeData.disabledInactiveTrackColor].

![A slider widget, consisting of 5 divisions and showing the round range slider tick mark shape.](https://flutter.github.io/assets-for-api-docs/assets/material/round_range_slider_tick_mark_shape.png)

See also:

- [RangeSlider], which includes tick marks defined by this shape.
- [SliderTheme], which can be used to configure the tick mark shape of all sliders in a widget subtree.

## 构造函数

### new

```dart
const RoundRangeSliderTickMarkShape({double? tickMarkRadius})
```

Create a range slider tick mark that draws a circle.

## 实例属性

### tickMarkRadius

The preferred radius of the round tick mark.

If it is not provided, then 1/4 of the [SliderThemeData.trackHeight] is used.
