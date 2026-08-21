---
title: RangeSliderThumbShape
slug: RangeSliderThumbShape-class
---

[RangeSlider] 滑块形状的基类。

另请参阅:

- [RoundRangeSliderThumbShape],[RangeSlider] 默认的滑块形状,绘制一个实心圆。
- [RangeSliderTickMarkShape],可用于为 [RangeSlider] 的刻度线创建自定义形状。
- [RangeSliderTrackShape],可用于为 [RangeSlider] 的轨道创建自定义形状。
- [RangeSliderValueIndicatorShape],可用于为 [RangeSlider] 的值指示器创建自定义形状。
- [SliderComponentShape],可用于为 [Slider] 的滑块、悬浮层和值指示器,以及 [RangeSlider] 的悬浮层创建自定义形状。

## 构造函数

### new

```dart
const RangeSliderThumbShape()
```

此抽象的 const 构造函数使子类能够提供 const 构造函数,以便在 const 表达式中使用。

## 实例方法

### getPreferredSize

```dart
Size getPreferredSize(bool isEnabled, bool isDiscrete)
```

根据给定的条件,返回该形状的首选尺寸。

{@template material_ui.RangeSliderThumbShape.getPreferredSize.isDiscrete}
当 [RangeSlider.divisions] 非 null 时,`isDiscrete` 参数为 true。为 true 时,滑块会在轨道上方渲染刻度线。
{@endtemplate}

{@template material_ui.RangeSliderThumbShape.getPreferredSize.isEnabled}
当 [RangeSlider.onChanged] 为 null 时,`isEnabled` 参数为 false,否则为 true。为 true 时,滑块会响应输入。
{@endtemplate}

### paint

```dart
void paint(
  PaintingContext context,
  Offset center, {
  required Animation<double> activationAnimation,
  required Animation<double> enableAnimation,
  bool isDiscrete,
  bool isEnabled,
  bool isOnTop,
  TextDirection textDirection,
  required SliderThemeData sliderTheme,
  Thumb thumb,
  bool isPressed,
})
```

根据传入的状态绘制滑块形状。

{@template material_ui.RangeSliderThumbShape.paint.context}
`context` 参数表示 [RangeSlider] 的渲染盒。
{@endtemplate}

{@macro material_ui.SliderComponentShape.paint.center}

{@template material_ui.RangeSliderThumbShape.paint.activationAnimation}
`activationAnimation` 参数是一个在用户开始与 [RangeSlider] 交互时触发的动画。当用户停止与滑块交互时,该动画会反向播放。
{@endtemplate}

{@template material_ui.RangeSliderThumbShape.paint.enableAnimation}
`enableAnimation` 参数是一个在 [RangeSlider] 启用时触发的动画,在滑块禁用时反向播放。当 [RangeSlider.onChanged] 非 null 时,[RangeSlider] 处于启用状态。可用此动画在滑块启用状态发生变化时为该形状绘制中间帧。
{@endtemplate}

{@macro material_ui.RangeSliderThumbShape.getPreferredSize.isDiscrete}

{@macro material_ui.RangeSliderThumbShape.getPreferredSize.isEnabled}

如果 `isOnTop` 参数为 true,表示该滑块是最近被选中的滑块,因此会绘制在另一个滑块之上。

{@template material_ui.RangeSliderThumbShape.paint.sliderTheme}
`sliderTheme` 参数是分配给此形状所属 [RangeSlider] 的主题。
{@endtemplate}

`textDirection` 参数可用于确定应如何改变两个滑块的朝向,例如为左右滑块绘制不同的形状。

{@template material_ui.RangeSliderThumbShape.paint.thumb}
`thumb` 参数用于指定此方法应绘制两个滑块中的哪一个(起始或结束)。
{@endtemplate}

`isPressed` 参数可用于为选中的滑块提供额外的选中或按下状态视觉反馈,例如更大的阴影。
