---
title: RoundedRectSliderTrackShape
slug: RoundedRectSliderTrackShape-class
---

The default shape of a [Slider]'s track.

It paints a solid colored rectangle with rounded edges, vertically centered in the `parentBox`. The track rectangle extends to the bounds of the `parentBox`, but is padded by the larger of [RoundSliderOverlayShape]'s radius and [RoundSliderThumbShape]'s radius. The height is defined by the [SliderThemeData.trackHeight]. The color is determined by the [Slider]'s enabled state and the track segment's active state which are defined by: [SliderThemeData.activeTrackColor], [SliderThemeData.inactiveTrackColor], [SliderThemeData.disabledActiveTrackColor], [SliderThemeData.disabledInactiveTrackColor].

{@macro flutter.material.SliderTrackShape.paint.trackSegment}

![A slider widget, consisting of 5 divisions and showing the rounded rect slider track shape.](https://flutter.github.io/assets-for-api-docs/assets/material/rounded_rect_slider_track_shape.png)

See also:

- [Slider], for the component that is meant to display this shape.
- [SliderThemeData], where an instance of this class is set to inform the slider of the visual details of the its track.
- [SliderTrackShape], which can be used to create custom shapes for the [Slider]'s track.
- [RectangularSliderTrackShape], for a similar track with sharp edges.

## 构造函数

### new

```dart
const RoundedRectSliderTrackShape()
```

Create a slider track that draws two rectangles with rounded outer edges.

