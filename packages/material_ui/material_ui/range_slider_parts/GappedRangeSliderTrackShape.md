---
title: GappedRangeSliderTrackShape
slug: GappedRangeSliderTrackShape-class
---

[GappedRangeSliderTrackShape] 由激活轨道和未激活轨道组成。激活轨道使用 [SliderThemeData.activeTrackColor],未激活轨道使用 [SliderThemeData.inactiveTrackColor]。

该轨道形状的外侧边角使用圆角,内侧边角使用 2 像素的圆角半径。

激活轨道与未激活轨道之间存在大小为 [SliderThemeData.trackGap] 的间隙。如果 [SliderThemeData.thumbShape] 为 [HandleRangeSliderThumbShape] 且滑块被按下,滑块的宽度会缩小;因此 [GappedRangeSliderTrackShape] 中的轨道间隙大小也会随之缩小。

如果 [SliderThemeData.trackGap] 为 null,轨道间隙大小默认为 6 像素。

如果 [ThemeData.useMaterial3] 为 true 且 [RangeSlider.year2023] 为 false,[RangeSlider] 将使用 [GappedRangeSliderTrackShape] 作为默认轨道形状。

另请参阅:

- [RangeSlider],其轨道由此形状定义。
- [SliderTheme],可用于配置组件子树中所有范围滑块的轨道形状。

## 构造函数

### new

```dart
const GappedRangeSliderTrackShape()
```

创建一个绘制 3 个带圆角外边缘矩形的范围滑块轨道。
