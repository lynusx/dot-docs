---
title: RenderTwoDimensionalViewport
slug: RenderTwoDimensionalViewport-class
---

A base class for viewing render objects that scroll in two dimensions.

The viewport listens to two [ViewportOffset]s, which determines the visible content.

Subclasses must implement [layoutChildSequence], calling on [buildOrObtainChildFor] to manage the children of the viewport.

Subclasses should not override [performLayout], as it handles housekeeping on either side of the call to [layoutChildSequence].

## 构造函数

### new

```dart
RenderTwoDimensionalViewport({
  required ViewportOffset horizontalOffset,
  required AxisDirection horizontalAxisDirection,
  required ViewportOffset verticalOffset,
  required AxisDirection verticalAxisDirection,
  required TwoDimensionalChildDelegate delegate,
  required Axis mainAxis,
  required TwoDimensionalChildManager childManager,
  @Deprecated(
    'Use scrollCacheExtent instead. '
    'This feature was deprecated after v3.41.0-0.0.pre.',
  )
  double? cacheExtent,
  @Deprecated(
    'Use scrollCacheExtent instead. '
    'This feature was deprecated after v3.41.0-0.0.pre.',
  )
  CacheExtentStyle? cacheExtentStyle,
  ScrollCacheExtent? scrollCacheExtent,
  Clip clipBehavior = Clip.hardEdge,
})
```

Initializes fields for subclasses.

The [cacheExtent], if null, defaults to [RenderAbstractViewport.defaultCacheExtent].

## 静态方法

### showInViewport

```dart
Rect? showInViewport({
  RenderObject? descendant,
  Rect? rect,
  required RenderTwoDimensionalViewport viewport,
  Duration duration = Duration.zero,
  Curve curve = Curves.ease,
  AxisDirection? axisDirection,
})
```

Make (a portion of) the given `descendant` of the given `viewport` fully visible in one or both dimensions of the `viewport` by manipulating the [ViewportOffset]s.

The `axisDirection` determines from which axes the `descendant` will be revealed. When the `axisDirection` is null, both axes will be updated to reveal the descendant.

The optional `rect` parameter describes which area of the `descendant` should be shown in the viewport. If `rect` is null, the entire `descendant` will be revealed. The `rect` parameter is interpreted relative to the coordinate system of `descendant`.

The returned [Rect] describes the new location of `descendant` or `rect` in the viewport after it has been revealed. See [RevealedOffset.rect] for a full definition of this [Rect].

The parameter `viewport` is required and cannot be null. If `descendant` is null, this is a no-op and `rect` is returned.

If both `descendant` and `rect` are null, null is returned because there is nothing to be shown in the viewport.

The `duration` parameter can be set to a non-zero value to animate the target object into the viewport with an animation defined by `curve`.

See also:

- [RenderObject.showOnScreen], overridden by [RenderTwoDimensionalViewport] to delegate to this method.

## 实例属性

### cacheExtent
no setter
{@macro flutter.rendering.RenderViewportBase.cacheExtent}

### cacheExtentStyle
no setter
{@macro flutter.rendering.RenderViewportBase.cacheExtentStyle}

### clipBehavior
no setter
{@macro flutter.material.Material.clipBehavior}

### delegate
no setter
Supplies children for layout in the viewport.

### didResize
no setter
Should be used by subclasses to invalidate any cached metrics for the viewport.

This is set to true when the viewport has been resized, indicating that any cached dimensions are invalid.

After performLayout, the value is set to false until the viewport dimensions are changed again in [performResize].

Subclasses are not required to use this value, but it can be used to safely cache layout information in between layout calls.

### firstChild
no setter
The first child of the viewport according to the traversal order of the [mainAxis].

{@template flutter.rendering.twoDimensionalViewport.paintOrder}
The [mainAxis] correlates with the [ChildVicinity] of each child to paint the children in a row or column major order.

By default, the [mainAxis] is [Axis.vertical], which would result in a row major paint order, visiting children in the horizontal indices before advancing to the next vertical index.
{@endtemplate}

This value is null during [layoutChildSequence] as children are reified into the correct order after layout is completed. This can be used when overriding [paint] in order to paint the children in the correct order.

### horizontalAxisDirection
no setter
The direction in which the [horizontalOffset] increases.

For example, if the axis direction is [AxisDirection.right], a scroll offset of zero is at the left of the viewport and increases towards the right of the viewport.

### horizontalOffset
no setter
Which part of the content inside the viewport should be visible in the horizontal axis.

The [ViewportOffset.pixels] value determines the scroll offset that the viewport uses to select which part of its content to display. As the user scrolls the viewport horizontally, this value changes, which changes the content that is displayed.

Typically a [ScrollPosition].

### lastChild
no setter
The last child in the viewport according to the traversal order of the [mainAxis].

{@macro flutter.rendering.twoDimensionalViewport.paintOrder}

This value is null during [layoutChildSequence] as children are reified into the correct order after layout is completed. This can be used when overriding [paint] in order to paint the children in the correct order.

### mainAxis
no setter
The major axis of the two dimensions.

This is can be used by subclasses to determine paint order, visitor patterns like row and column major ordering, or hit test precedence.

See also:

- [TwoDimensionalScrollView], which assigns the [PrimaryScrollController] to the [TwoDimensionalScrollView.mainAxis] and shares this value.

### needsDelegateRebuild
no setter
Should be used by subclasses to invalidate any cached data from the [delegate].

This value is set to false after [layoutChildSequence]. If [markNeedsLayout] is called `withDelegateRebuild` set to true, then this value will be updated to true, signifying any cached delegate information needs to be updated in the next call to [layoutChildSequence].

Subclasses are not required to use this value, but it can be used to safely cache layout information in between layout calls.

### scrollCacheExtent
no setter
{@macro flutter.rendering.RenderViewportBase.scrollCacheExtent}

### verticalAxisDirection
no setter
The direction in which the [verticalOffset] increases.

For example, if the axis direction is [AxisDirection.down], a scroll offset of zero is at the top the viewport and increases towards the bottom of the viewport.

### verticalOffset
no setter
Which part of the content inside the viewport should be visible in the vertical axis.

The [ViewportOffset.pixels] value determines the scroll offset that the viewport uses to select which part of its content to display. As the user scrolls the viewport vertically, this value changes, which changes the content that is displayed.

Typically a [ScrollPosition].

### viewportDimension
no setter
The dimensions of the viewport.

This [Size] represents the width and height of the visible area.

## 实例方法

### buildOrObtainChildFor

```dart
RenderBox? buildOrObtainChildFor(ChildVicinity vicinity)
```

Returns the child for a given [ChildVicinity], should be called during [layoutChildSequence] in order to instantiate or retrieve children.

This method will build the child if it has not been already, or will reuse it if it already exists, whether it was part of the previous frame or kept alive.

Children for the given [ChildVicinity] will be inserted into the active children list, and so should be visible, or contained within the [cacheExtent].

### childAfter

```dart
RenderBox? childAfter(RenderBox child)
```

The next child after the given child in the child list according to the traversal order of the [mainAxis].

{@macro flutter.rendering.twoDimensionalViewport.paintOrder}

This method is useful when overriding [paint] in order to paint children in the correct order.

### childBefore

```dart
RenderBox? childBefore(RenderBox child)
```

The previous child before the given child in the child list according to the traversal order of the [mainAxis].

{@macro flutter.rendering.twoDimensionalViewport.paintOrder}

This method is useful when overriding [paint] in order to paint children in the correct order.

### computeAbsolutePaintOffsetFor

```dart
Offset computeAbsolutePaintOffsetFor(
  RenderBox child, {
  required Offset layoutOffset,
})
```

The offset at which the given `child` should be painted.

The returned offset is from the top left corner of the inside of the viewport to the top left corner of the paint coordinate system of the `child`.

This is useful when the one or both of the axes of the viewport are reversed. The normalized layout offset of the child is used to compute the paint offset in relation to the [verticalAxisDirection] and [horizontalAxisDirection].

### computeChildPaintExtent

```dart
Size computeChildPaintExtent(Offset layoutOffset, Size childSize)
```

Computes the portion of the child that is visible, assuming that only the region from the [ViewportOffset.pixels] of both dimensions to the [cacheExtent] is visible, and that the relationship between scroll offsets and paint offsets is linear.

For example, if the [ViewportOffset]s each have a scroll offset of 100 and the arguments to this method describe a child with [layoutOffset] of `Offset(50.0, 50.0)`, with a size of `Size(200.0, 200.0)`, then the returned value would be `Size(150.0, 150.0)`, representing the visible extent of the child.

### debugThrowIfNotCheckingIntrinsics

```dart
bool debugThrowIfNotCheckingIntrinsics()
```

Throws an exception saying that the object does not support returning intrinsic dimensions if, in debug mode, we are not in the [RenderObject.debugCheckingIntrinsics] mode.

This is used by [computeMinIntrinsicWidth] et al because viewports do not generally support returning intrinsic dimensions. See the discussion at [computeMinIntrinsicWidth].

### getChildFor

```dart
RenderBox? getChildFor(covariant ChildVicinity vicinity)
```

Returns the active child located at the provided [ChildVicinity], if there is one.

This can be used by subclasses to access currently active children to make use of their size or [TwoDimensionalViewportParentData], such as when overriding the [paint] method.

Returns null if there is no active child for the given [ChildVicinity].

### layoutChildSequence

```dart
void layoutChildSequence()
```

Primary work horse of [performLayout].

Subclasses must implement this method to layout the children of the viewport. The [TwoDimensionalViewportParentData.layoutOffset] must be set during this method in order for the children to be positioned during paint. Further, children of the viewport must be laid out with the expectation that the parent (this viewport) will use their size.

```dart
child.layout(constraints, parentUsesSize: true);
```

The primary methods used for creating and obtaining children is [buildOrObtainChildFor], which takes a [ChildVicinity] that is used by the [TwoDimensionalChildDelegate]. If a child is not provided by the delegate for the provided vicinity, the method will return null, otherwise, it will return the [RenderBox] of the child.

After [layoutChildSequence] is completed, any remaining children that were not obtained will be disposed.

### parentDataOf

```dart
TwoDimensionalViewportParentData parentDataOf(RenderBox child)
```

Convenience method for retrieving and casting the [ParentData] of the viewport's children.

Children must have a [ParentData] of type [TwoDimensionalViewportParentData], or a subclass thereof.

### updateChildPaintData

```dart
void updateChildPaintData(RenderBox child)
```

Called after [layoutChildSequence] to compute the [TwoDimensionalViewportParentData.paintOffset] and [TwoDimensionalViewportParentData._paintExtent] of the child.

