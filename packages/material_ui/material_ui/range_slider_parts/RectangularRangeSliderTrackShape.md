---
title: RectangularRangeSliderTrackShape
slug: RectangularRangeSliderTrackShape-class
---

一种简单矩形样式的 [RangeSlider] 轨道。

它会绘制一个纯色矩形,在 `parentBox` 中垂直居中。轨道矩形延伸至 `parentBox` 的边界,但会按 [RoundSliderOverlayShape] 的半径进行内边距填充。高度由 [SliderThemeData.trackHeight] 定义。颜色由 [Slider] 的启用状态以及轨道段的激活状态决定,分别对应: [SliderThemeData.activeTrackColor]、[SliderThemeData.inactiveTrackColor]、[SliderThemeData.disabledActiveTrackColor]、[SliderThemeData.disabledInactiveTrackColor]。

{@macro material_ui.RangeSliderTickMarkShape.paint.trackSegment}

![一个由 5 个分区组成、展示矩形范围滑块轨道形状的范围滑块组件。](https://flutter.github.io/assets-for-api-docs/assets/material/rectangular_range_slider_track_shape.png)

另请参阅:

- [RangeSlider],用于展示此形状的组件。
- [SliderThemeData],该类的实例用于告知滑块其轨道的视觉细节。
- [RangeSliderTrackShape],可用于为 [RangeSlider] 的轨道创建自定义形状。
- [RoundedRectRangeSliderTrackShape],一种带圆角边缘的类似轨道。

## 构造函数

### new

```dart
const RectangularRangeSliderTrackShape()
```

创建一个带矩形外边缘的滑块轨道。

中间的轨道段是选中的范围,处于激活状态,两侧的轨道段处于未激活状态。
