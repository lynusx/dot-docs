---
title: RoundedRectSliderTrackShape
slug: RoundedRectSliderTrackShape-class
---

[Slider] 轨道的默认形状。

它会在 `parentBox` 中垂直居中绘制一个带圆角的实心彩色矩形。轨道矩形会延伸至 `parentBox` 的边界，但会以 [RoundSliderOverlayShape] 半径和 [RoundSliderThumbShape] 半径两者中较大的一个作为内边距。高度由 [SliderThemeData.trackHeight] 定义。颜色由 [Slider] 的启用状态和轨道段的活动状态决定，具体定义于：[SliderThemeData.activeTrackColor]、[SliderThemeData.inactiveTrackColor]、[SliderThemeData.disabledActiveTrackColor]、[SliderThemeData.disabledInactiveTrackColor]。

{@macro material_ui.SliderTrackShape.paint.trackSegment}

![一个包含 5 个分段的滑块组件，展示了圆角矩形滑块轨道形状。](https://flutter.github.io/assets-for-api-docs/assets/material/rounded_rect_slider_track_shape.png)

另请参阅：

- [Slider]，用于显示此形状的组件。
- [SliderThemeData]，设置此类的实例以告知滑块其轨道的视觉细节。
- [SliderTrackShape]，可用于为 [Slider] 的轨道创建自定义形状。
- [RectangularSliderTrackShape]，一种边缘为直角的类似轨道。

## 构造函数

### new

```dart
const RoundedRectSliderTrackShape()
```

创建一个绘制两个带圆形外边缘矩形的滑块轨道。
