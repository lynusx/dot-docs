---
title: SliderTrackShape
slug: SliderTrackShape-class
---

滑块轨道形状的基类。

Slider 的滑块会沿着轨道移动。离散型 Slider 的刻度标记绘制在轨道之后、滑块之前，并与轨道对齐。

[getPreferredRect] 有助于确定滑块和刻度标记相对于轨道的位置。

另请参阅：

- [RoundedRectSliderTrackShape]，[Slider] 默认的轨道形状，绘制为体育场式轨道。
- [SliderTickMarkShape]，可用于为 [Slider] 的刻度标记创建自定义形状。
- [SliderComponentShape]，可用于为 [Slider] 的滑块、光晕（overlay）和数值指示器，以及 [RangeSlider] 的光晕创建自定义形状。

## 构造函数

### new

```dart
const SliderTrackShape()
```

这个抽象的 const 构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

## 实例属性

### isRounded

无设置器
轨道形状是否为圆角。

此属性用于确定滑块相对于轨道的正确位置。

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

用于为滑块的位置提供水平边界，并帮助确定滑块和刻度标记相对于轨道的位置。

`parentBox` 参数可用于根据 Slider 自身渲染盒的属性（例如尺寸）来帮助确定首选矩形（preferredRect）。

`offset` 参数相对于调用方的边界框。可用于将手势坐标从全局坐标转换为相对于 Slider 的坐标。

{@macro material_ui.SliderComponentShape.paint.sliderTheme}

{@macro material_ui.SliderTickMarkShape.getPreferredSize.isEnabled}

{@macro material_ui.SliderComponentShape.paint.isDiscrete}

### paint

```dart
void paint(
  PaintingContext context,
  Offset offset, {
  required RenderBox parentBox,
  required SliderThemeData sliderTheme,
  required Animation<double> enableAnimation,
  required Offset thumbCenter,
  Offset? secondaryOffset,
  bool isEnabled,
  bool isDiscrete,
  required TextDirection textDirection,
})
```

根据传入的状态绘制轨道形状。

{@macro material_ui.SliderComponentShape.paint.context}

`offset` 参数是 `parentBox` 原点相对于其 `context` 画布原点的偏移量。此形状必须相对于该偏移量进行绘制。参见 [PaintingContextCallback]。

{@macro material_ui.SliderComponentShape.paint.parentBox}

{@macro material_ui.SliderComponentShape.paint.sliderTheme}

{@macro material_ui.SliderComponentShape.paint.enableAnimation}

`thumbCenter` 参数是滑块中心相对于 [PaintingContext.canvas] 原点的偏移量。可将其用作把轨道分成两段的分割点。

`secondaryOffset` 参数是次要值相对于 [PaintingContext.canvas] 原点的偏移量。

如果非空，则轨道会被分成三段。

{@macro material_ui.SliderTickMarkShape.getPreferredSize.isEnabled}

{@macro material_ui.SliderComponentShape.paint.isDiscrete}

`textDirection` 参数可用于确定轨道段的绘制方式，具体取决于它们是否处于活动状态。

{@template material_ui.SliderTrackShape.paint.trackSegment}
[Slider] 起始位置与滑块之间的轨道段是活动轨道段，滑块与 [Slider] 结束位置之间的轨道段是非活动轨道段。在 [TextDirection.ltr] 下，[Slider] 的起始位置在左侧；在 [TextDirection.rtl] 下，[Slider] 的起始位置在右侧。
{@endtemplate}
