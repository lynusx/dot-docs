---
title: Tooltip
slug: Tooltip-class
---

Material Design 风格的工具提示。

工具提示提供文本标签，用于帮助解释按钮或其他用户界面操作的功能。用 [Tooltip] 组件包裹按钮，并提供一段消息文本，长按该组件时便会显示该消息。

许多组件（如 [IconButton]、[FloatingActionButton] 和 [PopupMenuButton]）都有一个 `tooltip` 属性，当该属性非空时，会使组件在构建时包含一个 [Tooltip]。

工具提示通过为组件提供文本表示形式，来提升可视化组件的无障碍性，例如可供屏幕阅读器朗读。

可在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=EeEfD5fI-5Q)了解 [Tooltip] 的更多信息。

<callout-box>

此示例展示了一个以 [Text] 作为子组件的基础 [Tooltip]。[message] 包含了标签内容，当鼠标悬停在 Tooltip 包裹的子组件上（在 Web 或桌面端）时会显示该消息。在移动端，则是在组件被长按时显示工具提示。

由于其环境中的 [TooltipThemeData.preferBelow] 为 false（参见 [MaterialApp.theme] 的用法），此工具提示默认会显示在 [Text] 上方而不是下方。建议设置这项主题数据，以避免手指或光标遮挡工具提示。设置这项主题数据的其他方式包括：

- [Theme.data]、[ThemeData.tooltipTheme]
- [TooltipTheme.data]

也可以直接通过 [Tooltip.preferBelow] 在每个工具提示上单独设置。

{@macro material_ui.dartpad_guide}

{@example /example/lib/tooltip/tooltip.0.dart#body}

</callout-box>

<callout-box>

此示例涵盖了 Tooltip 中大部分可用属性。`decoration` 用于为 Tooltip 添加渐变和圆角（borderRadius）。`constraints` 用于设置 Tooltip 的最小宽度。`preferBelow` 为 true，表示工具提示优先显示在 [Tooltip] 子组件的下方；但如果组件下方空间不足，也可能改为显示在上方。`textStyle` 用于设置"message"的字体大小。`showDuration` 接受一个 Duration，用于在长按释放或鼠标指针移出子组件后，继续显示消息的时长。`waitDuration` 接受一个 Duration，表示鼠标指针需要在子组件上悬停多久才会显示工具提示。

{@macro material_ui.dartpad_guide}

{@example /example/lib/tooltip/tooltip.1.dart#body}

</callout-box>

<callout-box>

此示例展示了一个富文本 [Tooltip]，它指定了 [richMessage] 参数而非 [message] 参数（这两者中只能有一个非空）。可以为 [richMessage] 属性指定任意 [InlineSpan]，包括 [WidgetSpan]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/tooltip/tooltip.2.dart#body}

</callout-box>

<callout-box>

此示例展示了如何通过调用 [TooltipState.ensureTooltipVisible] 函数，配合 [TooltipTriggerMode.manual] 手动显示 [Tooltip]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/tooltip/tooltip.3.dart#body}

</callout-box>

另请参阅：

- <https://material.io/design/components/tooltips.html>
- [TooltipTheme] 或 [ThemeData.tooltipTheme]
- [TooltipVisibility]

## 构造函数

### new

```dart
const Tooltip({
  super.key,
  String? message,
  InlineSpan? richMessage,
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
  bool enableTapToDismiss = true,
  TooltipTriggerMode? triggerMode,
  bool? enableFeedback,
  TooltipTriggeredCallback? onTriggered,
  MouseCursor? mouseCursor,
  bool? ignorePointer,
  TooltipPositionDelegate? positionDelegate,
  Widget? child,
})
```

创建一个工具提示。

默认情况下，工具提示应遵循 [Material 规范](https://material.io/design/components/tooltips.html#spec)。如果未定义可选的构造函数参数，那么在存在 [TooltipTheme] 或在 [ThemeData] 中指定了相应主题时，会使用 [TooltipTheme.of] 提供的值。

构造函数中定义的所有参数都会覆盖默认值，_以及_ [TooltipTheme.of] 中的值。

[message] 和 [richMessage] 中只能有一个非空。

## 静态方法

### dismissAllToolTips

```dart
bool dismissAllToolTips()
```

{@macro flutter.widgets.RawTooltip.dismissAllToolTips}

## 实例属性

### child

树中位于此组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### constraints

约束 [Tooltip] 消息文本的尺寸。

如果为空，则使用环境中 [ThemeData.tooltipTheme] 的 [TooltipThemeData.constraints]。如果该值也为空，则会根据当前平台选取一个默认值。对于桌面平台，默认值为 `BoxConstraints(minHeight: 24.0)`；对于移动平台，默认值为 `BoxConstraints(minHeight: 32.0)`。

### decoration

指定工具提示的形状和背景颜色。

工具提示的形状默认为圆角半径为 4.0 的圆角矩形。如果 [ThemeData.brightness] 为 [Brightness.light]，工具提示默认还会使用不透明度为 90%、颜色为 [Colors.grey]\[700\] 的样式；如果为 [Brightness.dark]，则使用 [Colors.white]。

### enableFeedback

{@macro flutter.widgets.RawTooltip.enableFeedback}

### enableTapToDismiss

{@macro flutter.widgets.RawTooltip.enableTapToDismiss}

### excludeFromSemantics

工具提示的 [message] 或 [richMessage] 是否应从语义树中排除。

默认为 false。工具提示会添加一个 [Semantics] 标签：如果 [Tooltip.message] 非空，则设置为该值；否则设置为 [Tooltip.richMessage] 的纯文本值。如果应用程序打算提供自己的自定义语义标签，请将此属性设置为 true。

### exitDuration

{@macro flutter.widgets.RawTooltip.dismissDelay}

另请参阅：

- [showDuration]，可用于配置触摸事件释放后工具提示保持可见的时长。

### height

[Tooltip] 消息文本的最小高度。

### ignorePointer

此工具提示是否应在命中测试中不可见。

如果未传入值，则除非工具提示使用的是 [richMessage] 而非 [message]，否则指针事件会被忽略。

另请参阅：

- [IgnorePointer]，了解指针事件如何被处理或忽略的更多信息。

### margin

环绕工具提示的空白区域。

定义工具提示的外部 [Container.margin]。默认情况下，较长的工具提示会占满所在窗口的宽度。如果足够长，工具提示也可能占满窗口的高度。此属性可用于定义工具提示与显示窗口边缘之间必须保留多少间距。

如果此属性为空，则使用 [TooltipThemeData.margin]。如果 [TooltipThemeData.margin] 也为空，则默认外边距为四周各 0.0 逻辑像素。

另请参阅：

- [constraints]，可用于为工具提示设置明确的尺寸。

### message

要在工具提示中显示的文本。

[message] 和 [richMessage] 中只能有一个非空。

### mouseCursor

鼠标指针进入或悬停在此组件上时使用的光标。

如果此属性为空，则使用 [MouseCursor.defer]。

### onTriggered

{@macro flutter.widgets.RawTooltip.onTriggered}

### padding

用于内缩 [Tooltip] 消息文本的间距大小。

在移动端，默认水平方向为 16.0 逻辑像素，垂直方向为 4.0 逻辑像素。在桌面端，默认水平方向为 8.0 逻辑像素，垂直方向为 4.0 逻辑像素。

### positionDelegate

{@macro flutter.widgets.RawTooltip.positionDelegate}

### preferBelow

工具提示是否默认显示在组件下方。

如果没有足够的空间按首选方向显示工具提示，则会改为在相反方向显示。

如果此属性为空，则使用 [TooltipThemeData.preferBelow]。如果该值也为空，则默认值为 true。

建议为整个应用程序将 [TooltipThemeData.preferBelow] 设置为 `false`，以避免手指或光标遮挡工具提示。

### richMessage

要在工具提示中显示的富文本。

[message] 和 [richMessage] 中只能有一个非空。

### showDuration

{@macro flutter.widgets.RawTooltip.touchDelay}

另请参阅：

- [exitDuration]，可用于配置悬停时指针消失前的时长。

### textAlign

工具提示消息文本的水平对齐方式。

如果此属性为空，则使用 [TooltipThemeData.textAlign]。如果 [TooltipThemeData.textAlign] 也为空，则默认值为 [TextAlign.start]。

### textStyle

用于工具提示消息文本的样式。

如果为空，则消息的 [TextStyle] 会根据 [ThemeData] 确定。如果 [ThemeData.brightness] 设置为 [Brightness.dark]，则会使用 [ThemeData.textTheme] 的 [TextTheme.bodyMedium] 并搭配 [Colors.white]。否则，如果 [ThemeData.brightness] 设置为 [Brightness.light]，则会使用 [ThemeData.textTheme] 的 [TextTheme.bodyMedium] 并搭配 [Colors.black]。

### triggerMode

{@macro flutter.widgets.RawTooltip.triggerMode}

如果此属性为空，则使用 [TooltipThemeData.triggerMode]。如果 [TooltipThemeData.triggerMode] 也为空，则默认模式为 [TooltipTriggerMode.longPress]。

### verticalOffset

组件与所显示工具提示之间的垂直间隙。

当 [preferBelow] 设置为 true 且工具提示有足够空间显示自身时，此属性定义工具提示相对于其对应组件下方定位的垂直间距。否则，工具提示会以给定的偏移量定位在其对应组件的上方。

### waitDuration

{@macro flutter.widgets.RawTooltip.hoverDelay}
