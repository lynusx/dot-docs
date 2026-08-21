---
title: Slider
slug: Slider-class
---

一个 Material Design 滑块。

用于从一个取值范围中选择一个值。

在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=ufb4gIPDmEs) 上了解更多关于 [Slider] 的信息。

<callout-box>

此示例展示了非离散和离散的 [Slider]。当将 [Slider.year2023] 标志设置为 false 时，[Slider] 会展示更新后的 ![Material 3 设计外观](https://m3.material.io/components/sliders/overview)。

{@macro material_ui.dartpad_guide}

{@example /example/lib/slider/slider.0.dart#body}

</callout-box>

<callout-box>

此示例展示了一个使用 [Slider.secondaryTrackValue] 在滑块中显示次要轨道的 [Slider] 组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/slider/slider.1.dart#body}

</callout-box>

滑块既可用于从连续取值集合中选择，也可用于从离散取值集合中选择。默认使用从 [min] 到 [max] 的连续取值范围。要使用离散取值，请为 [divisions] 提供一个非空值，它表示离散区间的数量。例如，如果 [min] 为 0.0，[max] 为 50.0，[divisions] 为 5，那么滑块可以取 0.0、10.0、20.0、30.0、40.0 和 50.0 这些离散值。

滑块各部分的术语如下：

- "滑块把手（thumb）"：用户拖动时会水平滑动的形状。
- "轨道（track）"：滑块把手滑动所沿的线条。
- "取值指示器（value indicator）"：用户拖动把手时弹出的形状，用于指示所选择的值。
- 滑块的"激活（active）"一侧是把手与最小值之间的一侧。
- 滑块的"未激活（inactive）"一侧是把手与最大值之间的一侧。

如果 [onChanged] 为 null，或 [min]..[max] 给出的范围为空（即 [min] 等于 [max]），滑块将被禁用。

滑块组件本身不维护任何状态。相反，当滑块的状态发生变化时，此组件会调用 [onChanged] 回调。大多数使用滑块的组件会监听 [onChanged] 回调，并以新的 [value] 重建滑块，以更新滑块的视觉外观。若要在取值开始变化或变化结束时得到通知，请设置可选回调 [onChangeStart] 和/或 [onChangeEnd]。

默认情况下，滑块会尽可能宽，并垂直居中。当给定无约束的边界时，滑块会尝试使轨道宽度为 144 像素（两侧各留有边距），并在垂直方向收缩包裹。

要求其祖先之一是 [Material] 组件。

要求其祖先之一是 [MediaQuery] 组件。通常这些组件由应用组件树顶部的 [MaterialApp] 或 [WidgetsApp] 组件引入。

为确定滑块的显示方式（例如颜色、把手形状等），滑块会使用从组件树中其上方的 [SliderTheme] 组件或 [Theme] 组件的 [ThemeData.sliderTheme] 获取的 [SliderThemeData]。你也可以使用 [activeColor] 和 [inactiveColor] 属性覆盖部分颜色，不过要对外观进行更精细的控制，需要使用 [SliderThemeData]。

另请参阅：

- [SliderTheme] 和 [SliderThemeData]，了解如何控制滑块的视觉外观。
- [Radio]，用于在一组明确的取值中进行选择。
- [Checkbox] 和 [Switch]，用于切换某个值的开启或关闭。
- <https://material.io/design/components/sliders.html>
- [MediaQuery]，文本缩放系数由此获取。

## 构造函数

### new

```dart
const Slider({
  super.key,
  required double value,
  double? secondaryTrackValue,
  required ValueChanged<double>? onChanged,
  ValueChanged<double>? onChangeStart,
  ValueChanged<double>? onChangeEnd,
  double min = 0.0,
  double max = 1.0,
  int? divisions,
  String? label,
  Color? activeColor,
  Color? inactiveColor,
  Color? secondaryActiveColor,
  Color? thumbColor,
  WidgetStateProperty<Color?>? overlayColor,
  MouseCursor? mouseCursor,
  SemanticFormatterCallback? semanticFormatterCallback,
  FocusNode? focusNode,
  bool autofocus = false,
  SliderInteraction? allowedInteraction,
  EdgeInsetsGeometry? padding,
  ShowValueIndicator? showValueIndicator,
  bool? year2023,
})
```

创建一个 Material Design 滑块。

滑块本身不维护任何状态。相反，当滑块的状态发生变化时，此组件会调用 [onChanged] 回调。大多数使用滑块的组件会监听 [onChanged] 回调，并以新的 [value] 重建滑块，以更新滑块的视觉外观。

- [value] 决定此滑块当前选中的值。
- 用户为滑块选择新值的过程中会调用 [onChanged]。
- 用户开始为滑块选择新值时会调用 [onChangeStart]。
- 用户完成为滑块选择新值时会调用 [onChangeEnd]。

你可以使用 [activeColor] 和 [inactiveColor] 属性覆盖部分颜色，不过要对外观进行更精细的控制，需要使用 [SliderThemeData]。

### adaptive

```dart
const Slider.adaptive({
  super.key,
  required double value,
  double? secondaryTrackValue,
  required ValueChanged<double>? onChanged,
  ValueChanged<double>? onChangeStart,
  ValueChanged<double>? onChangeEnd,
  double min = 0.0,
  double max = 1.0,
  int? divisions,
  String? label,
  MouseCursor? mouseCursor,
  Color? activeColor,
  Color? inactiveColor,
  Color? secondaryActiveColor,
  Color? thumbColor,
  WidgetStateProperty<Color?>? overlayColor,
  SemanticFormatterCallback? semanticFormatterCallback,
  FocusNode? focusNode,
  bool autofocus = false,
  SliderInteraction? allowedInteraction,
  ShowValueIndicator? showValueIndicator,
  bool? year2023,
})
```

根据目标平台创建自适应的 [Slider]，遵循 Material Design 的[跨平台指南](https://material.io/design/platform-guidance/cross-platform-adaptation.html)。

如果目标平台是 iOS 或 macOS，则创建 [CupertinoSlider]，否则创建一个 Material Design 滑块。

如果创建的是 [CupertinoSlider]，以下参数将被忽略：[secondaryTrackValue]、[label]、[inactiveColor]、[secondaryActiveColor]、[semanticFormatterCallback]、[showValueIndicator]。

目标平台基于当前 [Theme] 的 [ThemeData.platform] 确定。

## 实例属性

### activeColor

滑块轨道激活部分使用的颜色。

滑块的"激活"一侧是把手与最小值之间的一侧。

如果为 null，将使用环境 [SliderTheme] 的 [SliderThemeData.activeTrackColor]。如果该值也为 null，则使用外层 [ThemeData] 的 [ColorScheme.primary]。

使用 [SliderTheme] 可以对滑块各组成部分的外观进行更精细的控制。

### allowedInteraction

用户与 [Slider] 交互的允许方式。

例如，如果设置为 [SliderInteraction.tapOnly]，用户只能通过点击轨道上的任意位置与滑块交互，滑动手势将不起作用。

默认为 [SliderInteraction.tapAndSlide]。

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### divisions

离散区间的数量。

通常与 [label] 搭配使用，以显示当前的离散取值。

如果为 null，滑块是连续的。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### inactiveColor

滑块轨道未激活部分的颜色。

滑块的"未激活"一侧是把手与最大值之间的一侧。

如果为 null，将使用环境 [SliderTheme] 的 [SliderThemeData.inactiveTrackColor]。如果 [Slider.year2023] 为 false 且 [ThemeData.useMaterial3] 为 true，则使用 [ColorScheme.secondaryContainer]；如果 [ThemeData.useMaterial3] 为 false，则使用不透明度为 0.24 的 [ColorScheme.primary]。否则使用 [ColorScheme.surfaceContainerHighest]。

使用 [SliderTheme] 可以对滑块各组成部分的外观进行更精细的控制。

如果此滑块通过 [Slider.adaptive] 创建，此属性将被忽略。

### label

当滑块处于激活状态且满足 [SliderThemeData.showValueIndicator] 条件时，显示在滑块上方的标签。

用于显示离散滑块的取值，作为取值指示器形状的一部分显示。

标签使用当前 [ThemeData] 的 [TextTheme.bodyLarge] 文本样式渲染，颜色为该主题数据的 [ColorScheme.onPrimary]。可以使用 [SliderThemeData.valueIndicatorTextStyle] 覆盖标签的文本样式。

如果为 null，则不显示取值指示器。

如果此滑块通过 [Slider.adaptive] 创建，此属性将被忽略。

另请参阅：

- [SliderComponentShape]，了解如何创建自定义的取值指示器形状。

### max

用户可以选择的最大值。

默认为 1.0。必须大于或等于 [min]。

如果 [max] 等于 [min]，则滑块被禁用。

### min

用户可以选择的最小值。

默认为 0.0。必须小于或等于 [max]。

如果 [max] 等于 [min]，则滑块被禁用。

### mouseCursor

{@template material_ui.slider.mouseCursor}
鼠标指针进入或悬停在组件上时使用的光标。

如果 [mouseCursor] 是 [WidgetStateMouseCursor]，将针对以下 [WidgetState] 使用 [WidgetStateProperty.resolve]：

- [WidgetState.dragged]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。
  {@endtemplate}

如果为 null，将使用 [SliderThemeData.mouseCursor] 的值。如果该值也为 null，则使用 [WidgetStateMouseCursor.clickable]。

### onChangeEnd

当用户完成为滑块选择新值时调用。

此回调不应用于更新滑块的 [value]（应使用 [onChanged] 完成此操作），而是用于知晓用户何时通过结束拖动或点击完成了新 [value] 的选择。

<callout-box>

```dart
Slider(
  value: _duelCommandment.toDouble(),
  min: 1.0,
  max: 10.0,
  divisions: 10,
  label: '$_duelCommandment',
  onChanged: (double newValue) {
    setState(() {
      _duelCommandment = newValue.round();
    });
  },
  onChangeEnd: (double newValue) {
    print('Ended change on $newValue');
  },
)
```

</callout-box>

另请参阅：

- [onChangeStart]，一个在取值变化开始时调用的回调。

### onChangeStart

当用户开始为滑块选择新值时调用。

此回调不应用于更新滑块的 [value]（应使用 [onChanged] 完成此操作），而是用于在用户通过开始拖动或点击开始选择新值时得到通知。

传入的值是滑块在变化开始前的最后一个 [value]。

<callout-box>

```dart
Slider(
  value: _duelCommandment.toDouble(),
  min: 1.0,
  max: 10.0,
  divisions: 10,
  label: '$_duelCommandment',
  onChanged: (double newValue) {
    setState(() {
      _duelCommandment = newValue.round();
    });
  },
  onChangeStart: (double startValue) {
    print('Started change at $startValue');
  },
)
```

</callout-box>

另请参阅：

- [onChangeEnd]，一个在取值变化完成时调用的回调。

### onChanged

当用户通过拖动为滑块选择新值时，在拖动过程中调用。

滑块会将新值传递给此回调，但在父组件用新值重建滑块之前，实际状态不会发生变化。

如果为 null，滑块将显示为禁用状态。

提供给 onChanged 的回调应使用 [State.setState] 方法更新父级 [StatefulWidget] 的状态，以便父组件得以重建；例如：

<callout-box>

```dart
Slider(
  value: _duelCommandment.toDouble(),
  min: 1.0,
  max: 10.0,
  divisions: 10,
  label: '$_duelCommandment',
  onChanged: (double newValue) {
    setState(() {
      _duelCommandment = newValue.round();
    });
  },
)
```

</callout-box>

另请参阅：

- [onChangeStart]，一个在用户开始改变取值时调用的回调。
- [onChangeEnd]，一个在用户停止改变取值时调用的回调。

### overlayColor

通常用于指示滑块把手处于聚焦、悬停或拖动状态的高亮颜色。

如果此属性为 null，[Slider] 将使用不透明度为 0.12 的 [activeColor]；如果 [activeColor] 也为 null，将使用 [SliderThemeData.overlayColor]。

如果该值也为 null：若 [ThemeData.useMaterial3] 为 true，滑块把手悬停时 Slider 将使用不透明度为 0.08 的 [ColorScheme.primary]，把手聚焦或拖动时使用不透明度为 0.1 的 [ColorScheme.primary]；若 [ThemeData.useMaterial3] 为 false，默认使用不透明度为 0.12 的 [ColorScheme.primary]。

### padding

决定 [Slider] 周围的内边距。

如果指定了此值，将覆盖 [Slider] 的默认垂直内边距（默认等于溢出层形状的高度）和水平内边距（默认等于把手形状或溢出层形状二者中较大的宽度）。

### secondaryActiveColor

滑块把手与 [Slider.secondaryTrackValue] 之间那部分轨道使用的颜色。

默认为当前 [SliderTheme] 的 [SliderThemeData.secondaryActiveTrackColor]。

如果该值也为 null，默认使用不透明度为 0.54 的 [ColorScheme.primary]。

使用 [SliderTheme] 可以对滑块各组成部分的外观进行更精细的控制。

如果此滑块通过 [Slider.adaptive] 创建，此属性将被忽略。

### secondaryTrackValue

此滑块的次要轨道取值。

如果非空，会在把手与该值之间、未激活轨道之上，绘制一条使用 [Slider.secondaryActiveColor] 颜色的次要轨道。

如果小于 [Slider.value]，则不显示次要轨道。

这在媒体播放等场景中很有用，例如用次要轨道显示缓冲进度，同时用 [Slider.value] 显示播放进度。

### semanticFormatterCallback

用于根据滑块取值创建语义值（semantic value）的回调。

默认将取值格式化为百分比。

Android 上的 TalkBack 等无障碍框架会使用此回调，向用户提供关于当前所选取值的更多上下文信息。

<callout-box>

在下面的示例中，一个用于货币取值的滑块被配置为在播报取值时带上货币标签。

```dart
Slider(
  value: _dollars.toDouble(),
  min: 20.0,
  max: 330.0,
  label: '$_dollars dollars',
  onChanged: (double newValue) {
    setState(() {
      _dollars = newValue.round();
    });
  },
  semanticFormatterCallback: (double newValue) {
    return '${newValue.round()} dollars';
  }
 )
```

</callout-box>

如果此滑块通过 [Slider.adaptive] 创建，此属性将被忽略

### showValueIndicator

决定显示取值指示器的条件。

如果 [Slider.showValueIndicator] 为 null，将使用环境 [SliderThemeData.showValueIndicator]。如果该值也为 null，默认为 [ShowValueIndicator.onlyForDiscrete]。

### thumbColor

把手的颜色。

如果此颜色为 null，[Slider] 将使用 [activeColor]；如果 [activeColor] 也为 null，[Slider] 将使用 [SliderThemeData.thumbColor]。

如果该值也为 null，默认使用 [ColorScheme.primary]。

- [CupertinoSlider] 将拥有白色的把手（与原生默认的 iOS 滑块一致）。

### value

此滑块当前选中的值。

滑块的把手会绘制在与此值相对应的位置。

### year2023

如果为 true，[Slider] 将使用 2023 年版的 Material Design 3 外观。默认为 true。

如果设置为 false，[Slider] 将使用于 2023 年 12 月推出的最新 Material Design 3 外观。

如果 [ThemeData.useMaterial3] 为 false，此属性将被忽略。
