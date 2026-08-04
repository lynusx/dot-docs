---
title: DragBoundaryDelegate
slug: DragBoundaryDelegate-class
---

The interface for defining the algorithm for a boundary that a specified shape is dragged within.

See also:
- [DragBoundary], an [InheritedWidget] that provides a [DragBoundaryDelegate] to its descendants.

`T` is a data class that defines the shape being dragged. For example, when dragging a rectangle within the boundary, `T` should be a `Rect`.

## 实例方法

### isWithinBoundary

```dart
bool isWithinBoundary(T draggedObject)
```

Returns whether the specified dragged object is within the boundary.

### nearestPositionWithinBoundary

```dart
T nearestPositionWithinBoundary(T draggedObject)
```

Returns the given dragged object after moving it fully inside the boundary with the shortest distance.

If the bounds cannot contain the dragged object, an exception is thrown.

