---
title: SliverConstraints
slug: SliverConstraints-class
---

Immutable layout constraints for [RenderSliver] layout.

The [SliverConstraints] describe the current scroll state of the viewport from the point of view of the sliver receiving the constraints. For example, a [scrollOffset] of zero means that the leading edge of the sliver is visible in the viewport, not that the viewport itself has a zero scroll offset.

## 构造函数

### new

```dart
const SliverConstraints({
  required AxisDirection axisDirection,
  required GrowthDirection growthDirection,
  required ScrollDirection userScrollDirection,
  required double scrollOffset,
  required double precedingScrollExtent,
  required double overlap,
  required double remainingPaintExtent,
  required double crossAxisExtent,
  required AxisDirection crossAxisDirection,
  required double viewportMainAxisExtent,
  required double remainingCacheExtent,
  required double cacheOrigin,
})
```

Creates sliver constraints with the given information.

## 实例属性

### axis
no setter
The axis along which the [scrollOffset] and [remainingPaintExtent] are measured.

### axisDirection
The direction in which the [scrollOffset] and [remainingPaintExtent] increase.

{@tool dartpad}
This sample shows a [CustomScrollView], with [Radio] buttons in the [AppBar.bottom] that change the [AxisDirection] to illustrate different configurations.

** See code in examples/api/lib/painting/axis_direction/axis_direction.0.dart **
{@end-tool}

### cacheOrigin
Where the cache area starts relative to the [scrollOffset].

Slivers that fall into the cache area located before the leading edge and after the trailing edge of the viewport should still render content because they are about to become visible when the user scrolls.

The [cacheOrigin] describes where the [remainingCacheExtent] starts relative to the [scrollOffset]. A cache origin of 0 means that the sliver does not have to provide any content before the current [scrollOffset]. A [cacheOrigin] of -250.0 means that even though the first visible part of the sliver will be at the provided [scrollOffset], the sliver should render content starting 250.0 before the [scrollOffset] to fill the cache area of the viewport.

The [cacheOrigin] is always negative or zero and will never exceed -[scrollOffset]. In other words, a sliver is never asked to provide content before its zero [scrollOffset].

See also:

- [RenderViewport.cacheExtent] for a description of a viewport's cache area.

### crossAxisDirection
The direction in which children should be placed in the cross axis.

Typically used in vertical lists to describe whether the ambient [TextDirection] is [TextDirection.rtl] or [TextDirection.ltr].

### crossAxisExtent
The number of pixels in the cross-axis.

For a vertical list, this is the width of the sliver.

### growthDirection
The direction in which the contents of slivers are ordered, relative to the [axisDirection].

For example, if the [axisDirection] is [AxisDirection.up], and the [growthDirection] is [GrowthDirection.forward], then an alphabetical list will have A at the bottom, then B, then C, and so forth, with Z at the top, with the bottom of the A at scroll offset zero, and the top of the Z at the highest scroll offset.

If a viewport has an overall [AxisDirection] of [AxisDirection.down], then slivers above the absolute zero offset will have an axis of [AxisDirection.up] and a growth direction of [GrowthDirection.reverse], while slivers below the absolute zero offset will have the same axis direction as the viewport and a growth direction of [GrowthDirection.forward]. (The slivers with a reverse growth direction still see only positive scroll offsets; the scroll offsets are reversed as well, with zero at the absolute zero point, and positive numbers going away from there.)

Normally, the absolute zero offset is determined by the viewport's [RenderViewport.center] and [RenderViewport.anchor] properties.

{@macro flutter.rendering.GrowthDirection.sample}

### normalizedGrowthDirection
no setter
Return what the [growthDirection] would be if the [axisDirection] was either [AxisDirection.down] or [AxisDirection.right].

This is the same as [growthDirection] unless the [axisDirection] is either [AxisDirection.up] or [AxisDirection.left], in which case it is the opposite growth direction.

This can be useful in combination with [axis] to view the [axisDirection] and [growthDirection] in different terms.

### overlap
The number of pixels from where the pixels corresponding to the [scrollOffset] will be painted up to the first pixel that has not yet been painted on by an earlier sliver, in the [axisDirection].

For example, if the previous sliver had a [SliverGeometry.paintExtent] of 100.0 pixels but a [SliverGeometry.layoutExtent] of only 50.0 pixels, then the [overlap] of this sliver will be 50.0.

This is typically ignored unless the sliver is itself going to be pinned or floating and wants to avoid doing so under the previous sliver.

### precedingScrollExtent
{@template flutter.rendering.SliverConstraints.precedingScrollExtent}
The scroll distance that has been consumed by all [RenderSliver]s that came before this [RenderSliver].

# Edge Cases

[RenderSliver]s often lazily create their internal content as layout occurs, e.g., [SliverList]. In this case, when [RenderSliver]s exceed the viewport, their children are built lazily, and the [RenderSliver] does not have enough information to estimate its total extent, [precedingScrollExtent] will be [double.infinity] for all [RenderSliver]s that appear after the lazily constructed child. This is because a total [SliverGeometry.scrollExtent] cannot be calculated unless all inner children have been created and sized, or the number of children and estimated extents are provided. The infinite [SliverGeometry.scrollExtent] will become finite as soon as enough information is available to estimate the overall extent of all children within the given [RenderSliver].

[RenderSliver]s may legitimately be infinite, meaning that they can scroll content forever without reaching the end. For any [RenderSliver]s that appear after the infinite [RenderSliver], the [precedingScrollExtent] will be [double.infinity].
{@endtemplate}

### remainingCacheExtent
Describes how much content the sliver should provide starting from the [cacheOrigin].

Not all content in the [remainingCacheExtent] will be visible as some of it might fall into the cache area of the viewport.

Each sliver should start laying out content at the [cacheOrigin] and try to provide as much content as the [remainingCacheExtent] allows.

The [remainingCacheExtent] is always larger or equal to the [remainingPaintExtent]. Content, that falls in the [remainingCacheExtent], but is outside of the [remainingPaintExtent] is currently not visible in the viewport.

See also:

- [RenderViewport.cacheExtent] for a description of a viewport's cache area.

### remainingPaintExtent
The number of pixels of content that the sliver should consider providing. (Providing more pixels than this is inefficient.)

The actual number of pixels provided should be specified in the [RenderSliver.geometry] as [SliverGeometry.paintExtent].

This value may be infinite, for example if the viewport is an unconstrained [RenderShrinkWrappingViewport].

This value may be 0.0, for example if the sliver is scrolled off the bottom of a downwards vertical viewport.

### scrollOffset
{@template flutter.rendering.SliverConstraints.scrollOffset}
The scroll offset, in this sliver's coordinate system, that corresponds to the earliest visible part of this sliver in the [AxisDirection] if [SliverConstraints.growthDirection] is [GrowthDirection.forward] or in the opposite [AxisDirection] direction if [SliverConstraints.growthDirection] is [GrowthDirection.reverse].

For example, if [AxisDirection] is [AxisDirection.down] and [SliverConstraints.growthDirection] is [GrowthDirection.forward], then scroll offset is the amount the top of the sliver has been scrolled past the top of the viewport.

This value is typically used to compute whether this sliver should still protrude into the viewport via [SliverGeometry.paintExtent] and [SliverGeometry.layoutExtent] considering how far the beginning of the sliver is above the beginning of the viewport.

For slivers whose top is not past the top of the viewport, the [scrollOffset] is `0` when [AxisDirection] is [AxisDirection.down] and [SliverConstraints.growthDirection] is [GrowthDirection.forward]. The set of slivers with [scrollOffset] `0` includes all the slivers that are below the bottom of the viewport.

[SliverConstraints.remainingPaintExtent] is typically used to accomplish the same goal of computing whether scrolled out slivers should still partially 'protrude in' from the bottom of the viewport.

Whether this corresponds to the beginning or the end of the sliver's contents depends on the [SliverConstraints.growthDirection].
{@endtemplate}

### userScrollDirection
The direction in which the user is attempting to scroll, relative to the [axisDirection] and [growthDirection].

For example, if [growthDirection] is [GrowthDirection.forward] and [axisDirection] is [AxisDirection.down], then a [ScrollDirection.reverse] means that the user is scrolling down, in the positive [scrollOffset] direction.

If the _user_ is not scrolling, this will return [ScrollDirection.idle] even if there is (for example) a [ScrollActivity] currently animating the position.

This is used by some slivers to determine how to react to a change in scroll offset. For example, [RenderSliverFloatingPersistentHeader] will only expand a floating app bar when the [userScrollDirection] is in the positive scroll offset direction.

{@macro flutter.rendering.ScrollDirection.sample}

### viewportMainAxisExtent
The number of pixels the viewport can display in the main axis.

For a vertical list, this is the height of the viewport.

## 实例方法

### asBoxConstraints

```dart
BoxConstraints asBoxConstraints({
  double minExtent = 0.0,
  double maxExtent = double.infinity,
  double? crossAxisExtent,
})
```

Returns [BoxConstraints] that reflects the sliver constraints.

The `minExtent` and `maxExtent` are used as the constraints in the main axis. If non-null, the given `crossAxisExtent` is used as a tight constraint in the cross axis. Otherwise, the [crossAxisExtent] from this object is used as a constraint in the cross axis.

Useful for slivers that have [RenderBox] children.

### copyWith

```dart
SliverConstraints copyWith({
  AxisDirection? axisDirection,
  GrowthDirection? growthDirection,
  ScrollDirection? userScrollDirection,
  double? scrollOffset,
  double? precedingScrollExtent,
  double? overlap,
  double? remainingPaintExtent,
  double? crossAxisExtent,
  AxisDirection? crossAxisDirection,
  double? viewportMainAxisExtent,
  double? remainingCacheExtent,
  double? cacheOrigin,
})
```

Creates a copy of this object but with the given fields replaced with the new values.

