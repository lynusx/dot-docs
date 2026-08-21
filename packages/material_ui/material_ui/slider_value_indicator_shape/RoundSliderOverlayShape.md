---
title: RoundSliderOverlayShape
slug: RoundSliderOverlayShape-class
---

[Slider] 滑钮 overlay 的默认形状。

该 overlay 的形状是一个与滑钮同心、但半径更大的圆形。当滑钮被按下时，它会通过动画放大到完整尺寸；释放时则会通过动画缩小回尺寸 0。它绘制在滑钮的下方，并预期会超出滑钮的边界，以便能够被看见。

该 overlay 的颜色由 [SliderThemeData.overlayColor] 定义。

另请参阅：

- [Slider]，其中包含此形状所定义的 overlay。
- [SliderTheme]，可用于配置组件子树中所有滑块的 overlay 形状。

## 构造函数

### new

```dart
const RoundSliderOverlayShape({double overlayRadius = 24.0})
```

创建一个绘制圆形的滑块滑钮 overlay。

## 实例属性

### overlayRadius

启用时圆形滑钮形状的首选半径。

如果未提供，则使用 [SliderThemeData.trackHeight] 的一半。
