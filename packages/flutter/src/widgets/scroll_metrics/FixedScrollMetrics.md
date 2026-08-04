---
title: FixedScrollMetrics
slug: FixedScrollMetrics-class
---

An immutable snapshot of values associated with a [Scrollable] viewport.

For details, see [ScrollMetrics], which defines this object's interfaces.

{@tool dartpad}
This sample shows how a [ScrollMetricsNotification] is dispatched when the [ScrollMetrics] changed as a result of resizing the [Viewport]. Press the floating action button to increase the scrollable window's size.

** See code in examples/api/lib/widgets/scroll_position/scroll_metrics_notification.0.dart **
{@end-tool}

## 构造函数

### new

```dart
FixedScrollMetrics({
  required double? minScrollExtent,
  required double? maxScrollExtent,
  required double? pixels,
  required double? viewportDimension,
  required AxisDirection axisDirection,
  required double devicePixelRatio,
})
```

Creates an immutable snapshot of values associated with a [Scrollable] viewport.

