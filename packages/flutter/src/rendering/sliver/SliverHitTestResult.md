---
title: SliverHitTestResult
slug: SliverHitTestResult-class
---

The result of performing a hit test on [RenderSliver]s.

An instance of this class is provided to [RenderSliver.hitTest] to record the result of the hit test.

## 构造函数

### new

```dart
SliverHitTestResult()
```

Creates an empty hit test result for hit testing on [RenderSliver].

### wrap

```dart
SliverHitTestResult.wrap(HitTestResult result)
```

Wraps `result` to create a [HitTestResult] that implements the [SliverHitTestResult] protocol for hit testing on [RenderSliver]s.

This method is used by [RenderObject]s that adapt between the [RenderSliver]-world and the non-[RenderSliver]-world to convert a (subtype of) [HitTestResult] to a [SliverHitTestResult] for hit testing on [RenderSliver]s.

The [HitTestEntry] instances added to the returned [SliverHitTestResult] are also added to the wrapped `result` (both share the same underlying data structure to store [HitTestEntry] instances).

See also:

- [HitTestResult.wrap], which turns a [SliverHitTestResult] back into a generic [HitTestResult].
- [BoxHitTestResult.wrap], which turns a [SliverHitTestResult] into a [BoxHitTestResult] for hit testing on [RenderBox] children.

## 实例方法

### addWithAxisOffset

```dart
bool addWithAxisOffset({
  required Offset? paintOffset,
  required double mainAxisOffset,
  required double crossAxisOffset,
  required double mainAxisPosition,
  required double crossAxisPosition,
  required SliverHitTest hitTest,
})
```

Transforms `mainAxisPosition` and `crossAxisPosition` to the local coordinate system of a child for hit-testing the child.

The actual hit testing of the child needs to be implemented in the provided `hitTest` callback, which is invoked with the transformed `position` as argument.

For the transform `mainAxisOffset` is subtracted from `mainAxisPosition` and `crossAxisOffset` is subtracted from `crossAxisPosition`.

The `paintOffset` describes how the paint position of a point painted at the provided `mainAxisPosition` and `crossAxisPosition` would change after `mainAxisOffset` and `crossAxisOffset` have been applied. This `paintOffset` is used to properly convert [PointerEvent]s to the local coordinate system of the event receiver.

The `paintOffset` may be null if `mainAxisOffset` and `crossAxisOffset` are both zero.

The function returns the return value of `hitTest`.

