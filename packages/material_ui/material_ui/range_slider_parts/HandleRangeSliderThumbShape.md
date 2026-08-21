---
title: HandleRangeSliderThumbShape
slug: HandleRangeSliderThumbShape-class
---

[RangeSlider] 滑块的条形形状。

当范围滑块启用时,滑块使用 [ColorScheme.primary] 颜色。当滑块禁用时,滑块使用不透明度为 0.38 的 [ColorScheme.onSurface] 颜色。

滑块被按下时,条形形状的宽度会缩小。

如果 [SliderThemeData.thumbSize] 为 null,滑块尺寸的宽度为 4 像素,高度为 44 像素。

如果 [ThemeData.useMaterial3] 为 true 且 [RangeSlider.year2023] 为 false,[RangeSlider] 将使用 [HandleRangeSliderThumbShape] 作为默认轨道形状。

另请参阅:

- [RangeSlider],其滑块由此形状定义。
- [SliderTheme],可用于配置组件子树中所有范围滑块的滑块形状。

## 构造函数

### new

```dart
const HandleRangeSliderThumbShape()
```

创建一个绘制条形的范围滑块滑块。
