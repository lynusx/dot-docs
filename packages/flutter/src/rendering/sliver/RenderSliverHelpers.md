---
title: RenderSliverHelpers
slug: RenderSliverHelpers-mixin
---

Mixin for [RenderSliver] subclasses that provides some utility functions.

## 实例方法

### applyPaintTransformForBoxChild

```dart
void applyPaintTransformForBoxChild(
  RenderBox child,
  Matrix4 transform,
)
```

Utility function for [applyPaintTransform] for use when the children are [RenderBox] widgets.

This function turns the value returned by [childMainAxisPosition] and [childCrossAxisPosition]for the child in question into a translation that it then applies to the given matrix.

Calling this for a child that is not visible is not valid.

### hitTestBoxChild

```dart
bool hitTestBoxChild(
  BoxHitTestResult result,
  RenderBox child, {
  required double mainAxisPosition,
  required double crossAxisPosition,
})
```

Utility function for [hitTestChildren] for use when the children are [RenderBox] widgets.

This function takes care of converting the position from the sliver coordinate system to the Cartesian coordinate system used by [RenderBox].

This function relies on [childMainAxisPosition] to determine the position of child in question.

Calling this for a child that is not visible is not valid.

