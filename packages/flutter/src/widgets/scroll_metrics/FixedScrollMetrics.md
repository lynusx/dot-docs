---
title: FixedScrollMetrics
slug: FixedScrollMetrics-class
---

与某个 [Scrollable] 视口相关联的一份不可变数值快照。

具体细节参见 [ScrollMetrics]，该对象定义了这些接口。

{@tool dartpad}
本示例展示了当 [Viewport] 因调整大小而导致 [ScrollMetrics] 发生变化时，[ScrollMetricsNotification] 是如何被分发的。点击悬浮操作按钮可增大可滚动窗口的尺寸。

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

创建一份与某个 [Scrollable] 视口相关联的不可变数值快照。
