---
title: ScrollMetricsNotification
slug: ScrollMetricsNotification-class
---

一个通知：某个可滚动组件的 [ScrollMetrics] 已发生变化。

例如，当可滚动组件的内容发生改变，使其变大或变小时，会分发此通知。类似地，如果窗口或父组件的尺寸发生变化，可滚动组件也可以借此通知这些尺寸上的变化。

上述行为通常不会触发 [ScrollNotification] 事件，因此该通知适用于监听并非由用户滚动引起的 [ScrollMetrics] 变化。

{@tool dartpad}
本示例展示了当 `windowSize` 发生变化时，[ScrollMetricsNotification] 是如何被分发的。点击悬浮操作按钮可增大可滚动窗口的尺寸。

** See code in examples/api/lib/widgets/scroll_position/scroll_metrics_notification.0.dart **
{@end-tool}

## 构造函数

### new

```dart
ScrollMetricsNotification({
  required ScrollMetrics metrics,
  required BuildContext context,
})
```

创建一个通知：该可滚动组件的 [ScrollMetrics] 已发生变化。

## 实例属性

### context

触发此通知的组件的 build context。

例如，可以借此找到该可滚动组件的 render object，以确定视口的尺寸。

### metrics

对可滚动组件 [ScrollMetrics] 的描述。

## 实例方法

### asScrollUpdate

```dart
ScrollUpdateNotification asScrollUpdate()
```

将此通知转换为一个 [ScrollNotification]。

这样就可以将其用于 [ScrollNotificationPredicate]。
