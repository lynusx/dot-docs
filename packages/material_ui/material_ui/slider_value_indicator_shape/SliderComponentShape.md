---
title: SliderComponentShape
slug: SliderComponentShape-class
---

滑块滑钮、滑钮 overlay 及值指示器形状的基类。

如果需要自定义形状，可创建此类的子类。

所有形状都绘制在同一个画布上，绘制顺序很重要：先绘制 overlay，再绘制值指示器，最后绘制滑钮。

可以通过为 [SliderThemeData.thumbShape] 指定 [noThumb] 来跳过滑钮的绘制。

可以通过为 [SliderThemeData.overlayShape] 指定 [noOverlay] 来跳过 overlay 的绘制。

另请参阅：

- [RoundSliderThumbShape]，[Slider] 默认的滑钮形状，绘制一个实心圆。
- [RoundSliderOverlayShape]，[Slider] 和 [RangeSlider] 默认的 overlay 形状，绘制一个透明圆。
- [PaddleSliderValueIndicatorShape]，[Slider] 默认的值指示器形状，绘制一个内含文本的自定义路径。

## 构造函数

### new

```dart
const SliderComponentShape()
```

此抽象 const 构造函数使子类能够提供 const 构造函数，从而可在 const 表达式中使用。

## 静态属性

### noOverlay

[SliderComponentShape] 的一个特殊实例，用于跳过 overlay 的绘制。

另请参阅：

- [SliderThemeData.overlayShape]，[Slider] 绘制 overlay 时所使用的形状。

### noThumb

[SliderComponentShape] 的一个特殊实例，用于跳过滑钮的绘制。

另请参阅：

- [SliderThemeData.thumbShape]，[Slider] 绘制滑钮时所使用的形状。

## 实例方法

### getPreferredSize

```dart
Size getPreferredSize(bool isEnabled, bool isDiscrete)
```

根据给定条件返回该形状的首选尺寸。

### paint

```dart
void paint(
  PaintingContext context,
  Offset center, {
  required Animation<double> activationAnimation,
  required Animation<double> enableAnimation,
  required bool isDiscrete,
  required TextPainter labelPainter,
  required RenderBox parentBox,
  required SliderThemeData sliderTheme,
  required TextDirection textDirection,
  required double value,
  required double textScaleFactor,
  required Size sizeWithOverflow,
})
```

绘制该形状，同时考虑传入的状态。

{@template material_ui.SliderComponentShape.paint.context}
`context` 参数与包含 [Slider] render box 的那个参数相同。
{@endtemplate}

{@template material_ui.SliderComponentShape.paint.center}
`center` 参数是该形状中心应绘制的位置偏移量，该偏移量相对于 [context] 画布的原点。
{@endtemplate}

`activationAnimation` 参数是一个在用户开始与滑块交互时触发的动画，当用户停止与滑块交互时会反向播放。

{@template material_ui.SliderComponentShape.paint.enableAnimation}
`enableAnimation` 参数是一个在 [Slider] 启用时触发的动画，当滑块被禁用时会反向播放。当 [Slider.onChanged] 不为 null 时，[Slider] 处于启用状态。可用它在滑块启用状态发生变化时，为该形状绘制过渡帧。
{@endtemplate}

{@template material_ui.SliderComponentShape.paint.isDiscrete}
如果 [Slider.divisions] 非空，则 `isDiscrete` 参数为 true。为 true 时，滑块会在轨道上方渲染刻度。
{@endtemplate}

如果 `labelPainter` 参数非空，则应在 `labelPainter` 上调用 [TextPainter.paint]，并传入标签应出现的位置。如果 `labelPainter` 参数为 null，则表示未向 [Slider] 提供标签。

{@template material_ui.SliderComponentShape.paint.parentBox}
`parentBox` 参数是 [Slider] 的 [RenderBox]，其尺寸等属性可用于辅助绘制该形状。
{@endtemplate}

{@template material_ui.SliderComponentShape.paint.sliderTheme}
`sliderTheme` 参数是分配给该形状所属 [Slider] 的主题。
{@endtemplate}

`textDirection` 参数可用于确定除 `labelPainter` 绘制的文本之外，其他任何额外文本或图形应如何定位。`labelPainter` 已经设置了 [textDirection]。

`value` 参数是滑块当前的参数化取值（0.0 到 1.0 之间）。

{@template material_ui.SliderComponentShape.paint.textScaleFactor}
`textScaleFactor` 参数可用于确定该组件应绘制得更大还是更小：大于 1 时绘制得更大，介于 0 和 1 之间时绘制得更小。它通常根据 [MediaQueryData.textScaler] 计算得出。
{@endtemplate}

{@template material_ui.SliderComponentShape.paint.sizeWithOverflow}
`sizeWithOverflow` 参数可用于确定超出常规滑块边界的组件绘制边界。它是一个盒子的尺寸，该盒子的中心与滑块边界对齐，值指示器必须绘制在这个盒子范围内。通常它会比滑块本身更大。
{@endtemplate}
