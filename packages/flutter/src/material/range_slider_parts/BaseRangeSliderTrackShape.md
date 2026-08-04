---
title: BaseRangeSliderTrackShape
slug: BaseRangeSliderTrackShape-mixin
---

Base range slider track shape that provides an implementation of [getPreferredRect] for default sizing.

The height is set from [SliderThemeData.trackHeight] and the width of the parent box less the larger of the widths of [SliderThemeData.rangeThumbShape] and [SliderThemeData.overlayShape].

See also:

- [RectangularRangeSliderTrackShape], which is a track shape with sharp rectangular edges

## 实例方法

### getPreferredRect

```dart
Rect getPreferredRect({
  required RenderBox parentBox,
  Offset offset = Offset.zero,
  required SliderThemeData sliderTheme,
  bool isEnabled = false,
  bool isDiscrete = false,
})
```

Returns a rect that represents the track bounds that fits within the [Slider].

The width is the width of the [RangeSlider], but padded by the max of the overlay and thumb radius. The height is defined by the  [SliderThemeData.trackHeight].

The [Rect] is centered both horizontally and vertically within the slider bounds.

