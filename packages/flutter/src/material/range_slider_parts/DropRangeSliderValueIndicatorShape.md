---
title: DropRangeSliderValueIndicatorShape
slug: DropRangeSliderValueIndicatorShape-class
---

The shape of a Material 3 [RangeSlider]'s value indicators.

If the [SliderThemeData.valueIndicatorColor] is null, then the shape uses the [ColorScheme.primary] color to draw the value indicator.

If the [SliderThemeData.valueIndicatorTextStyle] is null, then the indicator label text style defaults to [TextTheme.labelMedium] with the color set to [ColorScheme.onPrimary]. If the [ThemeData.useMaterial3] is set to false, then the indicator label text style defaults to [TextTheme.bodyLarge] with the color set to [ColorScheme.onInverseSurface].

If the [SliderThemeData.valueIndicatorStrokeColor] is provided, then the value indicator is drawn with a stroke border with the color provided.

See also:

- [RangeSlider], which includes value indicators defined by this shape.
- [SliderTheme], which can be used to configure the range slider value indicators of all range sliders in a widget subtree.

## 构造函数

### new

```dart
const DropRangeSliderValueIndicatorShape()
```

Create a range slider value indicator that resembles a drop shape.

