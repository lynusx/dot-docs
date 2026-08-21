---
title: CircularProgressIndicator
slug: CircularProgressIndicator-class
---

Material Design 风格的圆形进度指示器，会旋转以表示应用程序正忙。

可在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=O-rhXZLtpv0)了解 [CircularProgressIndicator] 的更多信息。

一个沿圆形显示进度的组件。圆形进度指示器分为两种：

- _确定型_。确定型进度指示器在每个时间点都有一个具体的值，该值应从 0.0 单调递增至 1.0，此时表示进度完成。要创建确定型进度指示器，请使用一个介于 0.0 到 1.0 之间的非空 [value]。
- _不确定型_。不确定型进度指示器在每个时间点都没有具体的值，而只是表示进度正在进行中，但不表明还剩多少进度。要创建不确定型进度指示器，请将 [value] 设为空。

指示器圆弧通过 [valueColor]（一个动画值）显示。要指定恒定颜色，可使用：`AlwaysStoppedAnimation<Color>(color)`。

<callout-box>

此示例展示了确定型和不确定型 [CircularProgressIndicator]。当将 [CircularProgressIndicator.year2023] 标志设置为 false 时，[CircularProgressIndicator] 会采用[更新后的 Material 3 设计外观](https://m3.material.io/components/progress-indicators/overview)。

{@macro material_ui.dartpad_guide}

{@example /example/lib/progress_indicator/circular_progress_indicator.0.dart#body}

</callout-box>

<callout-box>

此示例展示了如何创建一个值不断变化的 [CircularProgressIndicator]。切换开关时，[CircularProgressIndicator] 会使用确定型的值。具体说明参见：https://m3.material.io/components/progress-indicators/overview

{@macro material_ui.dartpad_guide}

{@example /example/lib/progress_indicator/circular_progress_indicator.1.dart#body}

</callout-box>

{@template material_ui.ProgressIndicator.AnimationSynchronization}

## 动画同步

当多个 [CircularProgressIndicator] 或 [LinearProgressIndicator] 同时在屏幕上进行动画（例如在一个加载项列表中）时，它们各自不协调的动画看起来会比较杂乱。为解决这个问题，可以用自定义的 [AnimationController] 来驱动指示器的动画。

这样便可以让多个指示器同步到同一个动画源。对于一组指示器而言，实现这一点最便捷的方式是通过 [ProgressIndicatorTheme] 提供一个控制器（参见 [ProgressIndicatorThemeData.controller]）。此后，该主题子树内的所有 [CircularProgressIndicator] 或 [LinearProgressIndicator] 都会共享同一个动画，从而呈现出更协调、更美观的视觉效果。

另外，也可以将某个特定的 [AnimationController] 直接传给单个指示器的 [controller] 属性。
{@endtemplate}

<callout-box>

此示例演示了如何使用 [Theme] 同步多个 [CircularProgressIndicator] 的不确定型动画。

点击按钮可添加或移除指示器。默认情况下，它们都共享同一个 [ProgressIndicatorThemeData.controller]，从而使其动画保持同步。

点击"切换"按钮会将主题的控制器设为空。这会迫使每个指示器创建各自的内部控制器，导致它们的动画不再同步。

{@macro material_ui.dartpad_guide}

{@example /example/lib/progress_indicator/circular_progress_indicator.2.dart#body}

</callout-box>

另请参阅：

- [LinearProgressIndicator]，沿一条直线显示进度。
- [RefreshIndicator]，当底层的垂直可滚动组件被过度滚动时，会自动显示一个 [CircularProgressIndicator]。
- <https://material.io/design/components/progress-indicators.html#circular-progress-indicators>

## 构造函数

### new

```dart
const CircularProgressIndicator({
  super.key,
  double? value,
  Color? backgroundColor,
  Color? color,
  Animation<Color?>? valueColor,
  double? strokeWidth,
  double? strokeAlign,
  String? semanticsLabel,
  String? semanticsValue,
  StrokeCap? strokeCap,
  BoxConstraints? constraints,
  double? trackGap,
  bool? year2023,
  EdgeInsetsGeometry? padding,
  AnimationController? controller,
})
```

创建一个圆形进度指示器。

{@macro material_ui.ProgressIndicator.ProgressIndicator}

### adaptive

```dart
const CircularProgressIndicator.adaptive({
  super.key,
  double? value,
  Color? backgroundColor,
  Animation<Color?>? valueColor,
  double? strokeWidth,
  String? semanticsLabel,
  String? semanticsValue,
  StrokeCap? strokeCap,
  double? strokeAlign,
  BoxConstraints? constraints,
  double? trackGap,
  bool? year2023,
  EdgeInsetsGeometry? padding,
  AnimationController? controller,
})
```

创建一个自适应的进度指示器：在 [TargetPlatform.iOS] 和 [TargetPlatform.macOS] 上为 [CupertinoActivityIndicator]，在 Material 主题/非 Apple 平台上则为 [CircularProgressIndicator]。

在 iOS 和 macOS 上，[valueColor]、[strokeWidth]、[strokeAlign]、[strokeCap]、[semanticsLabel]、[semanticsValue]、[trackGap]、[year2023] 都会被忽略。

{@macro material_ui.ProgressIndicator.ProgressIndicator}

## 静态属性

### defaultAnimationDuration

不确定型动画完成一个完整周期所需的默认持续时间。

在此期间，指示器会完成多次完整旋转。

当组件因为没有（直接或通过 [ProgressIndicatorTheme]）提供 [controller] 而创建自己的 [AnimationController] 时，会使用此持续时间。

### strokeAlignCenter

指示器的描边绘制在指示器路径的中心，一半的 [strokeWidth] 位于路径内侧，另一半位于路径外侧。

这是一个用于 [strokeAlign] 的常量。

这是 [strokeAlign] 的默认值。

### strokeAlignInside

指示器的描边完全绘制在指示器路径的内侧。

这是一个用于 [strokeAlign] 的常量。

### strokeAlignOutside

指示器的描边绘制在指示器路径的外侧。

这是一个用于 [strokeAlign] 的常量。

## 实例属性

### backgroundColor

override
无设置器
{@template material_ui.CircularProgressIndicator.trackColor}
圆形指示器所填充的圆形轨道的颜色。

如果 [CircularProgressIndicator.backgroundColor] 为空，则使用环境中的 [ProgressIndicatorThemeData.circularTrackColor]。如果该值也为空，则不绘制轨道。
{@endtemplate}

### constraints

定义 [CircularProgressIndicator] 的最小和最大尺寸。

如果为空，则使用 [ProgressIndicatorThemeData.constraints]。否则，默认最小宽度和高度为 36 像素。

### controller

{@macro material_ui.ProgressIndicator.controller}

另请参阅：

- [CircularProgressIndicator.defaultAnimationDuration]，不确定型动画完成一个完整周期的默认持续时间。

### padding

指示器轨道周围的内边距。

如果为空，则使用 [ProgressIndicatorThemeData.circularTrackPadding]。如果该值也为空且 [year2023] 为 false，则默认内边距为 `EdgeInsets.all(4.0)`。否则，默认内边距为零。

### strokeAlign

描边在 [CircularProgressIndicator] 上的相对位置。

取值范围通常在 -1.0（[strokeAlignInside]，内侧描边）到 1.0（[strokeAlignOutside]，外侧描边）之间，但没有严格的边界限制（例如，-2.0 这样的值虽不典型，但也是允许的）。值为 0（[strokeAlignCenter]）时，边框会以组件边缘为中心。

如果 [year2023] 为 true，则默认值为 [strokeAlignCenter]。否则，默认值为 [strokeAlignInside]。

### strokeCap

进度指示器线条的端点样式。

此属性决定进度指示器描边端点的形状。默认情况下，[strokeCap] 为空。当 [value] 为空（不确定型）时，描边端点设置为 [StrokeCap.square]。当 [value] 非空时，描边端点设置为 [StrokeCap.butt]。

将 [strokeCap] 设置为 [StrokeCap.round] 会得到圆角端点。在 [value] == null 时将 [strokeCap] 设置为 [StrokeCap.butt]，会使不确定型动画略有不同：指示器会在其最小值处完全消失并重新出现。在 [value] != null 时将 [strokeCap] 设置为 [StrokeCap.square]，则会使 [value] 的显示方式有所不同。指示器绘制的起点会略早于起始点，终点会略晚于结束点。这会产生与默认行为不同的效果，例如默认情况下 [value] 为 0.5 时起点在 90 度、终点在 270 度；而使用 [StrokeCap.square] 时，可能起点在 85 度、终点在 275 度。

### strokeWidth

用于绘制圆形的线条宽度。

### trackGap

活动指示器与背景轨道之间的间距。

如果 [year2023] 为 true 或 [ThemeData.useMaterial3] 为 false，则不会绘制轨道间距。

将 [trackGap] 设置为 0 可隐藏轨道间距。

如果为空，则使用 [ProgressIndicatorThemeData.trackGap]。如果该值也为空，则默认为 4。

### year2023

如果为 true，则 [CircularProgressIndicator] 会使用 2023 版 Material Design 3 外观。

如果为空，则使用 [ProgressIndicatorThemeData.year2023]。如果该值也为空，则默认为 true。

如果将此项设置为 false，则 [CircularProgressIndicator] 会使用 2023 年 12 月推出的最新 Material Design 3 外观。

如果 [ThemeData.useMaterial3] 为 false，则忽略此属性。
