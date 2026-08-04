---
title: ScrollMetrics
slug: ScrollMetrics-mixin
---

A description of a [Scrollable]'s contents, useful for modeling the state of its viewport.

This class defines a current position, [pixels], and a range of values considered "in bounds" for that position. The range has a minimum value at [minScrollExtent] and a maximum value at [maxScrollExtent] (inclusive). The viewport scrolls in the direction and axis described by [axisDirection] and [axis].

The [outOfRange] getter will return true if [pixels] is outside this defined range. The [atEdge] getter will return true if the [pixels] position equals either the [minScrollExtent] or the [maxScrollExtent].

The dimensions of the viewport in the given [axis] are described by [viewportDimension].

The above values are also exposed in terms of [extentBefore], [extentInside], and [extentAfter], which may be more useful for use cases such as scroll bars; for example, see [Scrollbar].

{@tool dartpad}
This sample shows how a [ScrollMetricsNotification] is dispatched when the [ScrollMetrics] changed as a result of resizing the [Viewport]. Press the floating action button to increase the scrollable window's size.

** See code in examples/api/lib/widgets/scroll_position/scroll_metrics_notification.0.dart **
{@end-tool}

See also:

- [FixedScrollMetrics], which is an immutable object that implements this interface.

## 实例属性

### atEdge
no setter
Whether the [pixels] value is exactly at the [minScrollExtent] or the [maxScrollExtent].

### axis
no setter
The axis in which the scroll view scrolls.

### axisDirection
no setter
The direction in which the scroll view scrolls.

### devicePixelRatio
no setter
The [FlutterView.devicePixelRatio] of the view that the [Scrollable] associated with this metrics object is drawn into.

### extentAfter
no setter
The quantity of content conceptually "below" the viewport in the scrollable. This is the content below the content described by [extentInside].

### extentBefore
no setter
The quantity of content conceptually "above" the viewport in the scrollable. This is the content above the content described by [extentInside].

### extentInside
no setter
The quantity of content conceptually "inside" the viewport in the scrollable (including empty space if the total amount of content is less than the [viewportDimension]).

The value is typically the extent of the viewport ([viewportDimension]) when [outOfRange] is false. It can be less when overscrolling.

The value is always non-negative, and less than or equal to [viewportDimension].

### extentTotal
no setter
The total quantity of content available.

This is the sum of [extentBefore], [extentInside], and [extentAfter], modulo any rounding errors.

### hasContentDimensions
no setter
Whether the [minScrollExtent] and the [maxScrollExtent] properties are available.

### hasPixels
no setter
Whether the [pixels] property is available.

### hasViewportDimension
no setter
Whether the [viewportDimension] property is available.

### maxScrollExtent
no setter
The maximum in-range value for [pixels].

The actual [pixels] value might be [outOfRange].

This value is typically greater than or equal to [minScrollExtent]. It can be infinity, if the scroll is unbounded.

For scrollables that lazily construct their contents, such as [ListView.builder], this value can be an estimate that changes as more children are laid out.

### minScrollExtent
no setter
The minimum in-range value for [pixels].

The actual [pixels] value might be [outOfRange].

This value is typically less than or equal to [maxScrollExtent]. It can be negative infinity, if the scroll is unbounded.

### outOfRange
no setter
Whether the [pixels] value is outside the [minScrollExtent] and [maxScrollExtent].

### pixels
no setter
The current scroll position, in logical pixels along the [axisDirection].

### viewportDimension
no setter
The extent of the viewport along the [axisDirection].

## 实例方法

### copyWith

```dart
ScrollMetrics copyWith({
  double? minScrollExtent,
  double? maxScrollExtent,
  double? pixels,
  double? viewportDimension,
  AxisDirection? axisDirection,
  double? devicePixelRatio,
})
```

Creates a [ScrollMetrics] that has the same properties as this object.

This is useful if this object is mutable, but you want to get a snapshot of the current state.

The named arguments allow the values to be adjusted in the process. This is useful to examine hypothetical situations, for example "would applying this delta unmodified take the position [outOfRange]?".

