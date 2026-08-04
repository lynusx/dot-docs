---
title: RenderBoxContainerDefaultsMixin
slug: RenderBoxContainerDefaultsMixin-mixin
---

A mixin that provides useful default behaviors for boxes with children managed by the [ContainerRenderObjectMixin] mixin.

By convention, this class doesn't override any members of the superclass. Instead, it provides helpful functions that subclasses can call as appropriate.

## 实例方法

### defaultComputeDistanceToFirstActualBaseline

```dart
double? defaultComputeDistanceToFirstActualBaseline(
  TextBaseline baseline,
)
```

Returns the baseline of the first child with a baseline.

Useful when the children are displayed vertically in the same order they appear in the child list.

### defaultComputeDistanceToHighestActualBaseline

```dart
double? defaultComputeDistanceToHighestActualBaseline(
  TextBaseline baseline,
)
```

Returns the minimum baseline value among every child.

Useful when the vertical position of the children isn't determined by the order in the child list.

### defaultHitTestChildren

```dart
bool defaultHitTestChildren(
  BoxHitTestResult result, {
  required Offset position,
})
```

Performs a hit test on each child by walking the child list backwards.

Stops walking once after the first child reports that it contains the given point. Returns whether any children contain the given point.

See also:

- [defaultPaint], which paints the children appropriate for this hit-testing strategy.

### defaultPaint

```dart
void defaultPaint(PaintingContext context, Offset offset)
```

Paints each child by walking the child list forwards.

See also:

- [defaultHitTestChildren], which implements hit-testing of the children in a manner appropriate for this painting strategy.

### getChildrenAsList

```dart
List<ChildType> getChildrenAsList()
```

Returns a list containing the children of this render object.

This function is useful when you need random-access to the children of this render object. If you're accessing the children in order, consider walking the child list directly.

