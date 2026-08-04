---
title: TwoDimensionalViewport
slug: TwoDimensionalViewport-class
---

A widget through which a portion of larger content can be viewed, typically in combination with a [TwoDimensionalScrollable].

[TwoDimensionalViewport] is the visual workhorse of the two dimensional scrolling machinery. It displays a subset of its children according to its own dimensions and the given [horizontalOffset] an [verticalOffset]. As the offsets vary, different children are visible through the viewport.

Subclasses must implement [createRenderObject] and [updateRenderObject]. Both of these methods require the render object to be a subclass of [RenderTwoDimensionalViewport]. This class will create its own [RenderObjectElement] which already implements the [TwoDimensionalChildManager], which means subclasses should cast the [BuildContext] to provide as the child manager to the [RenderTwoDimensionalViewport].

{@tool snippet}
This is an example of a subclass implementation of [TwoDimensionalViewport], `SimpleTwoDimensionalViewport`. The `RenderSimpleTwoDimensionalViewport` is a subclass of [RenderTwoDimensionalViewport].

```dart
class SimpleTwoDimensionalViewport extends TwoDimensionalViewport {
  const SimpleTwoDimensionalViewport({
    super.key,
    required super.verticalOffset,
    required super.verticalAxisDirection,
    required super.horizontalOffset,
    required super.horizontalAxisDirection,
    required super.delegate,
    required super.mainAxis,
    super.scrollCacheExtent,
    super.clipBehavior = Clip.hardEdge,
  });

  @override
  RenderSimpleTwoDimensionalViewport createRenderObject(BuildContext context) {
    return RenderSimpleTwoDimensionalViewport(
      horizontalOffset: horizontalOffset,
      horizontalAxisDirection: horizontalAxisDirection,
      verticalOffset: verticalOffset,
      verticalAxisDirection: verticalAxisDirection,
      mainAxis: mainAxis,
      delegate: delegate,
      childManager: context as TwoDimensionalChildManager,
      scrollCacheExtent: scrollCacheExtent,
      clipBehavior: clipBehavior,
    );
  }

  @override
  void updateRenderObject(BuildContext context, RenderSimpleTwoDimensionalViewport renderObject) {
    renderObject
      ..horizontalOffset = horizontalOffset
      ..horizontalAxisDirection = horizontalAxisDirection
      ..verticalOffset = verticalOffset
      ..verticalAxisDirection = verticalAxisDirection
      ..mainAxis = mainAxis
      ..delegate = delegate
      ..scrollCacheExtent = scrollCacheExtent
      ..clipBehavior = clipBehavior;
  }
}
```
{@end-tool}

See also:

- [Viewport], the equivalent of this widget that scrolls in only one dimension.

## 构造函数

### new

```dart
const TwoDimensionalViewport({
  Key? key,
  required ViewportOffset verticalOffset,
  required AxisDirection verticalAxisDirection,
  required ViewportOffset horizontalOffset,
  required AxisDirection horizontalAxisDirection,
  required TwoDimensionalChildDelegate delegate,
  required Axis mainAxis,
  double? cacheExtent,
  CacheExtentStyle? cacheExtentStyle,
  ScrollCacheExtent? scrollCacheExtent,
  Clip clipBehavior = Clip.hardEdge,
})
```

Creates a viewport for [RenderBox] objects that extend and scroll in both horizontal and vertical dimensions.

The viewport listens to the [horizontalOffset] and [verticalOffset], which means this widget does not need to be rebuilt when the offsets change.

## 实例属性

### cacheExtent
{@macro flutter.rendering.RenderViewportBase.cacheExtent}

### cacheExtentStyle
{@macro flutter.rendering.RenderViewportBase.cacheExtentStyle}

### clipBehavior
{@macro flutter.material.Material.clipBehavior}

### delegate
A delegate that provides the children for the [TwoDimensionalViewport].

### horizontalAxisDirection
The direction in which the [horizontalOffset]'s [ViewportOffset.pixels] increases.

For example, if the axis direction is [AxisDirection.right], a scroll offset of zero is at the left of the viewport and increases towards the right of the viewport.

Must be either [AxisDirection.left] or [AxisDirection.right] in correlation with an [Axis.horizontal].

### horizontalOffset
Which part of the content inside the viewport should be visible in the horizontal axis.

The [ViewportOffset.pixels] value determines the scroll offset that the viewport uses to select which part of its content to display. As the user scrolls the viewport horizontally, this value changes, which changes the content that is displayed.

Typically a [ScrollPosition].

### mainAxis
The main axis of the two.

Used to determine the paint order of the children of the viewport. When the main axis is [Axis.vertical], children will be painted in row major order, according to their associated [ChildVicinity]. When the main axis is [Axis.horizontal], the children will be painted in column major order.

### scrollCacheExtent
{@macro flutter.rendering.RenderViewportBase.scrollCacheExtent}

### verticalAxisDirection
The direction in which the [verticalOffset]'s [ViewportOffset.pixels] increases.

For example, if the axis direction is [AxisDirection.down], a scroll offset of zero is at the top of the viewport and increases towards the bottom of the viewport.

Must be either [AxisDirection.down] or [AxisDirection.up] in correlation with an [Axis.vertical].

### verticalOffset
Which part of the content inside the viewport should be visible in the vertical axis.

The [ViewportOffset.pixels] value determines the scroll offset that the viewport uses to select which part of its content to display. As the user scrolls the viewport vertically, this value changes, which changes the content that is displayed.

Typically a [ScrollPosition].

