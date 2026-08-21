---
title: ProgressIndicator
slug: ProgressIndicator-class
---

Material Design 进度指示器的基类。

此组件不能被直接实例化。要使用线性进度指示器，请参阅 [LinearProgressIndicator]；要使用圆形进度指示器，请参阅 [CircularProgressIndicator]。

另请参阅：

- <https://material.io/components/progress-indicators>

## 构造函数

### new

```dart
const ProgressIndicator({
  super.key,
  double? value,
  Color? backgroundColor,
  Color? color,
  Animation<Color?>? valueColor,
  String? semanticsLabel,
  String? semanticsValue,
})
```

创建一个进度指示器。

{@template material_ui.ProgressIndicator.ProgressIndicator}
[value] 参数可以为空，表示不确定型进度指示器；也可以是介于 0.0 到 1.0 之间的非空值，表示确定型进度指示器。

## 无障碍功能

[semanticsLabel] 可用于向屏幕阅读软件说明此进度条的用途。[semanticsValue] 属性可用于确定型进度指示器，以表明已完成的进度。
{@endtemplate}

## 实例属性

### backgroundColor

进度指示器的背景颜色。

具体如何实现由子类决定，视具体使用场景而定。详情请参阅子类的文档。

### color

{@template material_ui.progress_indicator.ProgressIndicator.color}
进度指示器的颜色。

此属性仅在 [ProgressIndicator.valueColor] 为空时使用。如果 [ProgressIndicator.color] 也为空，则使用环境中的 [ProgressIndicatorThemeData.color]。如果该值也为空，则默认使用当前主题的 [ColorScheme.primary]。
{@endtemplate}

### semanticsLabel

{@template material_ui.progress_indicator.ProgressIndicator.semanticsLabel}
此进度指示器的 [SemanticsProperties.label]。

此值表明进度条的用途，屏幕阅读器会读出该值，以说明此进度指示器的用途。
{@endtemplate}

### semanticsValue

{@template material_ui.progress_indicator.ProgressIndicator.semanticsValue}
此进度指示器的 [SemanticsProperties.value]。

屏幕阅读软件会将此值与 [semanticsLabel] 结合使用以识别该组件，此属性主要用于确定型进度指示器，用来播报当前的完成进度。

对于确定型进度指示器，此值默认为 [ProgressIndicator.value] 的百分比表示形式，即 `0.1` 会变为 “10%”。
{@endtemplate}

### value

如果非空，则为此进度指示器的值。

值为 0.0 表示没有进度，1.0 表示进度已完成。该值会被限制在 0.0 到 1.0 的范围内。

如果为空，则此进度指示器为不确定型，即指示器会显示一个预定的动画，而不表明实际已完成多少进度。

### valueColor

进度指示器的颜色，以动画值的形式表示。

如果为空，则进度指示器使用 [color] 渲染。如果该值也为空，则使用环境中的 [ProgressIndicatorThemeData.color]。如果该值也为空，则默认使用当前主题的 [ColorScheme.primary]。
