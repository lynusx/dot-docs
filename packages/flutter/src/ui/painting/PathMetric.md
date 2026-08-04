---
title: PathMetric
slug: PathMetric-class
---

Utilities for measuring a [Path] and extracting sub-paths.

Iterate over the object returned by [Path.computeMetrics] to obtain [PathMetric] objects. Callers that want to randomly access elements or iterate multiple times should use `path.computeMetrics().toList()`, since [PathMetrics] does not memoize.

Once created, the metrics are only valid for the path as it was specified when [Path.computeMetrics] was called. If additional contours are added or any contours are updated, the metrics need to be recomputed. Previously created metrics will still refer to a snapshot of the path at the time they were computed, rather than to the actual metrics for the new mutations to the path.

## 实例属性

### contourIndex
The zero-based index of the contour.

[Path] objects are made up of zero or more contours. The first contour is created once a drawing command (e.g. [Path.lineTo]) is issued. A [Path.moveTo] command after a drawing command may create a new contour, although it may not if optimizations are applied that determine the move command did not actually result in moving the pen.

This property is only valid with reference to its original iterator and the contours of the path at the time the path's metrics were computed. If additional contours were added or existing contours updated, this metric will be invalid for the current state of the path.

### isClosed
Whether the contour is closed.

Returns true if the contour ends with a call to [Path.close] (which may have been implied when using methods like [Path.addRect]) or if `forceClosed` was specified as true in the call to [Path.computeMetrics]. Returns false otherwise.

### length
Return the total length of the current contour.

The length may be calculated from an approximation of the geometry originally added. For this reason, it is not recommended to rely on this property for mathematically correct lengths of common shapes.

## 实例方法

### extractPath

```dart
Path extractPath(
  double start,
  double end, {
  bool startWithMoveTo = true,
})
```

Given a start and end distance, return the intervening segment(s).

`start` and `end` are clamped to legal values (0..[length]) Begin the segment with a moveTo if `startWithMoveTo` is true.

### getTangentForOffset

```dart
Tangent? getTangentForOffset(double distance)
```

Computes the position of the current contour at the given offset, and the angle of the path at that point.

For example, calling this method with a distance of 1.41 for a line from 0.0,0.0 to 2.0,2.0 would give a point 1.0,1.0 and the angle 45 degrees (but in radians).

Returns null if the contour has zero [length].

The distance is clamped to the [length] of the current contour.

