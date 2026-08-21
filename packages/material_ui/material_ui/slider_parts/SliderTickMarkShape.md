---
title: SliderTickMarkShape
slug: SliderTickMarkShape-class
---

[Slider] 刻度标记形状的基类。

如果需要自定义滑块刻度标记形状，请创建此类的子类。

可以为 [SliderThemeData.tickMarkShape] 指定 [noTickMark] 来跳过刻度标记的绘制。

另请参阅：

- [RoundSliderTickMarkShape]，[Slider] 的默认刻度标记形状，绘制为一个实心圆。
- [SliderTrackShape]，可用于为 [Slider] 的轨道创建自定义形状。
- [SliderComponentShape]，可用于为 [Slider] 的滑块、光晕（overlay）和数值指示器，以及 [RangeSlider] 的光晕创建自定义形状。

## 构造函数

### new

```dart
const SliderTickMarkShape()
```

这个抽象的 const 构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

## 静态属性

### noTickMark

[SliderTickMarkShape] 的一个特殊实例，用于跳过刻度标记的绘制。

另请参阅：

- [SliderThemeData.tickMarkShape]，[Slider] 绘制刻度标记时使用的形状。

## 实例方法

### getPreferredSize

```dart
Size getPreferredSize({
  required SliderThemeData sliderTheme,
  required bool isEnabled,
})
```

返回该形状的首选尺寸。

用于帮助确定刻度标记在滑块内的位置。

{@macro material_ui.SliderComponentShape.paint.sliderTheme}

{@template material_ui.SliderTickMarkShape.getPreferredSize.isEnabled}
当 [Slider.onChanged] 为空时，`isEnabled` 参数为 false，否则为 true。为 true 时，滑块会响应输入。
{@endtemplate}

### paint

```dart
void paint(
  PaintingContext context,
  Offset center, {
  required RenderBox parentBox,
  required SliderThemeData sliderTheme,
  required Animation<double> enableAnimation,
  required Offset thumbCenter,
  required bool isEnabled,
  required TextDirection textDirection,
})
```

绘制滑块轨道。

{@macro material_ui.SliderComponentShape.paint.context}

{@macro material_ui.SliderComponentShape.paint.center}

{@macro material_ui.SliderComponentShape.paint.parentBox}

{@macro material_ui.SliderComponentShape.paint.sliderTheme}

{@macro material_ui.SliderComponentShape.paint.enableAnimation}

{@macro material_ui.SliderTickMarkShape.getPreferredSize.isEnabled}

`textDirection` 参数可用于确定刻度标记的绘制方式，具体取决于它们是否位于活动轨道段上。[Slider] 起始位置与滑块之间的轨道段是活动轨道段，滑块与 [Slider] 结束位置之间的轨道段是非活动轨道段。在从左到右（LTR）的文本方向下，[Slider] 的起始位置在左侧；在从右到左（RTL）的文本方向下，[Slider] 的起始位置在右侧。
