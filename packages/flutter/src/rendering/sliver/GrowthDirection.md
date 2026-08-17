---
title: GrowthDirection
slug: GrowthDirection-enum
---

Sliver 内容的排列方向，相对于滚动偏移量所在的轴而言。

例如，一个按 [AxisDirection.down] 方向、以 [GrowthDirection.forward] 排列的垂直字母表列表，A 会在顶部、Z 会在底部，A 紧邻原点；一个按 [AxisDirection.up] 方向、以 [GrowthDirection.reverse] 排列的列表也是如此。反过来，一个按 [AxisDirection.down] 方向、以 [GrowthDirection.reverse] 排列的垂直字母表列表，Z 会在顶部（滚动偏移量为零处），A 在其下方。

{@template flutter.rendering.GrowthDirection.sample}
大多数滚动视图默认按 [GrowthDirection.forward] 排列。修改 [ScrollView.anchor]、[ScrollView.center]（或两者同时修改）的默认值，可以将滚动视图配置为 [GrowthDirection.reverse]。

{@tool dartpad}
此示例展示了一个 [CustomScrollView]，[AppBar.bottom] 中的 [Radio] 按钮可以切换 [AxisDirection] 以演示不同的配置。[CustomScrollView.anchor] 和 [CustomScrollView.center] 属性也被设置为让滚动偏移量 0 处于视口中间，两侧分别演示 [GrowthDirection.forward] 和 [GrowthDirection.reverse]。与 [CustomScrollView.center] 共享同一个 key 的 sliver 会被定位在 [CustomScrollView.anchor] 处。

** See code in examples/api/lib/rendering/growth_direction/growth_direction.0.dart **
{@end-tool}
{@endtemplate}

另请参阅：

- [applyGrowthDirectionToAxisDirection]，返回滚动偏移量增大的方向。

## 枚举值

### forward

此 sliver 的内容排列方向与 [AxisDirection] 相同。例如，一个按 [AxisDirection.down] 方向、以 [GrowthDirection.forward] 排列的垂直字母表列表，A 会在顶部、Z 会在底部，A 紧邻原点。

另请参阅：

- [applyGrowthDirectionToAxisDirection]，返回滚动偏移量增大的方向。

### reverse

此 sliver 的内容排列方向与 [AxisDirection] 相反。

另请参阅：

- [applyGrowthDirectionToAxisDirection]，返回滚动偏移量增大的方向。
