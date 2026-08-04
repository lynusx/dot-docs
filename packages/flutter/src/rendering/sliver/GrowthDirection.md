---
title: GrowthDirection
slug: GrowthDirection-enum
---

The direction in which a sliver's contents are ordered, relative to the scroll offset axis.

For example, a vertical alphabetical list that is going [AxisDirection.down] with a [GrowthDirection.forward] would have the A at the top and the Z at the bottom, with the A adjacent to the origin, as would such a list going [AxisDirection.up] with a [GrowthDirection.reverse]. On the other hand, a vertical alphabetical list that is going [AxisDirection.down] with a [GrowthDirection.reverse] would have the Z at the top (at scroll offset zero) and the A below it.

{@template flutter.rendering.GrowthDirection.sample}
Most scroll views by default are ordered [GrowthDirection.forward]. Changing the default values of [ScrollView.anchor], [ScrollView.center], or both, can configure a scroll view for [GrowthDirection.reverse].

{@tool dartpad}
This sample shows a [CustomScrollView], with [Radio] buttons in the [AppBar.bottom] that change the [AxisDirection] to illustrate different configurations. The [CustomScrollView.anchor] and [CustomScrollView.center] properties are also set to have the 0 scroll offset positioned in the middle of the viewport, with [GrowthDirection.forward] and [GrowthDirection.reverse] illustrated on either side. The sliver that shares the [CustomScrollView.center] key is positioned at the [CustomScrollView.anchor].

** See code in examples/api/lib/rendering/growth_direction/growth_direction.0.dart **
{@end-tool}
{@endtemplate}

See also:

- [applyGrowthDirectionToAxisDirection], which returns the direction in which the scroll offset increases.

## 枚举值

### forward
This sliver's contents are ordered in the same direction as the [AxisDirection]. For example, a vertical alphabetical list that is going [AxisDirection.down] with a [GrowthDirection.forward] would have the A at the top and the Z at the bottom, with the A adjacent to the origin.

See also:

- [applyGrowthDirectionToAxisDirection], which returns the direction in which the scroll offset increases.

### reverse
This sliver's contents are ordered in the opposite direction of the [AxisDirection].

See also:

- [applyGrowthDirectionToAxisDirection], which returns the direction in which the scroll offset increases.

