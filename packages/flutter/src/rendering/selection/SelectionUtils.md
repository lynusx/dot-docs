---
title: SelectionUtils
slug: SelectionUtils-class
---

A utility class that provides useful methods for handling selection events.

## 静态方法

### adjustDragOffset

```dart
Offset adjustDragOffset(
  Rect targetRect,
  Offset point, {
  TextDirection direction = TextDirection.ltr,
})
```

Adjusts the dragging offset based on the target rect.

This method moves the offsets to be within the target rect in case they are outside the rect.

This is used in the case where a drag happens outside of the rectangle of a [Selectable].

The logic works as the following: ![](https://flutter.github.io/assets-for-api-docs/assets/rendering/adjust_drag_offset.png)

For points inside the rect: Their effective locations are unchanged.

For points in Area 1: Move them to top-left of the rect if text direction is ltr, or top-right if rtl.

For points in Area 2: Move them to bottom-right of the rect if text direction is ltr, or bottom-left if rtl.

### getResultBasedOnRect

```dart
SelectionResult getResultBasedOnRect(Rect targetRect, Offset point)
```

Determines [SelectionResult] purely based on the target rectangle.

This method returns [SelectionResult.end] if the `point` is inside the `targetRect`. Returns [SelectionResult.previous] if the `point` is considered to be lower than `targetRect` in screen order. Returns [SelectionResult.next] if the point is considered to be higher than `targetRect` in screen order.

