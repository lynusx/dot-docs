---
title: RoundedRectSliderValueIndicatorShape
slug: RoundedRectSliderValueIndicatorShape-class
---

[Slider] 数值指示器的圆角矩形形状。

如果 [SliderThemeData.valueIndicatorColor] 为空，则该形状使用 [ColorScheme.inverseSurface] 颜色绘制数值指示器。

如果 [SliderThemeData.valueIndicatorTextStyle] 为空，则指示器标签文本样式默认为 [TextTheme.labelMedium]，颜色设置为 [ColorScheme.onInverseSurface]。如果 [ThemeData.useMaterial3] 设置为 false，则指示器标签文本样式默认为 [TextTheme.bodyLarge]，颜色设置为 [ColorScheme.onInverseSurface]。

如果提供了 [SliderThemeData.valueIndicatorStrokeColor]，则数值指示器会以提供的颜色绘制描边边框。

这是 [Slider] 的默认数值指示器形状。如果 [ThemeData.useMaterial3] 为 false，则默认数值指示器形状为 [RectangularSliderValueIndicatorShape]。

另请参阅：

- [Slider]，包含由此形状定义的数值指示器。
- [SliderTheme]，可用于配置组件子树中所有滑块的数值指示器。

## 构造函数

### new

```dart
const RoundedRectSliderValueIndicatorShape()
```

创建一个形似圆角矩形的滑块数值指示器。
