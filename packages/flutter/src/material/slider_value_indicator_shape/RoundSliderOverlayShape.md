---
title: RoundSliderOverlayShape
slug: RoundSliderOverlayShape-class
---

The default shape of a [Slider]'s thumb overlay.

The shape of the overlay is a circle with the same center as the thumb, but with a larger radius. It animates to full size when the thumb is pressed, and animates back down to size 0 when it is released. It is painted behind the thumb, and is expected to extend beyond the bounds of the thumb so that it is visible.

The overlay color is defined by [SliderThemeData.overlayColor].

See also:

- [Slider], which includes an overlay defined by this shape.
- [SliderTheme], which can be used to configure the overlay shape of all sliders in a widget subtree.

## 构造函数

### new

```dart
const RoundSliderOverlayShape({double overlayRadius = 24.0})
```

Create a slider thumb overlay that draws a circle.

## 实例属性

### overlayRadius
The preferred radius of the round thumb shape when enabled.

If it is not provided, then half of the [SliderThemeData.trackHeight] is used.

