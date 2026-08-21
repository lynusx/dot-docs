---
title: BaseSliderTrackShape
slug: BaseSliderTrackShape-mixin
---

基础轨道形状，为默认尺寸提供了 [getPreferredRect] 的实现。

高度取自 [SliderThemeData.trackHeight]，宽度为父级容器的宽度减去 [SliderThemeData.thumbShape] 和 [SliderThemeData.overlayShape] 两者宽度中较大的一个。

另请参阅：

- [RectangularSliderTrackShape]，一种带有尖锐矩形边缘的轨道形状。
- [RoundedRectSliderTrackShape]，一种带有圆形体育场式边缘的轨道形状。

## 实例属性

### isRounded

无设置器
轨道形状是否为圆角。此属性用于确定滑块相对于轨道的正确位置。默认为 false。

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

返回一个矩形，表示适配 [Slider] 的轨道边界。

宽度为 [Slider] 或 [RangeSlider] 的宽度，但会以光晕（overlay）半径和滑块半径两者中较大的一个作为内边距。高度由 [SliderThemeData.trackHeight] 定义。

该 [Rect] 会在滑块边界内水平和垂直方向上都居中。
