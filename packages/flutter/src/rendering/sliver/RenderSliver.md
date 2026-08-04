---
title: RenderSliver
slug: RenderSliver-class
---

Base class for the render objects that implement scroll effects in viewports.

A [RenderViewport] has a list of child slivers. Each sliver — literally a slice of the viewport's contents — is laid out in turn, covering the viewport in the process. (Every sliver is laid out each time, including those that have zero extent because they are "scrolled off" or are beyond the end of the viewport.)

Slivers participate in the _sliver protocol_, wherein during [layout] each sliver receives a [SliverConstraints] object and computes a corresponding [SliverGeometry] that describes where it fits in the viewport. This is analogous to the box protocol used by [RenderBox], which gets a [BoxConstraints] as input and computes a [Size].

Slivers have a leading edge, which is where the position described by [SliverConstraints.scrollOffset] for this sliver begins. Slivers have several dimensions, the primary of which is [SliverGeometry.paintExtent], which describes the extent of the sliver along the main axis, starting from the leading edge, reaching either the end of the viewport or the end of the sliver, whichever comes first.

Slivers can change dimensions based on the changing constraints in a non-linear fashion, to achieve various scroll effects. For example, the various [RenderSliverPersistentHeader] subclasses, on which [SliverAppBar] is based, achieve effects such as staying visible despite the scroll offset, or reappearing at different offsets based on the user's scroll direction ([SliverConstraints.userScrollDirection]).

{@youtube 560 315 https://www.youtube.com/watch?v=Mz3kHQxBjGg}

## Writing a RenderSliver subclass

Slivers can have sliver children, or children from another coordinate system, typically box children. (For details on the box protocol, see [RenderBox].) Slivers can also have different child models, typically having either one child, or a list of children.

### Examples of slivers

A good example of a sliver with a single child that is also itself a sliver is [RenderSliverPadding], which indents its child. A sliver-to-sliver render object such as this must construct a [SliverConstraints] object for its child, then must take its child's [SliverGeometry] and use it to form its own [geometry].

The other common kind of one-child sliver is a sliver that has a single [RenderBox] child. An example of that would be [RenderSliverToBoxAdapter], which lays out a single box and sizes itself around the box. Such a sliver must use its [SliverConstraints] to create a [BoxConstraints] for the child, lay the child out (using the child's [layout] method), and then use the child's [RenderBox.size] to generate the sliver's [SliverGeometry].

The most common kind of sliver though is one with multiple children. The most straight-forward example of this is [RenderSliverList], which arranges its children one after the other in the main axis direction. As with the one-box-child sliver case, it uses its [constraints] to create a [BoxConstraints] for the children, and then it uses the aggregate information from all its children to generate its [geometry]. Unlike the one-child cases, however, it is judicious in which children it actually lays out (and later paints). If the scroll offset is 1000 pixels, and it previously determined that the first three children are each 400 pixels tall, then it will skip the first two and start the layout with its third child.

### Layout

As they are laid out, slivers decide their [geometry], which includes their size ([SliverGeometry.paintExtent]) and the position of the next sliver ([SliverGeometry.layoutExtent]), as well as the position of each of their children, based on the input [constraints] from the viewport such as the scroll offset ([SliverConstraints.scrollOffset]).

For example, a sliver that just paints a box 100 pixels high would say its [SliverGeometry.paintExtent] was 100 pixels when the scroll offset was zero, but would say its [SliverGeometry.paintExtent] was 25 pixels when the scroll offset was 75 pixels, and would say it was zero when the scroll offset was 100 pixels or more. (This is assuming that [SliverConstraints.remainingPaintExtent] was more than 100 pixels.)

The various dimensions that are provided as input to this system are in the [constraints]. They are described in detail in the documentation for the [SliverConstraints] class.

The [performLayout] function must take these [constraints] and create a [SliverGeometry] object that it must then assign to the [geometry] property. The different dimensions of the geometry that can be configured are described in detail in the documentation for the [SliverGeometry] class.

### Painting

In addition to implementing layout, a sliver must also implement painting. This is achieved by overriding the [paint] method.

The [paint] method is called with an [Offset] from the [Canvas] origin to the top-left corner of the sliver, _regardless of the axis direction_.

Subclasses should also override [applyPaintTransform] to provide the [Matrix4] describing the position of each child relative to the sliver. (This is used by, among other things, the accessibility layer, to determine the bounds of the child.)

### Hit testing

To implement hit testing, either override the [hitTestSelf] and [hitTestChildren] methods, or, for more complex cases, instead override the [hitTest] method directly.

To actually react to pointer events, the [handleEvent] method may be implemented. By default it does nothing. (Typically gestures are handled by widgets in the box protocol, not by slivers directly.)

### Helper methods

There are a number of methods that a sliver should implement which will make the other methods easier to implement. Each method listed below has detailed documentation. In addition, the [RenderSliverHelpers] class can be used to mix in some helpful methods.

#### childScrollOffset

If the subclass positions children anywhere other than at scroll offset zero, it should override [childScrollOffset]. For example, [RenderSliverList] and [RenderSliverGrid] override this method, but [RenderSliverToBoxAdapter] does not.

This is used by, among other things, [Scrollable.ensureVisible].

#### childMainAxisPosition

Subclasses should implement [childMainAxisPosition] to describe where their children are positioned.

#### childCrossAxisPosition

If the subclass positions children in the cross-axis at a position other than zero, then it should override [childCrossAxisPosition]. For example [RenderSliverGrid] overrides this method.

## 实例属性

### centerOffsetAdjustment
no setter
For a center sliver, the distance before the absolute zero scroll offset that this sliver can cover.

For example, if an [AxisDirection.down] viewport with an [RenderViewport.anchor] of 0.5 has a single sliver with a height of 100.0 and its [centerOffsetAdjustment] returns 50.0, then the sliver will be centered in the viewport when the scroll offset is 0.0.

The distance here is in the opposite direction of the [RenderViewport.axisDirection], so values will typically be positive.

### ensureSemantics
no setter
Whether this sliver should be included in the semantics tree.

This value is used by [RenderViewportBase] to ensure a sliver is included in the semantics tree regardless of its geometry.

A [RenderSliver] should override this value to `true` to ensure its child is included in the semantics tree. For example if your sliver is under a [RenderViewport] you may want to wrap it with a [SliverEnsureSemantics] to ensure that:

1. It is still visited by [RenderViewportBase.visitChildrenForSemantics] regardless of its geometry. This includes cases where your sliver is outside the current viewport and cache extent. 2. Its semantic information is not clipped out by the [RenderViewport] in [RenderViewportBase.describeSemanticsClip] or [RenderViewportBase.describeApproximatePaintClip].

If a given [RenderSliver] does not provide a valid [semanticBounds] it will still be dropped from the semantics tree.

Defaults to `false`.

### geometry
no setter
The amount of space this sliver occupies.

This value is stale whenever this object is marked as needing layout. During [performLayout], do not read the [geometry] of a child unless you pass true for parentUsesSize when calling the child's [layout] function.

The geometry of a sliver should be set only during the sliver's [performLayout] or [performResize] functions. If you wish to change the geometry of a sliver outside of those functions, call [markNeedsLayout] instead to schedule a layout of the sliver.

## 实例方法

### calculateCacheOffset

```dart
double calculateCacheOffset(
  SliverConstraints constraints, {
  required double from,
  required double to,
})
```

Computes the portion of the region from `from` to `to` that is within the cache extent of the viewport, assuming that only the region from the [SliverConstraints.cacheOrigin] that is [SliverConstraints.remainingCacheExtent] high is visible, and that the relationship between scroll offsets and paint offsets is linear.

This method is not useful if there is not a 1:1 relationship between consumed scroll offset and consumed cache extent.

### calculatePaintOffset

```dart
double calculatePaintOffset(
  SliverConstraints constraints, {
  required double from,
  required double to,
})
```

Computes the portion of the region from `from` to `to` that is visible, assuming that only the region from the [SliverConstraints.scrollOffset] that is [SliverConstraints.remainingPaintExtent] high is visible, and that the relationship between scroll offsets and paint offsets is linear.

For example, if the constraints have a scroll offset of 100 and a remaining paint extent of 100, and the arguments to this method describe the region 50..150, then the returned value would be 50 (from scroll offset 100 to scroll offset 150).

This method is not useful if there is not a 1:1 relationship between consumed scroll offset and consumed paint extent. For example, if the sliver always paints the same amount but consumes a scroll offset extent that is proportional to the [SliverConstraints.scrollOffset], then this function's results will not be consistent.

### childCrossAxisPosition

```dart
double childCrossAxisPosition(covariant RenderObject child)
```

Returns the distance along the cross axis from the zero of the cross axis in this sliver's [paint] coordinate space to the nearest side of the given child.

For example, if the [constraints] describe this sliver as having an axis direction of [AxisDirection.down], then this is the distance from the left of the sliver to the left of the child. Similarly, if the [constraints] describe this sliver as having an axis direction of [AxisDirection.up], then this is value is the same. If the axis direction is [AxisDirection.left] or [AxisDirection.right], then it is the distance from the top of the sliver to the top of the child.

Calling this for a child that is not visible is not valid.

### childMainAxisPosition

```dart
double childMainAxisPosition(covariant RenderObject child)
```

Returns the distance from the leading _visible_ edge of the sliver to the side of the given child closest to that edge.

For example, if the [constraints] describe this sliver as having an axis direction of [AxisDirection.down], then this is the distance from the top of the visible portion of the sliver to the top of the child. On the other hand, if the [constraints] describe this sliver as having an axis direction of [AxisDirection.up], then this is the distance from the bottom of the visible portion of the sliver to the bottom of the child. In both cases, this is the direction of increasing [SliverConstraints.scrollOffset] and [SliverLogicalParentData.layoutOffset].

For children that are [RenderSliver]s, the leading edge of the _child_ will be the leading _visible_ edge of the child, not the part of the child that would locally be a scroll offset 0.0. For children that are not [RenderSliver]s, for example a [RenderBox] child, it's the actual distance to the edge of the box, since those boxes do not know how to handle being scrolled.

This method differs from [childScrollOffset] in that [childMainAxisPosition] gives the distance from the leading _visible_ edge of the sliver whereas [childScrollOffset] gives the distance from the sliver's zero scroll offset.

Calling this for a child that is not visible is not valid.

### childScrollOffset

```dart
double? childScrollOffset(covariant RenderObject child)
```

Returns the scroll offset for the leading edge of the given child.

The `child` must be a child of this sliver.

If there are pinned slivers before [child], the offset should be reduced by the extent of the pinned children. This can occur in [RenderSliver]s that have multiple sliver children, such as [RenderSliverMainAxisGroup].

This method differs from [childMainAxisPosition] in that [childMainAxisPosition] gives the distance from the leading _visible_ edge of the sliver whereas [childScrollOffset] gives the distance from sliver's zero scroll offset.

### getAbsoluteSize

```dart
Size getAbsoluteSize()
```

This returns the absolute [Size] of the sliver.

The dimensions are always positive and calling this is only valid after [layout] has completed.

See also:

- [getAbsoluteSizeRelativeToOrigin], which returns the size relative to the leading edge of the sliver.

### getAbsoluteSizeRelativeToOrigin

```dart
Size getAbsoluteSizeRelativeToOrigin()
```

This returns a [Size] with dimensions relative to the leading edge of the sliver, specifically the same offset that is given to the [paint] method. This means that the dimensions may be negative.

This is only valid after [layout] has completed.

See also:

- [getAbsoluteSize], which returns absolute size.

### getMaxPaintRect

```dart
Rect getMaxPaintRect()
```

Returns the [Rect] that covers the total paint extent of the sliver.

[Rect] is expressed in the [RenderSliver]'s local coordinate system, which is axis-aligned with the [PaintingContext]'s canvas. The coordinate system's origin (0,0) corresponds to the `offset` argument passed to the [paint] method.

### hitTest

```dart
bool hitTest(
  SliverHitTestResult result, {
  required double mainAxisPosition,
  required double crossAxisPosition,
})
```

Determines the set of render objects located at the given position.

Returns true if the given point is contained in this render object or one of its descendants. Adds any render objects that contain the point to the given hit test result.

The caller is responsible for providing the position in the local coordinate space of the callee. The callee is responsible for checking whether the given position is within its bounds.

Hit testing requires layout to be up-to-date but does not require painting to be up-to-date. That means a render object can rely upon [performLayout] having been called in [hitTest] but cannot rely upon [paint] having been called. For example, a render object might be a child of a [RenderOpacity] object, which calls [hitTest] on its children when its opacity is zero even though it does not [paint] its children.

## Coordinates for RenderSliver objects

The `mainAxisPosition` is the distance in the [AxisDirection] (after applying the [GrowthDirection]) from the edge of the sliver's painted area. This can be an unusual direction, for example in the [AxisDirection.up] case this is a distance from the _bottom_ of the sliver's painted area.

The `crossAxisPosition` is the distance in the other axis. If the cross axis is horizontal (i.e. the [SliverConstraints.axisDirection] is either [AxisDirection.down] or [AxisDirection.up]), then the `crossAxisPosition` is a distance from the left edge of the sliver. If the cross axis is vertical (i.e. the [SliverConstraints.axisDirection] is either [AxisDirection.right] or [AxisDirection.left]), then the `crossAxisPosition` is a distance from the top edge of the sliver.

## Implementing hit testing for slivers

The most straight-forward way to implement hit testing for a new sliver render object is to override its [hitTestSelf] and [hitTestChildren] methods.

### hitTestChildren

```dart
bool hitTestChildren(
  SliverHitTestResult result, {
  required double mainAxisPosition,
  required double crossAxisPosition,
})
```

Override this method to check whether any children are located at the given position.

Typically children should be hit-tested in reverse paint order so that hit tests at locations where children overlap hit the child that is visually "on top" (i.e., paints later).

Used by [hitTest]. If you override [hitTest] and do not call this function, then you don't need to implement this function.

For a discussion of the semantics of the arguments, see [hitTest].

### hitTestSelf

```dart
bool hitTestSelf({
  required double mainAxisPosition,
  required double crossAxisPosition,
})
```

Override this method if this render object can be hit even if its children were not hit.

Used by [hitTest]. If you override [hitTest] and do not call this function, then you don't need to implement this function.

For a discussion of the semantics of the arguments, see [hitTest].

