---
title: RangeSliderTrackShape
slug: RangeSliderTrackShape-class
---

[RangeSlider] 轨道形状的基类。

滑块的滑块沿轨道移动。离散型滑块的刻度线绘制在轨道之后、滑块之前,并与轨道对齐。

[getPreferredRect] 有助于确定滑块和刻度线相对于轨道的位置。

另请参阅:

- [RoundedRectRangeSliderTrackShape],[RangeSlider] 默认的轨道形状,绘制类似体育场形状的轨道。
- [RangeSliderTickMarkShape],可用于为 [RangeSlider] 的刻度线创建自定义形状。
- [RangeSliderThumbShape],可用于为 [RangeSlider] 的滑块创建自定义形状。
- [RangeSliderValueIndicatorShape],可用于为 [RangeSlider] 的值指示器创建自定义形状。
- [SliderComponentShape],可用于为 [Slider] 的滑块、悬浮层和值指示器,以及 [RangeSlider] 的悬浮层创建自定义形状。

## 构造函数

### new

```dart
const RangeSliderTrackShape()
```

此抽象的 const 构造函数使子类能够提供 const 构造函数,以便在 const 表达式中使用。

## 实例属性

### isRounded

无 setter
该轨道形状是否为圆角。用于确定滑块相对于轨道的正确位置。默认为 false。

## 实例方法

### getPreferredRect

```dart
Rect getPreferredRect({
  required RenderBox parentBox,
  Offset offset = Offset.zero,
  required SliderThemeData sliderTheme,
  bool isEnabled,
  bool isDiscrete,
})
```

返回该形状的首选边界。

用于为滑块的位置提供水平边界,并帮助确定滑块和刻度线相对于轨道的位置。

`parentBox` 参数可用于根据滑块自身渲染盒的属性(例如尺寸)来帮助确定首选矩形(preferredRect)。

`offset` 参数是相对于调用方边界盒的偏移量。可用它将手势坐标从全局坐标转换为相对于滑块的坐标。

{@macro material_ui.RangeSliderThumbShape.paint.sliderTheme}

{@macro material_ui.RangeSliderThumbShape.getPreferredSize.isEnabled}

{@macro material_ui.RangeSliderThumbShape.getPreferredSize.isDiscrete}

### paint

```dart
void paint(
  PaintingContext context,
  Offset offset, {
  required RenderBox parentBox,
  required SliderThemeData sliderTheme,
  required Animation<double> enableAnimation,
  required Offset startThumbCenter,
  required Offset endThumbCenter,
  bool isEnabled = false,
  bool isDiscrete = false,
  required TextDirection textDirection,
})
```

根据传入的状态绘制轨道形状。

{@macro material_ui.SliderComponentShape.paint.context}

`offset` 参数是 `parentBox` 原点相对于其 `context` 画布原点的偏移量。此形状必须相对于此偏移量绘制。参见 [PaintingContextCallback]。

{@macro material_ui.RangeSliderValueIndicatorShape.paint.parentBox}

{@macro material_ui.RangeSliderThumbShape.paint.sliderTheme}

{@macro material_ui.RangeSliderThumbShape.paint.enableAnimation}

`startThumbCenter` 参数是起始滑块中心相对于 [PaintingContext.canvas] 原点的偏移量。可将其作为划分轨道未激活段和激活段的一个分界点。

`endThumbCenter` 参数是结束滑块中心相对于 [PaintingContext.canvas] 原点的偏移量。可将其作为划分轨道未激活段和激活段的一个分界点。

{@macro material_ui.RangeSliderThumbShape.getPreferredSize.isEnabled}

{@macro material_ui.RangeSliderThumbShape.getPreferredSize.isDiscrete}

`textDirection` 参数可用于确定轨道段在处于激活或非激活状态时应如何绘制。

{@macro material_ui.RangeSliderTickMarkShape.paint.trackSegment}
