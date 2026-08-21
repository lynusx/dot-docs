---
title: SliderThemeData
slug: SliderThemeData-class
---

覆盖后代 [Slider] 组件视觉属性的默认值。

后代组件通过 [SliderTheme.of] 获取当前的 [SliderThemeData] 对象。可以通过 [SliderThemeData.copyWith] 自定义 [SliderThemeData] 实例。

通常会通过 [ThemeData.sliderTheme] 将 [SliderThemeData] 指定为整体 [Theme] 的一部分。

该主题同时适用于 [Slider] 和 [RangeSlider]。仅用于 [Slider] 的属性有：[tickMarkShape]、[thumbShape]、[trackShape] 和 [valueIndicatorShape]。仅用于 [RangeSlider] 的属性有 [rangeTickMarkShape]、[rangeThumbShape]、[rangeTrackShape]、[rangeValueIndicatorShape]、[overlappingShapeStrokeColor]、[minThumbSeparation] 和 [thumbSelector]。其余所有属性均由 [Slider] 和 [RangeSlider] 共同使用。

滑块由以下几部分组成：

- "拇指"（thumb），即用户拖动时水平滑动的形状。
- "轨道"（track），即滑块拇指沿其滑动的线条。
- "刻度"（tick marks），即使用离散分段时绘制的、按固定间隔排列的标记。
- "数值指示器"（value indicator），在用户拖动拇指时出现，用于指示当前选中的数值。
- "遮罩层"（overlay），出现在拇指周围，在拇指被按下、获得焦点或悬停时显示。它绘制在拇指下方，因此必须超出拇指本身的边界才能实际可见。
- 滑块的 "已激活"（active）一侧是指拇指与最小值之间的一侧。
- 滑块的 "未激活"（inactive）一侧是指拇指与最大值之间的一侧。
- 当 [Slider] 不接受用户输入时即处于禁用状态。具体在何种情况下发生禁用，参见 [Slider]。

可以通过创建 [SliderTrackShape]、[SliderComponentShape] 和（或）[SliderTickMarkShape] 的子类来自定义拇指、轨道、刻度、数值指示器和遮罩层。示例参见 [RoundSliderThumbShape]、[RectangularSliderTrackShape]、[RoundSliderTickMarkShape]、[RectangularSliderValueIndicatorShape] 和 [RoundSliderOverlayShape]。

可以通过将 [trackHeight] 指定为 0 来跳过轨道的绘制。可以通过将 [SliderThemeData.thumbShape] 指定为 [SliderComponentShape.noThumb] 来跳过拇指的绘制。可以通过将 [SliderThemeData.overlayShape] 指定为 [SliderComponentShape.noOverlay] 来跳过遮罩层的绘制。可以通过将 [SliderThemeData.tickMarkShape] 指定为 [SliderTickMarkShape.noTickMark] 来跳过刻度的绘制。可以通过为 [SliderThemeData.showValueIndicator] 指定相应的 [ShowValueIndicator] 来跳过数值指示器的绘制。

另请参阅：

- [SliderTheme] 组件，可覆盖其子级的滑块主题。
- [Theme] 组件，其作用与 [SliderTheme] 类似，但针对的是整体主题。
- [ThemeData]，其中包含一个默认的 [SliderThemeData]。
- [SliderComponentShape]，可用于为 [Slider] 的拇指、遮罩层和数值指示器以及 [RangeSlider] 的遮罩层创建自定义形状。
- [SliderTrackShape]，可用于为 [Slider] 的轨道创建自定义形状。
- [SliderTickMarkShape]，可用于为 [Slider] 的刻度创建自定义形状。
- [RangeSliderThumbShape]，可用于为 [RangeSlider] 的拇指创建自定义形状。
- [RangeSliderValueIndicatorShape]，可用于为 [RangeSlider] 的数值指示器创建自定义形状。
- [RangeSliderTrackShape]，可用于为 [RangeSlider] 的轨道创建自定义形状。
- [RangeSliderTickMarkShape]，可用于为 [RangeSlider] 的刻度创建自定义形状。

## 构造函数

### new

```dart
const SliderThemeData({
  double? trackHeight,
  Color? activeTrackColor,
  Color? inactiveTrackColor,
  Color? secondaryActiveTrackColor,
  Color? disabledActiveTrackColor,
  Color? disabledInactiveTrackColor,
  Color? disabledSecondaryActiveTrackColor,
  Color? activeTickMarkColor,
  Color? inactiveTickMarkColor,
  Color? disabledActiveTickMarkColor,
  Color? disabledInactiveTickMarkColor,
  Color? thumbColor,
  Color? overlappingShapeStrokeColor,
  Color? disabledThumbColor,
  Color? overlayColor,
  Color? valueIndicatorColor,
  Color? valueIndicatorStrokeColor,
  SliderComponentShape? overlayShape,
  SliderTickMarkShape? tickMarkShape,
  SliderComponentShape? thumbShape,
  SliderTrackShape? trackShape,
  SliderComponentShape? valueIndicatorShape,
  RangeSliderTickMarkShape? rangeTickMarkShape,
  RangeSliderThumbShape? rangeThumbShape,
  RangeSliderTrackShape? rangeTrackShape,
  RangeSliderValueIndicatorShape? rangeValueIndicatorShape,
  ShowValueIndicator? showValueIndicator,
  TextStyle? valueIndicatorTextStyle,
  double? minThumbSeparation,
  RangeThumbSelector? thumbSelector,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  SliderInteraction? allowedInteraction,
  EdgeInsetsGeometry? padding,
  WidgetStateProperty<Size?>? thumbSize,
  double? trackGap,
  bool? year2023,
})
```

根据一组确切的值创建 [SliderThemeData]。

这种方式很少直接使用，主要由 [lerp] 用于基于两个主题创建中间过渡主题。

创建 SliderThemeData 最简单的方式是在从 [SliderTheme.of] 获取的对象上调用 [copyWith]，或者使用 [SliderThemeData.fromPrimaryColors] 创建一个全新的对象。

<callout-box>

```dart
class Blissful extends StatefulWidget {
  const Blissful({super.key});

  @override
  State createState() => BlissfulState();
}

class BlissfulState extends State<Blissful> {
  double _bliss = 0;

  @override
  Widget build(BuildContext context) {
    return SliderTheme(
      data: SliderTheme.of(context).copyWith(activeTrackColor: const Color(0xff404080)),
      child: Slider(
        onChanged: (double value) { setState(() { _bliss = value; }); },
        value: _bliss,
      ),
    );
  }
}
```

</callout-box>

### fromPrimaryColors

```dart
SliderThemeData.fromPrimaryColors({
  required Color primaryColor,
  required Color primaryColorDark,
  required Color primaryColorLight,
  required TextStyle valueIndicatorTextStyle,
})
```

根据三种主色生成一个 SliderThemeData。

这些颜色通常是 [ThemeData] 中的主色、深色和浅色。

在将这些颜色赋值给滑块主题的各组成部分颜色时，其不透明度会被 Material Design 的默认值覆盖。

该构造函数用于为 [ThemeData] 生成默认的滑块主题。

## 静态方法

### lerp

```dart
SliderThemeData lerp(SliderThemeData a, SliderThemeData b, double t)
```

在两个滑块主题之间进行线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### activeTickMarkColor

轨道上绘制在 [Slider.min] 位置与当前拇指位置之间的刻度颜色。

### activeTrackColor

[Slider] 轨道上位于 [Slider.min] 位置与当前拇指位置之间部分的颜色。

### allowedInteraction

用户与 [Slider] 交互的允许方式。

如果指定，将覆盖 [Slider.allowedInteraction] 的默认值。

### disabledActiveTickMarkColor

当 [Slider] 被禁用时，轨道上绘制在 [Slider.min] 位置与当前拇指位置之间的刻度颜色。

### disabledActiveTrackColor

当 [Slider] 被禁用时，[Slider] 轨道上位于 [Slider.min] 位置与当前拇指位置之间部分的颜色。

### disabledInactiveTickMarkColor

当 [Slider] 被禁用时，轨道上绘制在当前拇指位置与 [Slider.max] 位置之间的刻度颜色。

### disabledInactiveTrackColor

当 [Slider] 被禁用时，[Slider] 轨道上位于当前拇指位置与 [Slider.max] 位置之间部分的颜色。

### disabledSecondaryActiveTrackColor

当 [Slider] 被禁用时，[Slider] 轨道上位于当前拇指位置与 [Slider.secondaryTrackValue] 位置之间部分的颜色。

### disabledThumbColor

当 [Slider] 被禁用时，赋给 [thumbShape] 用于绘制自身的颜色。

### inactiveTickMarkColor

轨道上绘制在当前拇指位置与 [Slider.max] 位置之间的刻度颜色。

### inactiveTrackColor

[Slider] 轨道上位于当前拇指位置与 [Slider.max] 位置之间部分的颜色。

### minThumbSeparation

限制拇指之间的分隔距离。

仅当你想以逻辑像素值来控制拇指靠近时的视觉外观时才使用此属性，例如需要为靠得很近的拇指打造特定外观时。如果想按真实值（而非逻辑像素）来限制，可以由父级来约束这些值。

### mouseCursor

{@macro material_ui.slider.mouseCursor}

如果指定，将覆盖 [Slider.mouseCursor] 的默认值。

### overlappingShapeStrokeColor

当拇指重叠时，赋给顶部 [rangeThumbShape] 边缘的颜色；当数值指示器重叠时，赋给顶部 [rangeValueIndicatorShape] 边缘的颜色。

### overlayColor

滑块拇指被按下、获得焦点或悬停时，在其周围绘制的遮罩层颜色。

该颜色通常为半透明色。

### overlayShape

用于绘制 [Slider] 遮罩层的形状。

可以同时指定 [overlayColor] 和非默认的 [overlayShape]。默认的 [overlayShape] 会引用 [overlayColor]。

默认值为 [RoundSliderOverlayShape]。

### padding

确定 [Slider] 周围的内边距。

如果指定，此内边距会覆盖 [Slider] 的默认垂直内边距（默认值为遮罩层形状的高度），以及默认水平内边距（默认值为拇指形状与遮罩层形状二者宽度中的较大值）。

### rangeThumbShape

用于 [RangeSlider] 拇指的形状。

默认情况下两个拇指使用相同的形状，但当顶部拇指与底部拇指重叠时会为其描边。顶部拇指始终是最后被选中的拇指。

默认值为 [RoundRangeSliderThumbShape]。

另请参阅：

- [RoundSliderThumbShape]，[Slider] 的默认拇指形状。

### rangeTickMarkShape

用于绘制 [RangeSlider] 刻度的形状。

[RangeSliderTickMarkShape.getPreferredSize] 用于帮助确定每个刻度在轨道上的位置。滑块的最小尺寸至少会达到这么大。

默认值为 [RoundRangeSliderTickMarkShape]。

另请参阅：

- [RoundSliderTickMarkShape]，[Slider] 的默认刻度形状。

### rangeTrackShape

用于绘制 [RangeSlider] 轨道的形状。

[SliderTrackShape.getPreferredRect] 方法用于将滑块相对手势坐标映射到轨道上正确的拇指位置。在滑块为离散型时，该方法也用于对刻度进行水平定位。

默认值为 [RoundedRectRangeSliderTrackShape]。

另请参阅：

- [RoundedRectSliderTrackShape]，[Slider] 的默认轨道形状。

### rangeValueIndicatorShape

用于 [RangeSlider] 数值指示器的形状。

默认形状为每个拇指使用相同的数值指示器，但当顶部数值指示器与底部数值指示器重叠时会为顶部指示器描边。顶部指示器对应顶部拇指，即始终是最近被选中的拇指。

默认值为 [PaddleRangeSliderValueIndicatorShape]。

另请参阅：

- [PaddleSliderValueIndicatorShape]，[Slider] 的默认数值指示器形状。

### secondaryActiveTrackColor

[Slider] 轨道上位于当前拇指位置与 [Slider.secondaryTrackValue] 位置之间部分的颜色。

### showValueIndicator

对于不同类型的滑块，是否应显示数值指示器。

默认情况下，[showValueIndicator] 被设为 [ShowValueIndicator.onlyForDiscrete]，即仅在触碰拇指时才显示数值指示器。

### thumbColor

赋给 [thumbShape] 用于绘制自身的颜色。

### thumbSelector

确定在与滑块交互时应选中哪个拇指。

如果为空，默认的拇指选择器会查找最近的拇指，但排除位于两个拇指之间且不在任一触控目标范围内的点击。当选择位置同时处于两个拇指的触控目标边界内时，在选择位置移动之前不会选中任何拇指。

可重写此属性以实现自定义的拇指选择逻辑。

### thumbShape

用于绘制 [Slider] 拇指的形状。

默认值为 [RoundSliderThumbShape]。

另请参阅：

- [RoundRangeSliderThumbShape]，[RangeSlider] 的默认拇指形状。

### thumbSize

[HandleThumbShape] 拇指的大小。

如果 [SliderThemeData.thumbShape] 为 [HandleThumbShape]，此属性用于设置拇指的大小。否则，默认拇指大小为宽度 4 像素、高度 44 像素。

### tickMarkShape

用于绘制 [Slider] 刻度的形状。

[SliderTickMarkShape.getPreferredSize] 用于帮助确定每个刻度在轨道上的位置。滑块的最小尺寸至少会达到这么大。

默认值为 [RoundSliderTickMarkShape]。

另请参阅：

- [RoundRangeSliderTickMarkShape]，区间滑块的默认刻度形状。

### trackGap

[GappedSliderTrackShape] 中已激活轨道与未激活轨道之间的间隙大小。

如果 [SliderThemeData.trackShape] 为 [GappedSliderTrackShape]，此属性用于设置已激活轨道与未激活轨道之间的间隙。否则，默认间隙大小为 6.0 像素。

当未指定轨道形状时，Slider 默认使用 [GappedSliderTrackShape]，此时可使用 [trackGap] 调整间隙大小。

如果 [Slider.year2023] 为 true，或 [ThemeData.useMaterial3] 为 false，那么 Slider 的轨道形状默认使用 [RoundedRectSliderTrackShape]，此时 [trackGap] 会被忽略。在这种情况下，需将轨道形状设为 [GappedSliderTrackShape] 才能使 [trackGap] 生效。

默认情况下，已激活轨道与未激活轨道之间的间隙为 6.0 像素。

### trackHeight

[Slider] 轨道的高度。

### trackShape

用于绘制 [Slider] 轨道的形状。

[SliderTrackShape.getPreferredRect] 方法用于将滑块相对手势坐标映射到轨道上正确的拇指位置。在滑块为离散型时，该方法也用于对刻度进行水平定位。

默认值为 [RoundedRectSliderTrackShape]。

另请参阅：

- [RoundedRectRangeSliderTrackShape]，[RangeSlider] 的默认轨道形状。

### valueIndicatorColor

赋给 [valueIndicatorShape] 用于绘制自身的颜色。

### valueIndicatorShape

用于绘制 [Slider] 数值指示器的形状。

默认值为 [PaddleSliderValueIndicatorShape]。

另请参阅：

- [PaddleRangeSliderValueIndicatorShape]，[RangeSlider] 的默认数值指示器形状。

### valueIndicatorStrokeColor

赋给 [valueIndicatorShape] 描边的颜色。

### valueIndicatorTextStyle

数值指示器上文本的文字样式。

### year2023

覆盖 [Slider.year2023] 和 [RangeSlider.year2023] 的默认值。

当为 true 时，[Slider] 和 [RangeSlider] 将使用 2023 年版的 Material Design 3 外观，默认值为 true。

如果设为 false，[Slider] 和 [RangeSlider] 将使用 2023 年 12 月推出的最新 Material Design 3 外观。

如果 [ThemeData.useMaterial3] 为 false，则此属性会被忽略。

## 实例方法

### copyWith

```dart
SliderThemeData copyWith({
  double? trackHeight,
  Color? activeTrackColor,
  Color? inactiveTrackColor,
  Color? secondaryActiveTrackColor,
  Color? disabledActiveTrackColor,
  Color? disabledInactiveTrackColor,
  Color? disabledSecondaryActiveTrackColor,
  Color? activeTickMarkColor,
  Color? inactiveTickMarkColor,
  Color? disabledActiveTickMarkColor,
  Color? disabledInactiveTickMarkColor,
  Color? thumbColor,
  Color? overlappingShapeStrokeColor,
  Color? disabledThumbColor,
  Color? overlayColor,
  Color? valueIndicatorColor,
  Color? valueIndicatorStrokeColor,
  SliderComponentShape? overlayShape,
  SliderTickMarkShape? tickMarkShape,
  SliderComponentShape? thumbShape,
  SliderTrackShape? trackShape,
  SliderComponentShape? valueIndicatorShape,
  RangeSliderTickMarkShape? rangeTickMarkShape,
  RangeSliderThumbShape? rangeThumbShape,
  RangeSliderTrackShape? rangeTrackShape,
  RangeSliderValueIndicatorShape? rangeValueIndicatorShape,
  ShowValueIndicator? showValueIndicator,
  TextStyle? valueIndicatorTextStyle,
  double? minThumbSeparation,
  RangeThumbSelector? thumbSelector,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  SliderInteraction? allowedInteraction,
  EdgeInsetsGeometry? padding,
  WidgetStateProperty<Size?>? thumbSize,
  double? trackGap,
  bool? year2023,
})
```

创建此对象的一个副本，但将给定字段替换为新的值。
