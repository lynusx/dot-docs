---
title: RangeSliderTickMarkShape
slug: RangeSliderTickMarkShape-class
---

[RangeSlider] 刻度线形状的基类。

这是 [SliderComponentShape] 的简化版本,在获取首选尺寸时会传入一个 [SliderThemeData]。

另请参阅:

- [RoundRangeSliderTickMarkShape],[RangeSlider] 默认的刻度线形状,绘制一个实心圆。
- [RangeSliderThumbShape],可用于为 [RangeSlider] 的滑块创建自定义形状。
- [RangeSliderTrackShape],可用于为 [RangeSlider] 的轨道创建自定义形状。
- [RangeSliderValueIndicatorShape],可用于为 [RangeSlider] 的值指示器创建自定义形状。
- [SliderComponentShape],可用于为 [Slider] 的滑块、悬浮层和值指示器,以及 [RangeSlider] 的悬浮层创建自定义形状。

## 构造函数

### new

```dart
const RangeSliderTickMarkShape()
```

此抽象的 const 构造函数使子类能够提供 const 构造函数,以便在 const 表达式中使用。

## 实例方法

### getPreferredSize

```dart
Size getPreferredSize({
  required SliderThemeData sliderTheme,
  bool isEnabled,
})
```

返回该形状的首选尺寸。

用于帮助确定刻度线在滑块中的位置。

{@macro material_ui.RangeSliderThumbShape.paint.sliderTheme}

{@macro material_ui.RangeSliderThumbShape.getPreferredSize.isEnabled}

### paint

```dart
void paint(
  PaintingContext context,
  Offset center, {
  required RenderBox parentBox,
  required SliderThemeData sliderTheme,
  required Animation<double> enableAnimation,
  required Offset startThumbCenter,
  required Offset endThumbCenter,
  bool isEnabled,
  required TextDirection textDirection,
})
```

绘制滑块轨道。

{@macro material_ui.RangeSliderThumbShape.paint.context}

{@macro material_ui.SliderComponentShape.paint.center}

{@macro material_ui.RangeSliderValueIndicatorShape.paint.parentBox}

{@macro material_ui.RangeSliderThumbShape.paint.sliderTheme}

{@macro material_ui.RangeSliderThumbShape.paint.enableAnimation}

{@macro material_ui.RangeSliderThumbShape.getPreferredSize.isEnabled}

`textDirection` 参数可用于确定刻度线在处于激活轨道段上或非激活轨道段上时应如何绘制。

{@template material_ui.RangeSliderTickMarkShape.paint.trackSegment}
两个滑块之间的轨道段是激活轨道段。滑块与滑块两端之间的轨道段是未激活轨道段。在 [TextDirection.ltr] 下,滑块的起始端在左侧;在 [TextDirection.rtl] 下,滑块的起始端在右侧。
{@endtemplate}
