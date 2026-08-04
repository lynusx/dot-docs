---
title: RenderSliverCrossAxisGroup
slug: RenderSliverCrossAxisGroup-class
---

A sliver that places multiple sliver children in a linear array along the cross axis.

Since the extent of the viewport in the cross axis direction is finite, this extent will be divided up and allocated to the children slivers.

The algorithm for dividing up the cross axis extent is as follows. Every widget has a [SliverPhysicalParentData.crossAxisFlex] value associated with them. First, lay out all of the slivers with flex of 0 or null, in which case the slivers themselves will figure out how much cross axis extent to take up. For example, [SliverConstrainedCrossAxis] is an example of a widget which sets its own flex to 0. Then [RenderSliverCrossAxisGroup] will divide up the remaining space to all the remaining children proportionally to each child's flex factor. By default, children of [SliverCrossAxisGroup] are setup to have a flex factor of 1, but a different flex factor can be specified via the [SliverCrossAxisExpanded] widgets.

