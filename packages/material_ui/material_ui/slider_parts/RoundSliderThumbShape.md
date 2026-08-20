---
title: RoundSliderThumbShape
slug: RoundSliderThumbShape-class
---

The default shape of a [Slider]'s thumb.

There is a shadow for the resting, pressed, hovered, and focused state.

![A slider widget, consisting of 5 divisions and showing the round slider thumb shape.](https://flutter.github.io/assets-for-api-docs/assets/material/round_slider_thumb_shape.png)

See also:

- [Slider], which includes a thumb defined by this shape.
- [SliderTheme], which can be used to configure the thumb shape of all sliders in a widget subtree.

## 构造函数

### new

```dart
const RoundSliderThumbShape({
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

If no disabledRadius is provided, then it is equal to the [enabledThumbRadius]

### elevation

The resting elevation adds shadow to the unpressed thumb.

The default is 1.

Use 0 for no shadow. The higher the value, the larger the shadow. For example, a value of 12 will create a very large shadow.

### enabledThumbRadius

The preferred radius of the round thumb shape when the slider is enabled.

If it is not provided, then the Material Design default of 10 is used.

### pressedElevation

The pressed elevation adds shadow to the pressed thumb.

The default is 6.

Use 0 for no shadow. The higher the value, the larger the shadow. For example, a value of 12 will create a very large shadow.
