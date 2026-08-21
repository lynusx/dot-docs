---
title: LinearProgressIndicator
slug: LinearProgressIndicator-class
---

Material Design 风格的线性进度指示器，也称为进度条。

可在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=O-rhXZLtpv0)了解 [LinearProgressIndicator] 的更多信息。

一个沿直线显示进度的组件。线性进度指示器分为两种：

- _确定型_。确定型进度指示器在每个时间点都有一个具体的值，该值应从 0.0 单调递增至 1.0，此时表示进度完成。要创建确定型进度指示器，请使用一个介于 0.0 到 1.0 之间的非空 [value]。
- _不确定型_。不确定型进度指示器在每个时间点都没有具体的值，而只是表示进度正在进行中，但不表明还剩多少进度。要创建不确定型进度指示器，请将 [value] 设为空。

指示器线条通过 [valueColor]（一个动画值）显示。要指定恒定颜色值，可使用：`AlwaysStoppedAnimation<Color>(color)`。

可以使用 [minHeight] 指定指示器的最小高度。可以通过用 [SizedBox] 包裹该组件来使指示器更高。

<callout-box>

此示例展示了确定型和不确定型 [LinearProgressIndicator]。当将 [LinearProgressIndicator.year2023] 标志设置为 false 时，[LinearProgressIndicator] 会采用[更新后的 Material 3 设计外观](https://m3.material.io/components/progress-indicators/overview)。

{@macro material_ui.dartpad_guide}

{@example /example/lib/progress_indicator/linear_progress_indicator.0.dart#body}

</callout-box>

<callout-box>

此示例展示了如何创建一个值不断变化的 [LinearProgressIndicator]。切换开关时，[LinearProgressIndicator] 会使用确定型的值。具体说明参见：https://m3.material.io/components/progress-indicators/overview

{@macro material_ui.dartpad_guide}

{@example /example/lib/progress_indicator/linear_progress_indicator.1.dart#body}

</callout-box>

{@macro material_ui.ProgressIndicator.AnimationSynchronization}

有关这一主题的示例，请参阅 [CircularProgressIndicator] 的文档。

另请参阅：

- [CircularProgressIndicator]，沿圆弧显示进度。
- [RefreshIndicator]，当底层的垂直可滚动组件被过度滚动时，会自动显示一个 [CircularProgressIndicator]。
- <https://material.io/design/components/progress-indicators.html#linear-progress-indicators>

## 构造函数

### new

```dart
const LinearProgressIndicator({
  super.key,
  double? value,
  Color? backgroundColor,
  Color? color,
  Animation<Color?>? valueColor,
  double? minHeight,
  String? semanticsLabel,
  String? semanticsValue,
  BorderRadiusGeometry? borderRadius,
  Color? stopIndicatorColor,
  double? stopIndicatorRadius,
  double? trackGap,
  bool? year2023,
  AnimationController? controller,
})
```

创建一个线性进度指示器。

{@macro material_ui.ProgressIndicator.ProgressIndicator}

## 静态属性

### defaultAnimationDuration

不确定型动画完成一个完整周期所需的默认持续时间。

当组件因为没有（直接或通过 [ProgressIndicatorTheme]）提供 [controller] 而创建自己的 [AnimationController] 时，会使用此持续时间。

## 实例属性

### backgroundColor

override
无设置器
{@template material_ui.LinearProgressIndicator.trackColor}
线性指示器所填充的轨道的颜色。

如果 [LinearProgressIndicator.backgroundColor] 为空，则使用环境中的 [ProgressIndicatorThemeData.linearTrackColor]。如果该值也为空，则使用环境主题的 [ColorScheme.background] 来绘制轨道。
{@endtemplate}

### borderRadius

指示器和轨道两者的边框圆角半径。

如果为空，则使用 [ProgressIndicatorThemeData.borderRadius]。如果该值也为空，则默认半径为 2，呈现为圆角形状和圆角指示器。如果 [ThemeData.useMaterial3] 为 false，则默认为 [BorderRadius.zero]，呈现为矩形形状和矩形指示器。

### controller

{@template material_ui.ProgressIndicator.controller}
一个可选的 [AnimationController]，用于控制此不确定型进度指示器的动画。

此控制器仅在指示器为不确定型时使用（即 [value] 为空时）。如果此属性非空，则 [value] 必须为空。

该控制器的值应当是从 0.0 到 1.0 的线性递进，表示不确定型动画的一个完整周期。

如果此控制器为空（且 [value] 也为空），则组件会查找 [ProgressIndicatorThemeData.controller]。如果该值也为空，则组件会创建并管理自己的内部 [AnimationController]，以驱动默认的不确定型动画。
{@endtemplate}

另请参阅：

- [LinearProgressIndicator.defaultAnimationDuration]，不确定型动画完成一个完整周期的默认持续时间。

### minHeight

{@template material_ui.LinearProgressIndicator.minHeight}
用于绘制线性指示器的线条的最小高度。

如果 [LinearProgressIndicator.minHeight] 为空，则使用环境中的 [ProgressIndicatorThemeData.linearMinHeight]。如果该值也为空，则使用 4dp。
{@endtemplate}

### stopIndicatorColor

停止指示器的颜色。

如果 [year2023] 为 true 或 [ThemeData.useMaterial3] 为 false，则不会绘制停止指示器。

如果为空，则使用 [ProgressIndicatorThemeData.stopIndicatorColor]。如果该值也为空，则使用 [ColorScheme.primary]。

### stopIndicatorRadius

停止指示器的半径。

如果 [year2023] 为 true 或 [ThemeData.useMaterial3] 为 false，则不会绘制停止指示器。

将 [stopIndicatorRadius] 设置为 0 可隐藏停止指示器。

如果为空，则使用 [ProgressIndicatorThemeData.stopIndicatorRadius]。如果该值也为空，则默认为 2。

### trackGap

指示器与轨道之间的间距。

如果 [year2023] 为 true 或 [ThemeData.useMaterial3] 为 false，则不会绘制轨道间距。

将 [trackGap] 设置为 0 可隐藏轨道间距。

如果为空，则使用 [ProgressIndicatorThemeData.trackGap]。如果该值也为空，则默认为 4。

### year2023

如果为 true，则 [LinearProgressIndicator] 会使用 2023 版 Material Design 3 外观。

如果为空，则使用 [ProgressIndicatorThemeData.year2023]。如果该值也为空，则默认为 true。

如果将此项设置为 false，则 [LinearProgressIndicator] 会使用 2023 年 12 月推出的最新 Material Design 3 外观。

如果 [ThemeData.useMaterial3] 为 false，则忽略此属性。
