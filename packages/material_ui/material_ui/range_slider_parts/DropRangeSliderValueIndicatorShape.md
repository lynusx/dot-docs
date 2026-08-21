---
title: DropRangeSliderValueIndicatorShape
slug: DropRangeSliderValueIndicatorShape-class
---

Material 3 风格 [RangeSlider] 值指示器的形状。

如果 [SliderThemeData.valueIndicatorColor] 为 null,该形状将使用 [ColorScheme.primary] 颜色绘制值指示器。

如果 [SliderThemeData.valueIndicatorTextStyle] 为 null,指示器标签的文本样式默认为 [TextTheme.labelMedium],颜色设为 [ColorScheme.onPrimary]。如果 [ThemeData.useMaterial3] 设为 false,指示器标签的文本样式默认为 [TextTheme.bodyLarge],颜色设为 [ColorScheme.onInverseSurface]。

如果提供了 [SliderThemeData.valueIndicatorStrokeColor],值指示器将使用该颜色绘制描边边框。

另请参阅:

- [RangeSlider],其值指示器由此形状定义。
- [SliderTheme],可用于配置组件子树中所有范围滑块的值指示器。

## 构造函数

### new

```dart
const DropRangeSliderValueIndicatorShape()
```

创建一个类似水滴形状的范围滑块值指示器。
