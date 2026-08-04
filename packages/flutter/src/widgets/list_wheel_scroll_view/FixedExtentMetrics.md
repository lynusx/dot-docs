---
title: FixedExtentMetrics
slug: FixedExtentMetrics-class
---

Metrics for a [ScrollPosition] to a scroll view with fixed item sizes.

The metrics are available on [ScrollNotification]s generated from a scroll views such as [ListWheelScrollView]s with a [FixedExtentScrollController] and exposes the current [itemIndex] and the scroll view's extents.

`FixedExtent` refers to the fact that the scrollable items have the same size. This is distinct from `Fixed` in the parent class name's [FixedScrollMetrics] which refers to its immutability.

## 构造函数

### new

```dart
FixedExtentMetrics({
  required double? minScrollExtent,
  required double? maxScrollExtent,
  required double? pixels,
  required double? viewportDimension,
  required AxisDirection axisDirection,
  required int itemIndex,
  required double devicePixelRatio,
})
```

Creates an immutable snapshot of values associated with a [ListWheelScrollView].

## 实例属性

### itemIndex
The scroll view's currently selected item index.

