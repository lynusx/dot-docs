---
title: AxisDirection
slug: AxisDirection-enum
---

A direction along either the horizontal or vertical [Axis] in which the origin, or zero position, is determined.

This value relates to the direction in which the scroll offset increases from the origin. This value does not represent the direction of user input that may be modifying the scroll offset, such as from a drag. For the active scrolling direction, see [ScrollDirection].

{@tool dartpad}
This sample shows a [CustomScrollView], with [Radio] buttons in the [AppBar.bottom] that change the [AxisDirection] to illustrate different configurations.

** See code in examples/api/lib/painting/axis_direction/axis_direction.0.dart **
{@end-tool}

See also:

- [ScrollDirection], the direction of active scrolling, relative to the positive scroll offset axis given by an [AxisDirection] and a [GrowthDirection].
- [GrowthDirection], the direction in which slivers and their content are ordered, relative to the scroll offset axis as specified by [AxisDirection].
- [CustomScrollView.anchor], the relative position of the zero scroll offset in a viewport and inflection point for [AxisDirection]s of the same cardinal [Axis].
- [axisDirectionIsReversed], which returns whether traveling along the given axis direction visits coordinates along that axis in numerically decreasing order.

## 枚举值

### up
A direction in the [Axis.vertical] where zero is at the bottom and positive values are above it: `⇈`

Alphabetical content with a [GrowthDirection.forward] would have the A at the bottom and the Z at the top.

For example, the behavior of a [ListView] with [ListView.reverse] set to true would have this axis direction.

See also:

- [axisDirectionIsReversed], which returns whether traveling along the given axis direction visits coordinates along that axis in numerically decreasing order.

### right
A direction in the [Axis.horizontal] where zero is on the left and positive values are to the right of it: `⇉`

Alphabetical content with a [GrowthDirection.forward] would have the A on the left and the Z on the right. This is the ordinary reading order for a horizontal set of tabs in an English application, for example.

For example, the behavior of a [ListView] with [ListView.scrollDirection] set to [Axis.horizontal] would have this axis direction.

See also:

- [axisDirectionIsReversed], which returns whether traveling along the given axis direction visits coordinates along that axis in numerically decreasing order.

### down
A direction in the [Axis.vertical] where zero is at the top and positive values are below it: `⇊`

Alphabetical content with a [GrowthDirection.forward] would have the A at the top and the Z at the bottom. This is the ordinary reading order for a vertical list.

For example, the default behavior of a [ListView] would have this axis direction.

See also:

- [axisDirectionIsReversed], which returns whether traveling along the given axis direction visits coordinates along that axis in numerically decreasing order.

### left
A direction in the [Axis.horizontal] where zero is to the right and positive values are to the left of it: `⇇`

Alphabetical content with a [GrowthDirection.forward] would have the A at the right and the Z at the left. This is the ordinary reading order for a horizontal set of tabs in a Hebrew application, for example.

For example, the behavior of a [ListView] with [ListView.scrollDirection] set to [Axis.horizontal] and [ListView.reverse] set to true would have this axis direction.

See also:

- [axisDirectionIsReversed], which returns whether traveling along the given axis direction visits coordinates along that axis in numerically decreasing order.

