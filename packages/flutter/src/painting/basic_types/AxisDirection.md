---
title: AxisDirection
slug: AxisDirection-enum
---

水平或垂直 [Axis] 上的一个方向，用于确定原点（即零位置）。

此值与滚动偏移量从原点增大的方向有关。此值不表示可能正在修改滚动偏移量的用户输入方向（例如拖动）。要获取当前活跃的滚动方向，请参阅 [ScrollDirection]。

{@tool dartpad}
此示例展示了一个 [CustomScrollView]，其 [AppBar.bottom] 中带有 [Radio] 按钮，可以更改 [AxisDirection] 以演示不同的配置。

** See code in examples/api/lib/painting/axis_direction/axis_direction.0.dart **
{@end-tool}

另请参阅：

- [ScrollDirection]，当前活跃的滚动方向，相对于由 [AxisDirection] 和 [GrowthDirection] 给定的正向滚动偏移轴。
- [GrowthDirection]，slivers 及其内容的排列方向，相对于 [AxisDirection] 指定的滚动偏移轴。
- [CustomScrollView.anchor]，视口中零滚动偏移量的相对位置，以及同一基本 [Axis] 下不同 [AxisDirection] 的反转点。
- [axisDirectionIsReversed]，返回沿给定轴方向移动时，是否按数值递减的顺序访问该轴上的坐标。

## 枚举值

### up

[Axis.vertical] 上的一个方向，零位于底部，正值位于其上方：`⇈`

按字母顺序排列且方向为 [GrowthDirection.forward] 的内容，A 会在底部，Z 会在顶部。

例如，将 [ListView.reverse] 设为 true 时，[ListView] 的行为就是这种轴方向。

另请参阅：

- [axisDirectionIsReversed]，返回沿给定轴方向移动时，是否按数值递减的顺序访问该轴上的坐标。

### right

[Axis.horizontal] 上的一个方向，零位于左侧，正值位于其右侧：`⇉`

按字母顺序排列且方向为 [GrowthDirection.forward] 的内容，A 会在左侧，Z 会在右侧。例如，这是英语应用中一组水平标签页的常规阅读顺序。

例如，将 [ListView.scrollDirection] 设为 [Axis.horizontal] 时，[ListView] 的行为就是这种轴方向。

另请参阅：

- [axisDirectionIsReversed]，返回沿给定轴方向移动时，是否按数值递减的顺序访问该轴上的坐标。

### down

[Axis.vertical] 上的一个方向，零位于顶部，正值位于其下方：`⇊`

按字母顺序排列且方向为 [GrowthDirection.forward] 的内容，A 会在顶部，Z 会在底部。这是纵向列表的常规阅读顺序。

例如，[ListView] 的默认行为就是这种轴方向。

另请参阅：

- [axisDirectionIsReversed]，返回沿给定轴方向移动时，是否按数值递减的顺序访问该轴上的坐标。

### left

[Axis.horizontal] 上的一个方向，零位于右侧，正值位于其左侧：`⇇`

按字母顺序排列且方向为 [GrowthDirection.forward] 的内容，A 会在右侧，Z 会在左侧。例如，这是希伯来语应用中一组水平标签页的常规阅读顺序。

例如，将 [ListView.scrollDirection] 设为 [Axis.horizontal] 且 [ListView.reverse] 设为 true 时，[ListView] 的行为就是这种轴方向。

另请参阅：

- [axisDirectionIsReversed]，返回沿给定轴方向移动时，是否按数值递减的顺序访问该轴上的坐标。
