---
title: BaseRangeSliderTrackShape
slug: BaseRangeSliderTrackShape-mixin
---

范围滑块轨道形状的基类,提供了 [getPreferredRect] 的实现,用于默认尺寸计算。

高度由 [SliderThemeData.trackHeight] 设定,宽度为父盒宽度减去 [SliderThemeData.rangeThumbShape] 和 [SliderThemeData.overlayShape] 宽度中较大者。

另请参阅:

- [RectangularRangeSliderTrackShape],一种带有锐利矩形边缘的轨道形状

## 实例方法

### getPreferredRect

```dart
Rect getPreferredRect({
  required RenderBox parentBox,
  Offset offset = Offset.zero,
  required SliderThemeData sliderTheme,
  bool isEnabled = false,
  bool isDiscrete = false,
})
```

返回一个矩形,表示适配 [Slider] 的轨道边界。

宽度为 [RangeSlider] 的宽度,再减去悬浮层和滑块半径中较大者所占的内边距。高度由 [SliderThemeData.trackHeight] 定义。

该 [Rect] 在滑块边界内水平和垂直方向都居中。
