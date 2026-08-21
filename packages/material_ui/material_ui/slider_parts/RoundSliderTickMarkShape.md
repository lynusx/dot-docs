---
title: RoundSliderTickMarkShape
slug: RoundSliderTickMarkShape-class
---

每个 [Slider] 刻度标记的默认形状。

只有当滑块为离散型时，才会显示刻度标记，可以通过将 [Slider.divisions] 设置为一个整数值来实现。

它会在轨道上居中绘制一个实心圆。颜色由 [Slider] 的启用状态和轨道的活动状态决定。这些颜色定义于：[SliderThemeData.activeTrackColor]、[SliderThemeData.inactiveTrackColor]、[SliderThemeData.disabledActiveTrackColor]、[SliderThemeData.disabledInactiveTrackColor]。

![一个包含 5 个分段的滑块组件，展示了圆形滑块刻度标记形状。](https://flutter.github.io/assets-for-api-docs/assets/material/rounded_slider_tick_mark_shape.png)

另请参阅：

- [Slider]，包含由此形状定义的刻度标记。
- [SliderTheme]，可用于配置组件子树中所有滑块的刻度标记形状。

## 构造函数

### new

```dart
const RoundSliderTickMarkShape({double? tickMarkRadius})
```

创建一个绘制为圆形的滑块刻度标记。

## 实例属性

### tickMarkRadius

圆形刻度标记的首选半径。

如果未提供，则使用 [SliderThemeData.trackHeight] 的 1/4。
