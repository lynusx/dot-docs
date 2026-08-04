---
title: DragBoundary
slug: DragBoundary-class
---

Provides a [DragBoundaryDelegate] for its descendants whose bounds are those defined by this widget.

[forRectOf] and [forRectMaybeOf] returns a delegate for a drag object of type [Rect].

{@tool dartpad}
This example demonstrates dragging a red box, constrained within the bounds of a green box.

** See code in examples/api/lib/widgets/gesture_detector/gesture_detector.3.dart **
{@end-tool}

## 构造函数

### new

```dart
const DragBoundary({required Widget child, Key? key})
```

Creates a widget that provides a boundary to its descendants.

## 静态方法

### forRectMaybeOf

```dart
DragBoundaryDelegate<Rect>? forRectMaybeOf(
  BuildContext context, {
  bool useGlobalPosition = true,
})
```

{@macro flutter.widgets.DragBoundary.forRectOf}

returns null if not ancestor is found.

### forRectOf

```dart
DragBoundaryDelegate<Rect> forRectOf(
  BuildContext context, {
  bool useGlobalPosition = true,
})
```

{@template flutter.widgets.DragBoundary.forRectOf}
Retrieve the [DragBoundary] from the nearest ancestor to get its [DragBoundaryDelegate] of [Rect].

The [useGlobalPosition] specifies whether to retrieve the [DragBoundaryDelegate] of type [Rect] in global coordinates. If false, the local coordinates of the boundary are used. Defaults to true.
{@endtemplate}

If no [DragBoundary] ancestor is found, the delegate will return a delegate that allows the drag object to move freely.

