---
title: RawTooltip
slug: RawTooltip-class
---

一个包裹子组件的组件，用于响应用户交互（例如悬停或长按）而显示一个提供信息的浮层。

提示框（tooltip）通过显示文本标签或简短描述来提供必要的上下文，以解释按钮或其他用户界面元素的功能。

提示框可以通过以下几种方式触发：

- 将鼠标指针悬停在组件上。
- 通过触摸交互触发，例如长按或点击，具体取决于 [triggerMode] 的配置。
- 手动触发，调用 [RawTooltipState.ensureTooltipVisible]。

另请参阅：

- [Tooltip]，一个带 Material 主题的 [RawTooltip]。

{@tool dartpad}
此示例展示了如何通过调用 [TooltipState.ensureTooltipVisible] 函数，用 [TooltipTriggerMode.manual] 手动显示 [RawTooltip]。

** See code in examples/api/lib/widgets/raw_tooltip/raw_tooltip.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const RawTooltip({
  Key? key,
  required String? semanticsTooltip,
  required TooltipComponentBuilder tooltipBuilder,
  Duration hoverDelay = Duration.zero,
  Duration touchDelay = const Duration(milliseconds: 1500),
  Duration dismissDelay = const Duration(milliseconds: 100),
  bool enableTapToDismiss = true,
  TooltipTriggerMode triggerMode = TooltipTriggerMode.longPress,
  bool enableFeedback = true,
  TooltipTriggeredCallback? onTriggered,
  AnimationStyle animationStyle = _kDefaultAnimationStyle,
  TooltipPositionDelegate? positionDelegate,
  bool ignorePointer = false,
  required Widget child,
})
```

创建一个原始（raw）提示框。

[semanticsTooltip]、[tooltipBuilder] 和 [child] 参数是必需的。

## 静态方法

### dismissAllToolTips

```dart
bool dismissAllToolTips()
```

{@template flutter.widgets.RawTooltip.dismissAllToolTips}
关闭当前屏幕上显示的所有提示框，包括鼠标光标当前正悬停其上的那些。

如果此方法成功关闭了至少一个提示框，则返回 true；如果当前没有显示任何提示框，则返回 false。
{@endtemplate}

## 实例属性

### animationStyle

用于覆盖显示和隐藏提示框动画的曲线和时长。

如果提供了 [AnimationStyle.duration]，它会被用来覆盖显示提示框动画的时长；如果为 null，默认为 150ms。

如果提供了 [AnimationStyle.curve]，它会被用来覆盖显示提示框动画的曲线；如果为 null，默认为 [Curves.fastOutSlowIn]。

如果提供了 [AnimationStyle.reverseDuration]，它会被用来覆盖隐藏提示框动画的时长；如果为 null，默认为 75ms。

如果提供了 [AnimationStyle.reverseCurve]，它会被用来覆盖隐藏提示框动画的曲线；如果为 null，则会使用与显示提示框动画相同的曲线。

要禁用提示框的显示/隐藏动画，请使用 [AnimationStyle.noAnimation]。

### child

树中位于该组件之下的组件。

当用户悬停在此子组件上时，会显示 [tooltipBuilder] 返回的组件。

{@macro flutter.widgets.ProxyWidget.child}

### dismissDelay

{@template flutter.widgets.RawTooltip.dismissDelay}
指针必须停止悬停在提示框组件上多长时间后，提示框才会被隐藏。

默认为 100 毫秒。
{@endtemplate}

另请参阅：

- [touchDelay]，它允许配置触摸事件释放后提示框保持可见的时长。

### enableFeedback

{@template flutter.widgets.RawTooltip.enableFeedback}
提示框是否应提供声音和/或触觉反馈。

例如，在启用反馈的情况下，Android 上点击会产生点击音效，长按会产生短暂振动。

为 null 时，默认值为 true。

另请参阅：

- [Feedback]，了解如何为某些操作提供平台特定的反馈。
  {@endtemplate}

### enableTapToDismiss

{@template flutter.widgets.RawTooltip.enableTapToDismiss}
提示框是否可以通过点击关闭。

默认值为 true。
{@endtemplate}

### hoverDelay

{@template flutter.widgets.RawTooltip.hoverDelay}
指针必须在提示框组件上悬停多长时间后，提示框才会显示。

默认为 0 毫秒（悬停后提示框立即显示）。
{@endtemplate}

### ignorePointer

提示框是否应对命中测试不可见。

默认为 false。

另请参阅：

- [IgnorePointer]，了解指针事件是如何被处理或忽略的更多信息。

### onTriggered

{@template flutter.widgets.RawTooltip.onTriggered}
当 [RawTooltip] 通过程序调用、点击或长按被触发时调用。

当 [triggerMode] 为 [TooltipTriggerMode.tap] 时，提示框在点击后触发；当 [triggerMode] 为 [TooltipTriggerMode.longPress] 时，提示框在长按后触发。

用鼠标指针悬停在提示框上不会触发此回调。

另请参阅：

- [TooltipTriggerMode]，它定义了触发提示框的各种不同方式。
  {@endtemplate}

### positionDelegate

{@template flutter.widgets.RawTooltip.positionDelegate}
一个用于计算提示框应放置位置的自定义位置 delegate 函数。

如果提供了此函数，调用时会传入一个包含定位提示框所需全部信息的 [TooltipPositionContext]。该函数应返回一个 [Offset]，指示在最近的 [Overlay] 中应将提示框放置在何处。

这使得诸如左/右定位或其他任意定位逻辑等自定义定位方式成为可能。

例如，如果 [Overlay] 占据整个屏幕，返回 [Offset.zero] 会将提示框定位在屏幕左上角。

[TooltipPositionContext] 提供了可用于相对目标/子组件定位提示框的信息。

例如：

```dart
positionDelegate: (TooltipPositionContext context) {
  // Use the context information to position the tooltip to the right of
  // the target.
  return Offset(
    context.target.dx + context.targetSize.width / 2,
    context.target.dy - context.tooltipSize.height / 2,
  );
}
```

如果为 null，则默认使用 [positionDependentBox] 将提示框定位在目标下方并居中对齐。

另请参阅：

- [TooltipPositionContext]，它包含定位所需的参数。
- [TooltipPositionDelegate]，自定义定位所用的函数签名。
  {@endtemplate}

### semanticsTooltip

在提示框的语义化播报中显示的文本。

辅助技术（最常见的是 TalkBack 和 VoiceOver 等屏幕阅读器）会使用此字符串来描述提示框的用途。

提供一个非空字符串会为辅助技术添加一个 [Semantics] 提示框字符串。如果提示框不应有语义描述，必须将此属性显式设为 null。

### tooltipBuilder

构建将在提示框浮层中显示的组件。

`animation` 参数是一个与提示框显示/隐藏动画相对应的 [Animation]。提示框显示时其值从 0.0 变化到 1.0，隐藏时从 1.0 变化到 0.0。

可以借助此动画为提示框创建自定义过渡效果，例如淡入淡出或缩放，方法是用 [FadeTransition] 或 [ScaleTransition] 包裹提示框的内容，并使用提供的 `animation`。

动画的特性（例如时长和曲线）可以通过 [RawTooltip.animationStyle] 属性自定义。

{@tool snippet}
一个常见的用例是让提示框的内容淡入淡出。

```dart
RawTooltip(
  semanticsTooltip: 'An example tooltip',
  tooltipBuilder: (BuildContext context, Animation<double> animation) {
    return FadeTransition(
      opacity: animation,
      child: Container(
        padding: const EdgeInsets.all(8.0),
        color: Colors.grey,
        child: const Text('I am a tooltip!'),
      ),
    );
  },
  child: const Icon(Icons.info),
)
```

{@end-tool}

### touchDelay

{@template flutter.widgets.RawTooltip.touchDelay}
长按释放后（若 triggerMode 为 [TooltipTriggerMode.longPress]）或点击释放后（若 triggerMode 为 [TooltipTriggerMode.tap]），提示框会保持显示的时长。

此属性不影响鼠标指针设备。

默认为 1.5 秒（点击或长按释放后 1.5 秒显示提示框）。
{@endtemplate}

另请参阅：

- [dismissDelay]，它允许配置悬停时指针消失前的时长。

### triggerMode

{@template flutter.widgets.RawTooltip.triggerMode}
将会显示提示框的 [TooltipTriggerMode]。

此属性不影响鼠标设备。将 [triggerMode] 设为 [TooltipTriggerMode.manual] 不会阻止鼠标光标悬停时显示提示框。
{@endtemplate}
