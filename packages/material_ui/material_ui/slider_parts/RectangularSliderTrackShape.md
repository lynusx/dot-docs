---
title: RectangularSliderTrackShape
slug: RectangularSliderTrackShape-class
---

一种简单矩形形状的 [Slider] 轨道。

它会在 `parentBox` 中垂直居中绘制一个实心彩色矩形。轨道矩形会延伸至 `parentBox` 的边界，但会以 [RoundSliderOverlayShape] 的半径作为内边距。高度由 [SliderThemeData.trackHeight] 定义。颜色由 [Slider] 的启用状态和轨道段的活动状态决定，具体定义于：[SliderThemeData.activeTrackColor]、[SliderThemeData.inactiveTrackColor]、[SliderThemeData.disabledActiveTrackColor]、[SliderThemeData.disabledInactiveTrackColor]。

{@macro material_ui.SliderTrackShape.paint.trackSegment}

![一个包含 5 个分段的滑块组件，展示了矩形滑块轨道形状。](https://flutter.github.io/assets-for-api-docs/assets/material/rectangular_slider_track_shape.png)

另请参阅：

- [Slider]，用于显示此形状的组件。
- [SliderThemeData]，设置此类的实例以告知滑块其轨道的视觉细节。
- [SliderTrackShape]，可用于为 [Slider] 的轨道创建自定义形状。
- [RoundedRectSliderTrackShape]，一种边缘为圆角的类似轨道。

## 构造函数

### new

```dart
const RectangularSliderTrackShape()
```

创建一个绘制两个矩形的滑块轨道。
