---
title: SliverGeometry
slug: SliverGeometry-class
---

Describes the amount of space occupied by a [RenderSliver].

A sliver can occupy space in several different ways, which is why this class contains multiple values.

## 构造函数

### new

```dart
const SliverGeometry({
  double scrollExtent = 0.0,
  double paintExtent = 0.0,
  double paintOrigin = 0.0,
  double? layoutExtent,
  double maxPaintExtent = 0.0,
  double maxScrollObstructionExtent = 0.0,
  double? crossAxisExtent,
  double? hitTestExtent,
  bool? visible,
  bool hasVisualOverflow = false,
  double? scrollOffsetCorrection,
  double? cacheExtent,
})
```

Creates an object that describes the amount of space occupied by a sliver.

If the [layoutExtent] argument is null, [layoutExtent] defaults to the [paintExtent]. If the [hitTestExtent] argument is null, [hitTestExtent] defaults to the [paintExtent]. If [visible] is null, [visible] defaults to whether [paintExtent] is greater than zero.

## 静态属性

### zero
A sliver that occupies no space at all.

## 实例属性

### cacheExtent
How many pixels the sliver has consumed in the [SliverConstraints.remainingCacheExtent].

This value should be equal to or larger than the [layoutExtent] because the sliver always consumes at least the [layoutExtent] from the [SliverConstraints.remainingCacheExtent] and possibly more if it falls into the cache area of the viewport.

See also:

- [RenderViewport.cacheExtent] for a description of a viewport's cache area.

### crossAxisExtent
The amount of space allocated to the cross axis.

This value will be typically null unless it is different from [SliverConstraints.crossAxisExtent]. If null, then the cross axis extent of the sliver is assumed to be the same as the [SliverConstraints.crossAxisExtent]. This is because slivers typically consume all of the extent that is available in the cross axis.

See also:

- [SliverConstrainedCrossAxis] for an example of a sliver which takes up a smaller cross axis extent than the provided constraint.
- [SliverCrossAxisGroup] for an example of a sliver which makes use of this [crossAxisExtent] to lay out their children.

### hasVisualOverflow
Whether this sliver has visual overflow.

By default, this is false, which means the viewport does not need to clip its children. If any slivers have visual overflow, the viewport will apply a clip to its children.

### hitTestExtent
The distance from where this sliver started painting to the bottom of where it should accept hits.

This must be between zero and [paintExtent]. It defaults to [paintExtent].

### layoutExtent
The distance from the first visible part of this sliver to the first visible part of the next sliver, assuming the next sliver's [SliverConstraints.scrollOffset] is zero.

This must be between zero and [paintExtent]. It defaults to [paintExtent].

This value is typically 0 when outside of the viewport and grows or shrinks from 0 or to 0 as the sliver is being scrolled into and out of the viewport unless the sliver wants to achieve a special effect and push down the layout start position of subsequent slivers before the sliver is even scrolled into the viewport.

### maxPaintExtent
The (estimated) total paint extent that this sliver would be able to provide if the [SliverConstraints.remainingPaintExtent] was infinite.

This is used by viewports that implement shrink-wrapping.

By definition, this cannot be less than [paintExtent].

### maxScrollObstructionExtent
The maximum extent by which this sliver can reduce the area in which content can scroll if the sliver were pinned at the edge.

Slivers that never get pinned at the edge, should return zero.

A pinned app bar is an example for a sliver that would use this setting: When the app bar is pinned to the top, the area in which content can actually scroll is reduced by the height of the app bar.

### paintExtent
The amount of currently visible visual space that was taken by the sliver to render the subset of the sliver that covers all or part of the [SliverConstraints.remainingPaintExtent] in the current viewport.

This value does not affect how the next sliver is positioned. In other words, if this value was 100 and [layoutExtent] was 0, typical slivers placed after it would end up drawing in the same 100 pixel space while painting.

This must be between zero and [SliverConstraints.remainingPaintExtent].

This value is typically 0 when outside of the viewport and grows or shrinks from 0 or to 0 as the sliver is being scrolled into and out of the viewport unless the sliver wants to achieve a special effect and paint even when scrolled away.

This contributes to the calculation for the next sliver's [SliverConstraints.overlap].

### paintOrigin
The visual location of the first visible part of this sliver relative to its layout position.

For example, if the sliver wishes to paint visually before its layout position, the [paintOrigin] is negative. The coordinate system this sliver uses for painting is relative to this [paintOrigin]. In other words, when [RenderSliver.paint] is called, the (0, 0) position of the [Offset] given to it is at this [paintOrigin].

The coordinate system used for the [paintOrigin] itself is relative to the start of this sliver's layout position rather than relative to its current position on the viewport. In other words, in a typical scrolling scenario, [paintOrigin] remains constant at 0.0 rather than tracking from 0.0 to [SliverConstraints.viewportMainAxisExtent] as the sliver scrolls past the viewport.

This value does not affect the layout of subsequent slivers. The next sliver is still placed at [layoutExtent] after this sliver's layout position. This value does affect where the [paintExtent] extent is measured from when computing the [SliverConstraints.overlap] for the next sliver.

Defaults to 0.0, which means slivers start painting at their layout position by default.

### scrollExtent
The (estimated) total scrollable extent that this sliver has content for.

This is the amount of scrolling the user needs to do to get from the beginning of this sliver to the end of this sliver.

The value is used to calculate the [SliverConstraints.scrollOffset] of all slivers in the scrollable and thus should be provided whether the sliver is currently in the viewport or not.

In a typical scrolling scenario, the [scrollExtent] is constant for a sliver throughout the scrolling while [paintExtent] and [layoutExtent] will progress from `0` when offscreen to between `0` and [scrollExtent] as the sliver scrolls partially into and out of the screen and is equal to [scrollExtent] while the sliver is entirely on screen. However, these relationships can be customized to achieve more special effects.

This value must be accurate if the [paintExtent] is less than the [SliverConstraints.remainingPaintExtent] provided during layout.

### scrollOffsetCorrection
If this is non-zero after [RenderSliver.performLayout] returns, the scroll offset will be adjusted by the parent and then the entire layout of the parent will be rerun.

When the value is non-zero, the [RenderSliver] does not need to compute the rest of the values when constructing the [SliverGeometry] or call [RenderObject.layout] on its children since [RenderSliver.performLayout] will be called again on this sliver in the same frame after the [SliverConstraints.scrollOffset] correction has been applied, when the proper [SliverGeometry] and layout of its children can be computed.

If the parent is also a [RenderSliver], it must propagate this value in its own [RenderSliver.geometry] property until a viewport which adjusts its offset based on this value.

### visible
Whether this sliver should be painted.

By default, this is true if [paintExtent] is greater than zero, and false if [paintExtent] is zero.

## 实例方法

### copyWith

```dart
SliverGeometry copyWith({
  double? scrollExtent,
  double? paintExtent,
  double? paintOrigin,
  double? layoutExtent,
  double? maxPaintExtent,
  double? maxScrollObstructionExtent,
  double? crossAxisExtent,
  double? hitTestExtent,
  bool? visible,
  bool? hasVisualOverflow,
  double? cacheExtent,
})
```

Creates a copy of this object but with the given fields replaced with the new values.

### debugAssertIsValid

```dart
bool debugAssertIsValid({
  InformationCollector? informationCollector,
})
```

Asserts that this geometry is internally consistent.

Does nothing if asserts are disabled. Always returns true.

