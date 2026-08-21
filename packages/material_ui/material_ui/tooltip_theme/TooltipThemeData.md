---
title: TooltipThemeData
slug: TooltipThemeData-class
---

为后代 [Tooltip] 组件定义默认属性值。

后代组件使用 [TooltipTheme.of] 获取当前的 [TooltipThemeData] 对象。可以使用 [TooltipThemeData.copyWith] 自定义 [TooltipThemeData] 实例。

通常会通过 [ThemeData.tooltipTheme]，将 [TooltipThemeData] 作为整体 [Theme] 的一部分来指定。

另请参阅：

- [TooltipTheme]，一个为某个子树覆盖工具提示主题的组件。
- [ThemeData.tooltipTheme]，将工具提示主题指定为整体主题的一部分。
- [MaterialApp.theme]，为整个应用指定主题。

## 构造函数

### new

```dart
const TooltipThemeData({
  double? height,
  BoxConstraints? constraints,
  EdgeInsetsGeometry? padding,
  EdgeInsetsGeometry? margin,
  double? verticalOffset,
  bool? preferBelow,
  bool? excludeFromSemantics,
  Decoration? decoration,
  TextStyle? textStyle,
  TextAlign? textAlign,
  Duration? waitDuration,
  Duration? showDuration,
  Duration? exitDuration,
  TooltipTriggerMode? triggerMode,
  bool? enableFeedback,
})
```

创建一组用于配置 [Tooltip] 的属性。

## 静态方法

### lerp

```dart
TooltipThemeData? lerp(
  TooltipThemeData? a,
  TooltipThemeData? b,
  double t,
)
```

在两个工具提示主题之间做线性插值。

如果两个参数均为 null，则返回 null。

{@macro dart.ui.shadow.lerp}

## 实例属性

### constraints

限制 [Tooltip] 消息的尺寸。

### decoration

[Tooltip] 的形状和背景色。

### enableFeedback

工具提示是否应提供声音和/或触觉反馈。

例如，在 Android 上，启用反馈后，点击会产生咔哒声，长按会产生短暂振动。

如果 [Tooltip.enableFeedback] 为 null，将使用此值。如果此值也为 null，默认为 true。

另请参阅：

- [Feedback]，用于为特定操作提供平台特定的反馈。

### excludeFromSemantics

[Tooltip.message] 是否应从语义树中排除。

默认情况下，[Tooltip] 会添加一个取值为 [Tooltip.message] 的 [Semantics] 标签。如果应用打算提供自己的自定义语义标签，请将此属性设置为 true。

### exitDuration

指针必须停止悬停在工具提示所属组件上多长时间后，该工具提示才会被隐藏。

### height

[Tooltip] 消息的最小高度。

### margin

如果提供，指定围绕 [Tooltip] 周围的空白间距量。

### padding

如果提供，指定 [Tooltip] 消息内缩的间距量。

### preferBelow

工具提示默认是否显示在其所属组件的下方。

如果没有足够的空间按首选方向显示工具提示，工具提示将显示在相反的方向。

建议在整个应用中将此值设置为 `false`，以避免手指或光标遮挡工具提示。

### showDuration

工具提示出现后将保持显示的时长。

### textAlign

用于 [Tooltip] 消息的 [TextAlign]。

### textStyle

用于 [Tooltip] 消息的样式。

### triggerMode

用于显示工具提示的 [TooltipTriggerMode]。

### verticalOffset

组件与显示的工具提示之间的垂直间隙。

当 [preferBelow] 设置为 true 且工具提示有足够的空间显示自身时，此属性定义了工具提示会在其对应组件下方定位多大的垂直空间。否则，工具提示会以给定的偏移量定位在其对应组件的上方。

### waitDuration

指针必须悬停在工具提示所属组件上多长时间后，该工具提示才会显示。

## 实例方法

### copyWith

```dart
TooltipThemeData copyWith({
  @Deprecated(
    'Use TooltipThemeData.constraints instead. '
    'This feature was deprecated after v3.30.0-0.1.pre.',
  )
  double? height,
  BoxConstraints? constraints,
  EdgeInsetsGeometry? padding,
  EdgeInsetsGeometry? margin,
  double? verticalOffset,
  bool? preferBelow,
  bool? excludeFromSemantics,
  Decoration? decoration,
  TextStyle? textStyle,
  TextAlign? textAlign,
  Duration? waitDuration,
  Duration? showDuration,
  Duration? exitDuration,
  TooltipTriggerMode? triggerMode,
  bool? enableFeedback,
})
```

创建此对象的一份副本，并用给定的取值替换相应字段。
