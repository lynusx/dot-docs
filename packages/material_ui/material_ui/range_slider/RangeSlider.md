---
title: RangeSlider
slug: RangeSlider-class
---

一个 Material Design 范围滑块（range slider）。

用于从一系列取值范围中选择一个区间。

要了解更多关于 [RangeSlider] 的信息，请参阅 [Flutter YouTube 频道](https://www.youtube.com/watch?v=ufb4gIPDmEs)。

<callout-box>

![一个范围滑块组件，包含 5 个分段，并显示默认的值指示器。](https://flutter.github.io/assets-for-api-docs/assets/material/range_slider.png)

此范围的取值间隔为 20，因为该范围滑块共有 5 个分段，取值范围为 0 到 100。这意味着取值会被分割为 0、20、40、60、80 和 100。在此示例中，范围初始值为 40 和 80。

{@macro material_ui.dartpad_guide}

{@example /example/lib/range_slider/range_slider.0.dart#body}

</callout-box>

范围滑块既可以在连续取值中选择，也可以在离散取值中选择。默认使用从 [min] 到 [max] 的连续取值范围。要使用离散取值，可为 [divisions] 设置一个非空值，用以表示离散区间的数量。例如，如果 [min] 为 0.0，[max] 为 50.0，[divisions] 为 5，那么该滑块的取值只能是 0.0、10.0、20.0、30.0、40.0 和 50.0 这些离散值。

滑块各部分的术语如下：

- "滑钮"（thumb），即用户拖动以改变选定范围时水平滑动的形状。
- "轨道"（track），即滑钮可沿其拖动的水平线。
- "刻度"（tick mark），用于标记离散滑块的离散取值。
- "overlay"，即响应用户按下手势时，绘制在滑钮上方的高亮效果。
- "值指示器"（value indicator），即用户拖动滑钮时弹出、用于显示当前所选取值的形状。
- 滑块的"激活"（active）段，是指两个滑钮之间的区段。
- 滑块的"非激活"（inactive）段，是指滑钮外侧的两段轨道区间。

如果 [onChanged] 为 null，或者 [min]..[max] 所给出的范围为空（即 [min] 等于 [max]），该范围滑块将被禁用。

该范围滑块组件自身不维护任何状态。当滑块的状态发生变化时，组件会调用 [onChanged] 回调。使用范围滑块的大多数组件会监听 [onChanged] 回调，并使用新的 [values] 重建滑块以更新其外观。要获知取值何时开始变化或何时变化完成，可设置可选回调 [onChangeStart] 和/或 [onChangeEnd]。

默认情况下，滑块会尽可能宽，并在垂直方向上居中。当约束无边界时，它会尝试将轨道宽度设为 144 像素（包含两侧的外边距），并在垂直方向上收缩包裹。

要求其祖先组件之一是 [Material] 组件。这通常由 [Scaffold] 组件提供。

要求其祖先组件之一是 [MediaQuery] 组件。通常，[MediaQuery] 组件由位于应用组件树顶部的 [MaterialApp] 或 [WidgetsApp] 组件引入。

为了确定其显示方式（例如颜色、滑钮形状等），滑块会使用从 [SliderTheme] 组件获取的 [SliderThemeData]，或者组件树中其上方 [Theme] 组件内的 [ThemeData.sliderTheme]。你也可以使用 [activeColor] 和 [inactiveColor] 属性覆盖部分颜色，不过要对颜色及其他可视属性进行更细粒度的控制，需要使用 [SliderThemeData]。

另请参阅：

- [SliderTheme] 和 [SliderThemeData]，了解如何控制滑块的可视外观。
- [Slider]，单值滑块。
- [Radio]，用于在一组明确的值中进行选择。
- [Checkbox] 和 [Switch]，用于开关某个特定值。
- <https://material.io/design/components/sliders.html>
- [MediaQuery]，用于获取文本缩放系数。

## 构造函数

### new

```dart
RangeSlider({
  super.key,
  required RangeValues values,
  required ValueChanged<RangeValues>? onChanged,
  ValueChanged<RangeValues>? onChangeStart,
  ValueChanged<RangeValues>? onChangeEnd,
  double min = 0.0,
  double max = 1.0,
  int? divisions,
  RangeLabels? labels,
  Color? activeColor,
  Color? inactiveColor,
  WidgetStateProperty<Color?>? overlayColor,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  SemanticFormatterCallback? semanticFormatterCallback,
  EdgeInsetsGeometry? padding,
  bool? year2023,
})
```

创建一个 Material Design 范围滑块。

该范围滑块组件自身不维护任何状态。当滑块的状态发生变化时，组件会调用 [onChanged] 回调。使用范围滑块的大多数组件会监听 [onChanged] 回调，并使用新的 [values] 重建滑块以更新其外观。要获知取值何时开始变化或何时变化完成，可设置可选回调 [onChangeStart] 和/或 [onChangeEnd]。

- [values]，决定该范围滑块当前选中的取值。
- [onChanged]，在用户为该范围滑块选择新值的过程中调用。
- [onChangeStart]，在用户开始为该范围滑块选择新值时调用。
- [onChangeEnd]，在用户完成为该范围滑块选择新值时调用。

你可以使用 [activeColor] 和 [inactiveColor] 属性覆盖部分颜色，不过要对外观进行更细粒度的控制，需要使用 [SliderThemeData]。

[min] 必须小于或等于 [max]。

[values] 参数的 [RangeValues.start] 属性必须小于或等于其 [RangeValues.end] 属性。[values] 参数的 [RangeValues.start] 和 [RangeValues.end] 属性都必须大于或等于 [min] 参数，且小于或等于 [max] 参数。

[divisions] 参数必须为 null 或大于 0。

## 实例属性

### activeColor

轨道激活段的颜色，即滑钮之间的轨道区段。

默认值为 [ColorScheme.primary]。

使用 [SliderTheme] 可以对滑块各个组成部分的外观进行更细粒度的控制。

### divisions

离散分段的数量。

通常与 [labels] 搭配使用，以显示当前的离散取值。

如果为 null，则该滑块为连续型。

### inactiveColor

轨道非激活段的颜色，即最小值与起始滑钮之间，以及结束滑钮与最大值之间的轨道区段。

如果为 null，则使用外围 [SliderTheme] 的 [SliderThemeData.inactiveTrackColor]。如果 [RangeSlider.year2023] 为 false 且 [ThemeData.useMaterial3] 为 true，则使用 [ColorScheme.secondaryContainer]。否则使用不透明度为 0.24 的 [ColorScheme.primary]。

使用 [SliderTheme] 可以对滑块各个组成部分的外观进行更细粒度的控制。

### labels

当滑块处于激活状态且满足 [SliderThemeData.showValueIndicator] 条件时，在 [SliderThemeData.rangeValueIndicatorShape] 中以文本形式显示的标签。

共有两个标签：一个用于起始滑钮，一个用于结束滑钮。

每个标签都使用当前 [ThemeData] 的 [TextTheme.bodyLarge] 文本样式渲染，颜色为该主题数据的 [ColorScheme.onPrimary]。可以使用 [SliderThemeData.valueIndicatorTextStyle] 覆盖标签的文本样式。

如果为 null，则不会显示值指示器。

另请参阅：

- [RangeSliderValueIndicatorShape]，了解如何创建自定义的值指示器形状。

### max

用户可选择的最大值。

默认值为 1.0，必须大于或等于 [min]。

如果 [max] 等于 [min]，则该滑块将被禁用。

### min

用户可选择的最小值。

默认值为 0.0，必须小于或等于 [max]。

如果 [max] 等于 [min]，则该滑块将被禁用。

### mouseCursor

鼠标指针进入或悬停在该组件上时所显示的光标。

如果为 null，则使用 [SliderThemeData.mouseCursor] 的值。如果该值也为 null，则使用 [WidgetStateMouseCursor.clickable]。

另请参阅：

- [WidgetStateMouseCursor]，可用于创建 [MouseCursor]。

### onChangeEnd

当用户完成为该滑块选择新的取值时调用。

这与 [onChanged] 不同：此回调只在交互结束时调用一次，而 [onChanged] 会在交互过程中随取值更新而持续调用。

不应使用此回调来更新滑块的 [values]（这应通过 [onChanged] 实现），而应该用它来获知用户是否已通过结束拖动或点击完成了新 [values] 的选择。

<callout-box>

```dart
RangeSlider(
  values: _rangeValues,
  min: 1.0,
  max: 10.0,
  onChanged: (RangeValues newValues) {
    setState(() {
      _rangeValues = newValues;
    });
  },
  onChangeEnd: (RangeValues endValues) {
    print('Ended change at $endValues');
  },
)
```

</callout-box>

另请参阅：

- [onChangeStart]，一个在取值变化开始时调用的回调。

### onChangeStart

当用户开始为该滑块选择新的取值时调用。

不应使用此回调来更新滑块的 [values]（这应通过 [onChanged] 实现），而应该用它来获知用户是否已通过开始拖动或点击开始选择新的取值。

传入的取值是该滑块在变化开始之前的最后一次 [values]。

<callout-box>

```dart
RangeSlider(
  values: _rangeValues,
  min: 1.0,
  max: 10.0,
  onChanged: (RangeValues newValues) {
    setState(() {
      _rangeValues = newValues;
    });
  },
  onChangeStart: (RangeValues startValues) {
    print('Started change at $startValues');
  },
)
```

</callout-box>

另请参阅：

- [onChangeEnd]，一个在取值变化完成时调用的回调。

### onChanged

当用户通过拖动为该滑块选择新的取值时调用。

该滑块会将新的取值传递给回调，但在父组件用新取值重建该滑块之前，其状态不会真正发生变化。

如果为 null，该滑块将以禁用状态显示。

提供给 [onChanged] 的回调应使用 [State.setState] 方法更新父级 [StatefulWidget] 的状态，从而使父组件得以重建，例如：

<callout-box>

```dart
RangeSlider(
  values: _rangeValues,
  min: 1.0,
  max: 10.0,
  onChanged: (RangeValues newValues) {
    setState(() {
      _rangeValues = newValues;
    });
  },
)
```

</callout-box>

另请参阅：

- [onChangeStart]，在用户开始更改取值时调用。
- [onChangeEnd]，在用户停止更改取值时调用。

### overlayColor

通常用于表示范围滑块滑钮处于悬停或拖动状态的高亮颜色。

如果此属性为 null，[RangeSlider] 会使用不透明度为 0.12 的 [activeColor]。如果该值也为 null，则会使用 [SliderThemeData.overlayColor]；否则默认使用不透明度为 0.12 的 [ColorScheme.primary]。

### padding

确定 [RangeSlider] 周围的内边距。

如果指定，此内边距会覆盖 [RangeSlider] 的垂直内边距和水平内边距。默认情况下，垂直内边距为 overlay 形状的高度，水平内边距为滑钮形状宽度和 overlay 形状宽度中较大的一个。

### semanticFormatterCallback

用于根据滑块的取值创建语义值的回调。

默认将取值格式化为百分比。

Android 上的 TalkBack 等无障碍框架会使用此回调，以更丰富的上下文告知用户当前选中的取值。

<callout-box>

在下面的示例中，一个用于货币取值的滑块被配置为在朗读取值时附带货币标签。

```dart
RangeSlider(
  values: _dollarsRange,
  min: 20.0,
  max: 330.0,
  onChanged: (RangeValues newValues) {
    setState(() {
      _dollarsRange = newValues;
    });
  },
  semanticFormatterCallback: (double newValue) {
    return '${newValue.round()} dollars';
  }
 )
```

</callout-box>

### values

该范围滑块当前选中的取值。

该滑块的滑钮会绘制在与这些取值相对应的水平位置上。

### year2023

为 true 时，[RangeSlider] 将使用 2023 版 Material Design 3 外观。默认值为 true。

如果设置为 false，[RangeSlider] 将使用 2023 年 12 月推出的最新 Material Design 3 外观。

如果 [ThemeData.useMaterial3] 为 false，则此属性会被忽略。
