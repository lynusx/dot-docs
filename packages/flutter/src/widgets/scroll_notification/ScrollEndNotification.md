---
title: ScrollEndNotification
slug: ScrollEndNotification-class
---

一个通知：某个 [Scrollable] 组件已停止滚动。

{@tool dartpad}
本示例展示了如何通过用 [NotificationListener] 监听此通知，触发一次自动滚动，使最后一个部分可见的固定高度列表项对齐显示。类似的效果也可以通过监听 [ScrollController] 的 [ScrollPosition.isScrollingNotifier] 来实现。[ScrollPosition.isScrollingNotifier] 中提供了另一个示例。

** See code in examples/api/lib/widgets/scroll_end_notification/scroll_end_notification.0.dart **
{@end-tool}

{@tool dartpad}
本示例会在某个特殊的“对齐项（aligned item）” sliver 部分可见时（因为它与视口的顶部或底部重叠），将其自动滚动到视口的顶部或底部。与上一个示例不同的是，本示例中单个 sliver 的布局信息是通过 [GlobalKey] 从其 [RenderSliver] 获取的。该示例不依赖于所有列表项具有相同的范围（extent）。

** See code in examples/api/lib/widgets/scroll_end_notification/scroll_end_notification.1.dart **
{@end-tool}
另请参阅：

- [ScrollStartNotification]，表示滚动已经开始。
- [ScrollNotification]，描述该通知的生命周期。

## 构造函数

### new

```dart
ScrollEndNotification({
  required ScrollMetrics metrics,
  required BuildContext? context,
  DragEndDetails? dragDetails,
})
```

创建一个通知：某个 [Scrollable] 组件已停止滚动。

## 实例属性

### dragDetails

如果该 [Scrollable] 是因为拖动结束而停止滚动，此为该次拖动结束的详细信息。

否则为 null。

如果一次拖动结束时仍有残余速度，典型的 [ScrollPhysics] 会启动一次惯性滚动（ballistic scroll），此时 [ScrollEndNotification] 会被延迟到惯性模拟完成之后才发出，届时 [dragDetails] 将为 null。如果残余速度太小不足以触发惯性滚动，[ScrollEndNotification] 将立即被分发，此时 [dragDetails] 将为非 null。
