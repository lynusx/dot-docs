---
title: RoundedRectRangeSliderValueIndicatorShape
slug: RoundedRectRangeSliderValueIndicatorShape-class
---

The rounded rectangle shape of a [RangeSlider]'s value indicators.

If the [SliderThemeData.valueIndicatorColor] is null, then the shape uses the [ColorScheme.inverseSurface] color to draw the value indicator.

If the [SliderThemeData.valueIndicatorTextStyle] is null, then the indicator label text style defaults to [TextTheme.labelMedium] with the color set to [ColorScheme.onInverseSurface]. If the [ThemeData.useMaterial3] is set to false, then the indicator label text style defaults to [TextTheme.bodyLarge] with the color set to [ColorScheme.onInverseSurface].

If the [SliderThemeData.valueIndicatorStrokeColor] is provided, then the value indicator is drawn with a stroke border with the color provided.

If [ThemeData.useMaterial3] is true and [RangeSlider.year2023] is false, then the [RangeSlider] will use [RoundedRectRangeSliderValueIndicatorShape] as the default value indicators shape.

See also:

- [RangeSlider], which includes value indicators defined by this shape.
- [SliderTheme], which can be used to configure the range slider value indicators of all range sliders in a widget subtree.

## 构造函数

### new

```dart
const RoundedRectRangeSliderValueIndicatorShape()
```

Create range slider value indicators that resembles a rounded rectangle.

