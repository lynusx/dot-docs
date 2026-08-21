---
title: GappedSliderTrackShape
slug: GappedSliderTrackShape-class
---

[Slider] 轨道的带间隙形状。

[GappedSliderTrackShape] 由活动轨道和非活动轨道组成。活动轨道使用 [SliderThemeData.activeTrackColor]，非活动轨道使用 [SliderThemeData.inactiveTrackColor]。

该轨道形状的外侧圆角使用圆形圆角半径，内侧圆角的圆角半径为 2 像素。

活动轨道与非活动轨道之间存在一个大小为 [SliderThemeData.trackGap] 的间隙。如果 [SliderThemeData.thumbShape] 为 [HandleThumbShape] 且滑块被按下，滑块的宽度会缩小；因此，[GappedSliderTrackShape] 中的轨道间隙大小也会随之缩小。

如果 [SliderThemeData.trackGap] 为空，则轨道间隙大小默认为 6 像素。

这是 [Slider] 的默认轨道形状。如果 [ThemeData.useMaterial3] 为 false，则默认轨道形状为 [RoundedRectSliderTrackShape]。

另请参阅：

- [Slider]，包含由此形状定义的光晕（overlay）。
- [SliderTheme]，可用于配置组件子树中所有滑块的光晕形状。

## 构造函数

### new

```dart
const GappedSliderTrackShape()
```

创建一个绘制两个带圆形外边缘矩形的滑块轨道。
