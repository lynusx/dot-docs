---
title: GappedSliderTrackShape
slug: GappedSliderTrackShape-class
---

The gapped shape of a [Slider]'s track.

The [GappedSliderTrackShape] consists of active and inactive tracks. The active track uses the [SliderThemeData.activeTrackColor] and the inactive track uses the [SliderThemeData.inactiveTrackColor].

The track shape uses circular corner radius for the edge corners and a corner radius of 2 pixels for the inside corners.

Between the active and inactive tracks there is a gap of size [SliderThemeData.trackGap]. If the [SliderThemeData.thumbShape] is [HandleThumbShape] and the thumb is pressed, the thumb's width is reduced; as a result, the track gap size in [GappedSliderTrackShape] is also reduced.

If [SliderThemeData.trackGap] is null, then the track gap size defaults to 6 pixels.

This is the default track shape for [Slider]. If [ThemeData.useMaterial3] is false, then the default track shape is [RoundedRectSliderTrackShape].

See also:

- [Slider], which includes an overlay defined by this shape.
- [SliderTheme], which can be used to configure the overlay shape of all sliders in a widget subtree.

## 构造函数

### new

```dart
const GappedSliderTrackShape()
```

Create a slider track that draws two rectangles with rounded outer edges.

