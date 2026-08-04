---
title: RoundedRectSliderValueIndicatorShape
slug: RoundedRectSliderValueIndicatorShape-class
---

The rounded rectangle shape of a [Slider]'s value indicator.

If the [SliderThemeData.valueIndicatorColor] is null, then the shape uses the [ColorScheme.inverseSurface] color to draw the value indicator.

If the [SliderThemeData.valueIndicatorTextStyle] is null, then the indicator label text style defaults to [TextTheme.labelMedium] with the color set to [ColorScheme.onInverseSurface]. If the [ThemeData.useMaterial3] is set to false, then the indicator label text style defaults to [TextTheme.bodyLarge] with the color set to [ColorScheme.onInverseSurface].

If the [SliderThemeData.valueIndicatorStrokeColor] is provided, then the value indicator is drawn with a stroke border with the color provided.

This is the default value indicator shape for [Slider]. If [ThemeData.useMaterial3] is false, then the default value indicator shape is [RectangularSliderValueIndicatorShape].

See also:

- [Slider], which includes a value indicator defined by this shape.
- [SliderTheme], which can be used to configure the slider value indicator of all sliders in a widget subtree.

## 构造函数

### new

```dart
const RoundedRectSliderValueIndicatorShape()
```

Create a slider value indicator that resembles a rounded rectangle.

