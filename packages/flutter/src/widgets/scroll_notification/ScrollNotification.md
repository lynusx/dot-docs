---
title: ScrollNotification
slug: ScrollNotification-class
---

与滚动相关的 [Notification]。

[Scrollable] 组件会将与滚动相关的变化通知给其祖先组件。这些通知具有以下生命周期：

- 一个 [ScrollStartNotification]，表示该组件已开始滚动。
- 零个或多个 [ScrollUpdateNotification]，表示该组件已改变其滚动位置，其间可能穿插零个或多个 [OverscrollNotification]，表示该组件没有改变其滚动位置，因为该改变会导致滚动位置超出其滚动边界。
- 穿插在 [ScrollUpdateNotification] 和 [OverscrollNotification] 之间的，还有零个或多个 [UserScrollNotification]，表示用户改变了滚动的方向。
- 一个 [ScrollEndNotification]，表示该组件已停止滚动。
- 一个 [UserScrollNotification]，其 [UserScrollNotification.direction] 为 [ScrollDirection.idle]。

通知会沿组件树向上冒泡，这意味着某个给定的 [NotificationListener] 会收到所有后代 [Scrollable] 组件发出的通知。若只想关注来自最近的 [Scrollable] 后代的通知，可检查该通知的 [depth] 属性是否为零。

当 [NotificationListener] 收到一次滚动通知时，该监听器所在组件的 build 和 layout 已经完成，因此此时再调用 [State.setState] 来调整该组件的 build 或 layout 已经太迟了。任何试图根据滚动通知去调整 build 或 layout 的做法，都会导致布局滞后一帧，带来糟糕的用户体验。因此，滚动通知主要适用于绘制（paint）效果（因为绘制发生在布局之后）。[GlowingOverscrollIndicator] 和 [Scrollbar] 组件就是使用滚动通知实现绘制效果的例子。

{@tool dartpad}
本示例展示了使用 [ScrollController] 与使用 [ScrollNotification] 类型的 [NotificationListener] 来监听滚动活动之间的区别。切换 [Radio] 按钮可在两者之间切换。使用 [ScrollNotification] 会提供滚动活动的详细信息，以及 [ScrollPosition] 的度量数据，但不会提供滚动位置对象本身；而通过 [ScrollController] 监听，则可以直接访问该位置对象。这两种通知都只会在发生滚动时触发。

** See code in examples/api/lib/widgets/scroll_position/scroll_controller_notification.0.dart **
{@end-tool}

若要根据滚动位置来驱动布局，可以考虑直接监听 [ScrollPosition]（或通过 [ScrollController] 间接监听）。但当给定滚动位置的 [ScrollMetrics] 发生变化时（例如窗口尺寸改变，从而改变了 [Viewport] 的尺寸），这种方式不会发出通知。若要监听滚动度量的变化，请使用 [ScrollMetricsNotification] 类型的 [NotificationListener]。这类通知与 [ScrollNotification] 不同，它并不与滚动这一活动本身相关联，而是与可滚动区域的尺寸相关。

{@tool dartpad}
本示例展示了当 `windowSize` 发生变化时，[ScrollMetricsNotification] 是如何被分发的。点击悬浮操作按钮可增大可滚动窗口的尺寸。

** See code in examples/api/lib/widgets/scroll_position/scroll_metrics_notification.0.dart **
{@end-tool}

## 构造函数

### new

```dart
ScrollNotification({
  required ScrollMetrics metrics,
  required BuildContext? context,
})
```

为子类初始化各字段。

## 实例属性

### context

触发此通知的组件的 build context。

例如，可以借此找到该可滚动组件的 render object，以确定视口的尺寸。

### metrics

对某个 [Scrollable] 内容的描述，有助于对其视口状态进行建模。
