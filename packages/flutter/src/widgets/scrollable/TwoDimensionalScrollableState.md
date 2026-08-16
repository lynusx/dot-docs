---
title: TwoDimensionalScrollableState
slug: TwoDimensionalScrollableState-class
---

[TwoDimensionalScrollable] 组件的 State 对象。

要操控内部某个 [Scrollable] 组件的滚动位置，可使用从 [verticalScrollable] 或 [horizontalScrollable] 属性获取的对象。

要在 [TwoDimensionalScrollable] 组件滚动时获得通知，可使用 [NotificationListener] 来监听 [ScrollNotification]。由于只有一个 viewport，两个轴的 viewport 深度是相同的，因此应通过通知所提供 [ScrollMetrics] 的 [Axis] 来区分它们。

## 实例属性

### horizontalScrollable

无 setter
水平轴的 [ScrollableState]。

可通过调用 [TwoDimensionalScrollable.of] 访问。

另外，也可以通过为 `axis` 参数提供 [Axis.horizontal] 来使用 [Scrollable.of]。

### verticalScrollable

无 setter
垂直轴的 [ScrollableState]。

可通过调用 [TwoDimensionalScrollable.of] 访问。

另外，也可以通过为 `axis` 参数提供 [Axis.vertical] 来使用 [Scrollable.of]。
