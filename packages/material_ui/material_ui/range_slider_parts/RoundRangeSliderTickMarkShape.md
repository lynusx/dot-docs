---
title: RoundRangeSliderTickMarkShape
slug: RoundRangeSliderTickMarkShape-class
---

每个 [RangeSlider] 刻度线的默认形状。

只有当滑块为离散型时才会显示刻度线,可通过将 [RangeSlider.divisions] 设为一个整数值来实现。

它会绘制一个实心圆,以轨道为中心。颜色由 [Slider] 的启用状态和轨道的激活状态决定。这些颜色定义在: [SliderThemeData.activeTrackColor]、[SliderThemeData.inactiveTrackColor]、[SliderThemeData.disabledActiveTrackColor]、[SliderThemeData.disabledInactiveTrackColor]。

![一个由 5 个分区组成、展示圆形范围滑块刻度线形状的滑块组件。](https://flutter.github.io/assets-for-api-docs/assets/material/round_range_slider_tick_mark_shape.png)

另请参阅:

- [RangeSlider],其刻度线由此形状定义。
- [SliderTheme],可用于配置组件子树中所有滑块的刻度线形状。

## 构造函数

### new

```dart
const RoundRangeSliderTickMarkShape({double? tickMarkRadius})
```

创建一个绘制圆形的范围滑块刻度线。

## 实例属性

### tickMarkRadius

圆形刻度线的首选半径。

如果未提供该值,则使用 [SliderThemeData.trackHeight] 的 1/4。
