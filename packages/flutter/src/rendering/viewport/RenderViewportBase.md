---
title: RenderViewportBase
slug: RenderViewportBase-class
---

A base class for render objects that are bigger on the inside.

This render object provides the shared code for render objects that host [RenderSliver] render objects inside a [RenderBox]. The viewport establishes an [axisDirection], which orients the sliver's coordinate system, which is based on scroll offsets rather than Cartesian coordinates.

The viewport also listens to an [offset], which determines the [SliverConstraints.scrollOffset] input to the sliver layout protocol.

Subclasses typically override [performLayout] and call [layoutChildSequence], perhaps multiple times.

See also:

- [RenderSliver], which explains more about the Sliver protocol.
- [RenderBox], which explains more about the Box protocol.
- [RenderSliverToBoxAdapter], which allows a [RenderBox] object to be placed inside a [RenderSliver] (the opposite of this class).

## 构造函数

### new

```dart
RenderViewportBase({
  AxisDirection axisDirection = AxisDirection.down,
  required AxisDirection crossAxisDirection,
  required ViewportOffset offset,
  @Deprecated(
    'Use scrollCacheExtent instead. '
    'This feature was deprecated after v3.41.0-0.0.pre.',
  )
  double? cacheExtent,
  @Deprecated(
    'Use scrollCacheExtent instead. '
    'This feature was deprecated after v3.41.0-0.0.pre.',
  )
  CacheExtentStyle cacheExtentStyle = CacheExtentStyle.pixel,
  ScrollCacheExtent? scrollCacheExtent,
  SliverPaintOrder paintOrder = SliverPaintOrder.firstIsTop,
  Clip clipBehavior = Clip.hardEdge,
})
```

Initializes fields for subclasses.

The [scrollCacheExtent] sets the amount of scrollable content that is cached.

## 静态方法

### showInViewport

```dart
Rect? showInViewport({
  RenderObject? descendant,
  Rect? rect,
  required RenderAbstractViewport viewport,
  required ViewportOffset offset,
  Duration duration = Duration.zero,
  Curve curve = Curves.ease,
})
```

Make (a portion of) the given `descendant` of the given `viewport` fully visible in the `viewport` by manipulating the provided [ViewportOffset] `offset`.

The optional `rect` parameter describes which area of the `descendant` should be shown in the viewport. If `rect` is null, the entire `descendant` will be revealed. The `rect` parameter is interpreted relative to the coordinate system of `descendant`.

The returned [Rect] describes the new location of `descendant` or `rect` in the viewport after it has been revealed. See [RevealedOffset.rect] for a full definition of this [Rect].

If `descendant` is null, this is a no-op and `rect` is returned.

If both `descendant` and `rect` are null, null is returned because there is nothing to be shown in the viewport.

The `duration` parameter can be set to a non-zero value to animate the target object into the viewport with an animation defined by `curve`.

See also:

- [RenderObject.showOnScreen], overridden by [RenderViewportBase] and the renderer for [SingleChildScrollView] to delegate to this method.

## 实例属性

### axis
no setter
The axis along which the viewport scrolls.

For example, if the [axisDirection] is [AxisDirection.down], then the [axis] is [Axis.vertical] and the viewport scrolls vertically.

### axisDirection
no setter
The direction in which the [SliverConstraints.scrollOffset] increases.

For example, if the [axisDirection] is [AxisDirection.down], a scroll offset of zero is at the top of the viewport and increases towards the bottom of the viewport.

### cacheExtent
no setter
{@template flutter.rendering.RenderViewportBase.cacheExtent}
Deprecated. Use [scrollCacheExtent] instead.
{@endtemplate}

### cacheExtentStyle
no setter
{@template flutter.rendering.RenderViewportBase.cacheExtentStyle}
Deprecated. Use [scrollCacheExtent] instead.
{@endtemplate}

### childrenInHitTestOrder
no setter
Provides an iterable that walks the children of the viewport, in the order that hit-testing should use.

This should be the reverse order of [childrenInPaintOrder].

### childrenInPaintOrder
no setter
Provides an iterable that walks the children of the viewport, in the order that they should be painted.

This should be the reverse order of [childrenInHitTestOrder].

### clipBehavior
no setter
{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.hardEdge].

### crossAxisDirection
no setter
The direction in which child should be laid out in the cross axis.

For example, if the [axisDirection] is [AxisDirection.down], this property is typically [AxisDirection.left] if the ambient [TextDirection] is [TextDirection.rtl] and [AxisDirection.right] if the ambient [TextDirection] is [TextDirection.ltr].

### hasVisualOverflow
no setter
Whether the contents of this viewport would paint outside the bounds of the viewport if [paint] did not clip.

This property enables an optimization whereby [paint] can skip apply a clip of the contents of the viewport are known to paint entirely within the bounds of the viewport.

### indexOfFirstChild
no setter
The index of the first child of the viewport relative to the center child.

For example, the center child has index zero and the first child in the reverse growth direction has index -1.

### offset
no setter
Which part of the content inside the viewport should be visible.

The [ViewportOffset.pixels] value determines the scroll offset that the viewport uses to select which part of its content to display. As the user scrolls the viewport, this value changes, which changes the content that is displayed.

### paintOrder
no setter
{@template flutter.rendering.RenderViewportBase.paintOrder}
The order in which to paint the slivers; equivalently, the order in which to arrange them in the z-direction.

Whichever order the slivers are painted in, they will be hit-tested in the opposite order.

To think of this as an ordering in the z-direction: whichever sliver is painted last (and hit-tested first) is on top, because it will paint over other slivers if there is overlap. Similarly, whichever sliver is painted first (and hit-tested last) is on the bottom.
{@endtemplate}

The default is [SliverPaintOrder.firstIsTop].

### scrollCacheExtent
no setter
{@template flutter.rendering.RenderViewportBase.scrollCacheExtent}
The viewport has an area before and after the visible area to cache items that are about to become visible when the user scrolls.

Items that fall in this cache area are laid out even though they are not (yet) visible on screen. The [scrollCacheExtent] describes how much the cache area extends before the leading edge and after the trailing edge of the viewport.

The total extent, which the viewport will try to cover with children, is [scrollCacheExtent] before the leading edge + extent of the main axis + [scrollCacheExtent] after the trailing edge.

The cache area is also used to implement implicit accessibility scrolling on iOS: When the accessibility focus moves from an item in the visible viewport to an invisible item in the cache area, the framework will bring that item into view with an (implicit) scroll action.
{@endtemplate}

The getter can never return null, but the field is nullable because the setter can be set to null to reset the value to [RenderAbstractViewport.defaultCacheExtent] pixels (in which case [ScrollCacheExtent.style] must be [CacheExtentStyle.pixel]).

See also:

- [ScrollCacheExtent.style], which controls the units of the [scrollCacheExtent].

## 实例方法

### computeAbsolutePaintOffset

```dart
Offset computeAbsolutePaintOffset(
  RenderSliver child,
  double layoutOffset,
  GrowthDirection growthDirection,
)
```

The offset at which the given `child` should be painted.

The returned offset is from the top left corner of the inside of the viewport to the top left corner of the paint coordinate system of the `child`.

See also:

- [paintOffsetOf], which uses the layout offset and growth direction computed for the child during layout.

### computeChildMainAxisPosition

```dart
double computeChildMainAxisPosition(
  RenderSliver child,
  double parentMainAxisPosition,
)
```

Converts the `parentMainAxisPosition` into the child's coordinate system.

The `parentMainAxisPosition` is a distance from the top edge (for vertical viewports) or left edge (for horizontal viewports) of the viewport bounds. This describes a line, perpendicular to the viewport's main axis, heretofore known as the target line.

The child's coordinate system's origin in the main axis is at the leading edge of the given child, as given by the child's [SliverConstraints.axisDirection] and [SliverConstraints.growthDirection].

This method returns the distance from the leading edge of the given child to the target line described above.

(The `parentMainAxisPosition` is not from the leading edge of the viewport, it's always the top or left edge.)

### debugThrowIfNotCheckingIntrinsics

```dart
bool debugThrowIfNotCheckingIntrinsics()
```

Throws an exception saying that the object does not support returning intrinsic dimensions if, in debug mode, we are not in the [RenderObject.debugCheckingIntrinsics] mode.

This is used by [computeMinIntrinsicWidth] et al because viewports do not generally support returning intrinsic dimensions. See the discussion at [computeMinIntrinsicWidth].

### describeSemanticsConfiguration

```dart
void describeSemanticsConfiguration(SemanticsConfiguration config)
```

override
Report the semantics of this node, for example for accessibility purposes.

[RenderViewportBase] adds [RenderViewport.useTwoPaneSemantics] to the provided [SemanticsConfiguration] to support children using [RenderViewport.excludeFromScrolling].

This method should be overridden by subclasses that have interesting semantic information. Overriding subclasses should call `super.describeSemanticsConfiguration(config)` to ensure [RenderViewport.useTwoPaneSemantics] is still added to `config`.

See also:

- [RenderObject.describeSemanticsConfiguration], for important details about not mutating a [SemanticsConfiguration] out of context.

### labelForChild

```dart
String labelForChild(int index)
```

A short string to identify the child with the given index.

Used by [debugDescribeChildren] to label the children.

### layoutChildSequence

```dart
double layoutChildSequence({
  required RenderSliver? child,
  required double scrollOffset,
  required double overlap,
  required double layoutOffset,
  required double remainingPaintExtent,
  required double mainAxisExtent,
  required double crossAxisExtent,
  required GrowthDirection growthDirection,
  required RenderSliver? Function(RenderSliver child) advance,
  required double remainingCacheExtent,
  required double cacheOrigin,
})
```

Determines the size and position of some of the children of the viewport.

This function is the workhorse of `performLayout` implementations in subclasses.

Layout starts with `child`, proceeds according to the `advance` callback, and stops once `advance` returns null.

- `scrollOffset` is the [SliverConstraints.scrollOffset] to pass the first child. The scroll offset is adjusted by [SliverGeometry.scrollExtent] for subsequent children.
- `overlap` is the [SliverConstraints.overlap] to pass the first child. The overlay is adjusted by the [SliverGeometry.paintOrigin] and [SliverGeometry.paintExtent] for subsequent children.
- `layoutOffset` is the layout offset at which to place the first child. The layout offset is updated by the [SliverGeometry.layoutExtent] for subsequent children.
- `remainingPaintExtent` is [SliverConstraints.remainingPaintExtent] to pass the first child. The remaining paint extent is updated by the [SliverGeometry.layoutExtent] for subsequent children.
- `mainAxisExtent` is the [SliverConstraints.viewportMainAxisExtent] to pass to each child.
- `crossAxisExtent` is the [SliverConstraints.crossAxisExtent] to pass to each child.
- `growthDirection` is the [SliverConstraints.growthDirection] to pass to each child.

Returns the first non-zero [SliverGeometry.scrollOffsetCorrection] encountered, if any. Otherwise returns 0.0. Typical callers will call this function repeatedly until it returns 0.0.

### maxScrollObstructionExtentBefore

```dart
double maxScrollObstructionExtentBefore(RenderSliver child)
```

Returns the total scroll obstruction extent of all slivers in the viewport before [child].

This is the extent by which the actual area in which content can scroll is reduced. For example, an app bar that is pinned at the top will reduce the area in which content can actually scroll by the height of the app bar.

### paintOffsetOf

```dart
Offset paintOffsetOf(RenderSliver child)
```

The offset at which the given `child` should be painted.

The returned offset is from the top left corner of the inside of the viewport to the top left corner of the paint coordinate system of the `child`.

See also:

- [computeAbsolutePaintOffset], which computes the paint offset from an explicit layout offset and growth direction instead of using the values computed for the child during layout.

### scrollOffsetOf

```dart
double scrollOffsetOf(
  RenderSliver child,
  double scrollOffsetWithinChild,
)
```

Returns the scroll offset within the viewport for the given `scrollOffsetWithinChild` within the given `child`.

The returned value is an estimate that assumes the slivers within the viewport do not change the layout extent in response to changes in their scroll offset.

### updateChildLayoutOffset

```dart
void updateChildLayoutOffset(
  RenderSliver child,
  double layoutOffset,
  GrowthDirection growthDirection,
)
```

Called during [layoutChildSequence] to store the layout offset for the given child.

Different subclasses using different representations for their children's layout offset (e.g., logical or physical coordinates). This function lets subclasses transform the child's layout offset before storing it in the child's parent data.

### updateOutOfBandData

```dart
void updateOutOfBandData(
  GrowthDirection growthDirection,
  SliverGeometry childLayoutGeometry,
)
```

Called during [layoutChildSequence] for each child.

Typically used by subclasses to update any out-of-band data, such as the max scroll extent, for each child.

