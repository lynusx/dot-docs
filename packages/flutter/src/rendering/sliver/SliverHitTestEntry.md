---
title: SliverHitTestEntry
slug: SliverHitTestEntry-class
---

A hit test entry used by [RenderSliver].

The coordinate system used by this hit test entry is relative to the [AxisDirection] of the target sliver.

## 构造函数

### new

```dart
SliverHitTestEntry(
  T target, {
  required double mainAxisPosition,
  required double crossAxisPosition,
})
```

Creates a sliver hit test entry.

## 实例属性

### crossAxisPosition
The distance to the hit point in the axis opposite the [SliverConstraints.axis].

If the cross axis is horizontal (i.e. the [SliverConstraints.axisDirection] is either [AxisDirection.down] or [AxisDirection.up]), then the [crossAxisPosition] is a distance from the left edge of the sliver. If the cross axis is vertical (i.e. the [SliverConstraints.axisDirection] is either [AxisDirection.right] or [AxisDirection.left]), then the [crossAxisPosition] is a distance from the top edge of the sliver.

This is always a distance from the left or top of the parent, never a distance from the right or bottom.

### mainAxisPosition
The distance in the [AxisDirection] from the edge of the sliver's painted area (as given by the [SliverConstraints.scrollOffset]) to the hit point. This can be an unusual direction, for example in the [AxisDirection.up] case this is a distance from the _bottom_ of the sliver's painted area.

