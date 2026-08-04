---
title: SliverPhysicalParentData
slug: SliverPhysicalParentData-class
---

Parent data structure used by parents of slivers that position their children using absolute coordinates.

For example, used by [RenderViewport].

This data structure is optimized for fast painting, at the cost of requiring additional work during layout when the children change their offsets. It is best used by parents that expect to have few children, especially if those children will themselves be very tall relative to the parent.

## 实例属性

### crossAxisFlex
The [crossAxisFlex] factor to use for this sliver child.

If used outside of a [SliverCrossAxisGroup] widget, this value has no meaning.

If null or zero, the child is inflexible and determines its own size in the cross axis. If non-zero, the amount of space the child can occupy in the cross axis is determined by dividing the free space (after placing the inflexible children) according to the flex factors of the flexible children.

This value is only used by the [SliverCrossAxisGroup] widget to determine how to allocate its [SliverConstraints.crossAxisExtent] to its children.

See also:

- [SliverCrossAxisGroup], which lays out multiple slivers along the cross axis direction.

### paintOffset
The position of the child relative to the parent.

This is the distance from the top left visible corner of the parent to the top left visible corner of the sliver.

## 实例方法

### applyPaintTransform

```dart
void applyPaintTransform(Matrix4 transform)
```

Apply the [paintOffset] to the given [transform].

Used to implement [RenderObject.applyPaintTransform] by slivers that use [SliverPhysicalParentData].

