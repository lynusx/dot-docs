---
title: RoundRangeSliderThumbShape
slug: RoundRangeSliderThumbShape-class
---

[RangeSlider] 滑块的默认形状。

静止状态和按下状态都有阴影。

![一个由 5 个分区组成、展示圆形范围滑块滑块形状的滑块组件。](https://flutter.github.io/assets-for-api-docs/assets/material/round_range_slider_thumb_shape.png)

另请参阅:

- [RangeSlider],其滑块由此形状定义。
- [SliderTheme],可用于配置组件子树中所有范围滑块的滑块形状。

## 构造函数

### new

```dart
const RoundRangeSliderThumbShape({
  double enabledThumbRadius = 10.0,
  double? disabledThumbRadius,
  double elevation = 1.0,
  double pressedElevation = 6.0,
})
```

创建一个绘制圆形的滑块滑块。

## 实例属性

### disabledThumbRadius

滑块禁用时,圆形滑块形状的首选半径。

如果未提供 disabledRadius,则等于 [enabledThumbRadius]。

### elevation

静止时的高度会为未按下的滑块添加阴影。

默认值为 1。

### enabledThumbRadius

滑块启用时,圆形滑块形状的首选半径。

如果未提供该值,则使用 Material Design 默认值 10。

### pressedElevation

按下时的高度会为按下的滑块添加阴影。

默认值为 6。
