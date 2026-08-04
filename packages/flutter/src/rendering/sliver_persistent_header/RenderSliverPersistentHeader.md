---
title: RenderSliverPersistentHeader
slug: RenderSliverPersistentHeader-class
---

A base class for slivers that have a [RenderBox] child which scrolls normally, except that when it hits the leading edge (typically the top) of the viewport, it shrinks to a minimum size ([minExtent]).

This class primarily provides helpers for managing the child, in particular:

- [layoutChild], which applies min and max extents and a scroll offset to lay out the child. This is normally called from [performLayout].

- [childExtent], to convert the child's box layout dimensions to the sliver geometry model.

- hit testing, painting, and other details of the sliver protocol.

Subclasses must implement [performLayout], [minExtent], and [maxExtent], and typically also will implement [updateChild].

## 构造函数

### new

```dart
RenderSliverPersistentHeader({
  RenderBox? child,
  OverScrollHeaderStretchConfiguration? stretchConfiguration,
})
```

Creates a sliver that changes its size when scrolled to the start of the viewport.

This is an abstract class; this constructor only initializes the [child].

## 实例属性

### childExtent
no setter
The dimension of the child in the main axis.

### lastOverlapsContent
no setter
The most recent `overlapsContent` passed to [updateChild].

### lastShrinkOffset
no setter
The most recent `shrinkOffset` passed to [updateChild].

### maxExtent
no setter
The biggest that this render object can become, in the main axis direction.

This value should not be based on the child. If it changes, call [markNeedsLayout].

### minExtent
no setter
The smallest that this render object can become, in the main axis direction.

If this is based on the intrinsic dimensions of the child, the child should be measured during [updateChild] and the value cached and returned here. The [updateChild] method will automatically be invoked any time the child changes its intrinsic dimensions.

### stretchConfiguration
Defines the parameters used to execute an [AsyncCallback] when a stretching header over-scrolls.

If [stretchConfiguration] is null then callback is not triggered.

See also:

- [SliverAppBar], which creates a header that can stretched into an overscroll area and trigger a callback function.

## 实例方法

### childMainAxisPosition

```dart
double childMainAxisPosition(covariant RenderObject child)
```

override
Returns the distance from the leading _visible_ edge of the sliver to the side of the child closest to that edge, in the scroll axis direction.

For example, if the [constraints] describe this sliver as having an axis direction of [AxisDirection.down], then this is the distance from the top of the visible portion of the sliver to the top of the child. If the child is scrolled partially off the top of the viewport, then this will be negative. On the other hand, if the [constraints] describe this sliver as having an axis direction of [AxisDirection.up], then this is the distance from the bottom of the visible portion of the sliver to the bottom of the child. In both cases, this is the direction of increasing [SliverConstraints.scrollOffset].

Calling this when the child is not visible is not valid.

The argument must be the value of the [child] property.

This must be implemented by [RenderSliverPersistentHeader] subclasses.

If there is no child, this should return 0.0.

### layoutChild

```dart
void layoutChild(
  double scrollOffset,
  double maxExtent, {
  bool overlapsContent = false,
})
```

Lays out the [child].

This is called by [performLayout]. It applies the given `scrollOffset` (which need not match the offset given by the [constraints]) and the `maxExtent` (which need not match the value returned by the [maxExtent] getter).

The `overlapsContent` argument is passed to [updateChild].

### updateChild

```dart
void updateChild(double shrinkOffset, bool overlapsContent)
```

Update the child render object if necessary.

Called before the first layout, any time [markNeedsLayout] is called, and any time the scroll offset changes. The `shrinkOffset` is the difference between the [maxExtent] and the current size. Zero means the header is fully expanded, any greater number up to [maxExtent] means that the header has been scrolled by that much. The `overlapsContent` argument is true if the sliver's leading edge is beyond its normal place in the viewport contents, and false otherwise. It may still paint beyond its normal place if the [minExtent] after this call is greater than the amount of space that would normally be left.

The render object will size itself to the larger of (a) the [maxExtent] minus the child's intrinsic height and (b) the [maxExtent] minus the shrink offset.

When this method is called by [layoutChild], the [child] can be set, mutated, or replaced. (It should not be called outside [layoutChild].)

Any time this method would mutate the child, call [markNeedsLayout].

