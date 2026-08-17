---
title: ScrollDirection
slug: ScrollDirection-enum
---

滚动的方向，相对于由 [AxisDirection] 和 [GrowthDirection] 给出的正向滚动偏移轴而言。

这与 [GrowthDirection] 类似，但区别在于它多了第三个取值 [idle]，用于表示没有滚动发生的情况。

[RenderSliverFloatingPersistentHeader] 使用此枚举，仅在用户滚动方向与检测到的滚动偏移变化方向相同时才展开。

{@template flutter.rendering.ScrollDirection.sample}
{@tool dartpad}
此示例展示了一个 [CustomScrollView]，其 [AppBar.bottom] 中包含一些 [Radio] 按钮，用于改变 [AxisDirection] 以演示不同的配置。示例中通过 [NotificationListener] 监听 [UserScrollNotification]，该通知会在 [ScrollDirection] 发生变化或停止时触发。

** See code in examples/api/lib/rendering/scroll_direction/scroll_direction.0.dart **
{@end-tool}
{@endtemplate}

另请参阅：

- [AxisDirection]，此枚举的方向性版本（取值为 left、right 等，而不只是水平方向）。
- [GrowthDirection]，Sliver 及其内容的排列方向，相对于 [AxisDirection] 指定的滚动偏移轴而言。
- [UserScrollNotification]，会在 [ScrollDirection] 发生变化时通知监听器。

## 枚举值

### idle

当前没有滚动正在进行。

### forward

滚动正朝滚动偏移的负方向进行。

举例来说，对于所有滚动视图默认方向配置——垂直方向、[AxisDirection.down] 的 [GrowthDirection.forward] 部分——而言，这意味着内容正在向下移动，随着接近零位置而露出更早的内容。

对于这种最常见的情况，可以这样理解：forward（向前）就是"朝向"零位置。

### reverse

滚动正朝滚动偏移的正方向进行。

举例来说，对于所有滚动视图默认方向配置——垂直方向、[AxisDirection.down] 的 [GrowthDirection.forward] 部分——而言，这意味着内容正在向上移动，露出更靠后的内容。

对于这种最常见的情况，可以这样理解：这是在反向，或者说远离零位置。
