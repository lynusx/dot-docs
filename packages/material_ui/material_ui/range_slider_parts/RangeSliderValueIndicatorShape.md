---
title: RangeSliderValueIndicatorShape
slug: RangeSliderValueIndicatorShape-class
---

[RangeSlider] 值指示器形状的基类。

另请参阅:

- [PaddleRangeSliderValueIndicatorShape],[RangeSlider] 默认的值指示器形状,绘制一个带文字的自定义路径。
- [RangeSliderTickMarkShape],可用于为 [RangeSlider] 的刻度线创建自定义形状。
- [RangeSliderThumbShape],可用于为 [RangeSlider] 的滑块创建自定义形状。
- [RangeSliderTrackShape],可用于为 [RangeSlider] 的轨道创建自定义形状。
- [SliderComponentShape],可用于为 [Slider] 的滑块、悬浮层和值指示器,以及 [RangeSlider] 的悬浮层创建自定义形状。

## 构造函数

### new

```dart
const RangeSliderValueIndicatorShape()
```

此抽象的 const 构造函数使子类能够提供 const 构造函数,以便在 const 表达式中使用。

## 实例方法

### getHorizontalShift

```dart
double getHorizontalShift({
  RenderBox? parentBox,
  Offset? center,
  TextPainter? labelPainter,
  Animation<double>? activationAnimation,
  double? textScaleFactor,
  Size? sizeWithOverflow,
})
```

确定使该形状保持在屏幕内的最佳偏移量。

当值指示器的中心需要相对于滑块的垂直中心发生偏移时,应重写此方法。

### getPreferredSize

```dart
Size getPreferredSize(
  bool isEnabled,
  bool isDiscrete, {
  required TextPainter labelPainter,
  required double textScaleFactor,
})
```

根据给定的条件,返回该形状的首选尺寸。

{@macro material_ui.RangeSliderThumbShape.getPreferredSize.isEnabled}

{@macro material_ui.RangeSliderThumbShape.getPreferredSize.isDiscrete}

`labelPainter` 参数用于帮助确定该形状的宽度。由于它派生自一个格式化字符串,因此宽度是可变的。

{@macro material_ui.SliderComponentShape.paint.textScaleFactor}

### paint

```dart
void paint(
  PaintingContext context,
  Offset center, {
  required Animation<double> activationAnimation,
  required Animation<double> enableAnimation,
  bool isDiscrete,
  bool isOnTop,
  required TextPainter labelPainter,
  double textScaleFactor,
  Size sizeWithOverflow,
  required RenderBox parentBox,
  required SliderThemeData sliderTheme,
  TextDirection textDirection,
  double value,
  Thumb thumb,
})
```

根据传入的状态绘制值指示器形状。

{@macro material_ui.RangeSliderThumbShape.paint.context}

{@macro material_ui.SliderComponentShape.paint.center}

{@macro material_ui.RangeSliderThumbShape.paint.activationAnimation}

{@macro material_ui.RangeSliderThumbShape.paint.enableAnimation}

{@macro material_ui.RangeSliderThumbShape.getPreferredSize.isDiscrete}

`isOnTop` 参数表示两个值指示器中位于最上层的那个,始终对应最近被选中的滑块的指示器。在默认情况下,该参数用于为最上层的指示器绘制描边,以提升两个指示器之间的可辨识度。

{@macro material_ui.SliderComponentShape.paint.textScaleFactor}

{@macro material_ui.SliderComponentShape.paint.sizeWithOverflow}

{@template material_ui.RangeSliderValueIndicatorShape.paint.parentBox}
`parentBox` 参数是 [RangeSlider] 的 [RenderBox]。其属性(例如尺寸)可用于辅助绘制此形状。
{@endtemplate}

{@macro material_ui.RangeSliderThumbShape.paint.sliderTheme}

`textDirection` 参数可用于确定除 `labelPainter` 绘制的文本之外的其他文字或图形应如何定位。`labelPainter` 参数已经设置了 `textDirection`。

`value` 参数是滑块当前的参数化值(范围从 0.0 到 1.0)。

{@macro material_ui.RangeSliderThumbShape.paint.thumb}
