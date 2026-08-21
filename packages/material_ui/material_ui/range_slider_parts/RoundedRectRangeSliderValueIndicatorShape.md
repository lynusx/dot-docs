---
title: RoundedRectRangeSliderValueIndicatorShape
slug: RoundedRectRangeSliderValueIndicatorShape-class
---

[RangeSlider] 值指示器的圆角矩形形状。

如果 [SliderThemeData.valueIndicatorColor] 为 null，则该形状会使用 [ColorScheme.inverseSurface] 颜色绘制值指示器。

如果 [SliderThemeData.valueIndicatorTextStyle] 为 null，则指示器标签文本样式默认使用 [TextTheme.labelMedium]，颜色设置为 [ColorScheme.onInverseSurface]。如果 [ThemeData.useMaterial3] 设置为 false，则指示器标签文本样式默认使用 [TextTheme.bodyLarge]，颜色设置为 [ColorScheme.onInverseSurface]。

如果提供了 [SliderThemeData.valueIndicatorStrokeColor]，则值指示器会使用所提供的颜色绘制描边边框。

如果 [ThemeData.useMaterial3] 为 true 且 [RangeSlider.year2023] 为 false，则 [RangeSlider] 会使用 [RoundedRectRangeSliderValueIndicatorShape] 作为默认的值指示器形状。

另请参阅：

- [RangeSlider]，其中包含此形状所定义的值指示器。
- [SliderTheme]，可用于配置组件子树中所有 range slider 的值指示器。

## 构造函数

### new

```dart
const RoundedRectRangeSliderValueIndicatorShape()
```

创建外观类似圆角矩形的 range slider 值指示器。
