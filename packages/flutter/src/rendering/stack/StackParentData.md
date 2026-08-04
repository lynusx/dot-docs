---
title: StackParentData
slug: StackParentData-class
---

Parent data for use with [RenderStack].

## 实例属性

### bottom
The distance by which the child's bottom edge is inset from the bottom of the stack.

### height
The child's height.

Ignored if both top and bottom are non-null.

### isPositioned
no setter
Whether this child is considered positioned.

A child is positioned if any of the top, right, bottom, or left properties are non-null. Positioned children do not factor into determining the size of the stack but are instead placed relative to the non-positioned children in the stack.

### left
The distance by which the child's left edge is inset from the left of the stack.

### rect
no setter
Get or set the current values in terms of a RelativeRect object.

### right
The distance by which the child's right edge is inset from the right of the stack.

### top
The distance by which the child's top edge is inset from the top of the stack.

### width
The child's width.

Ignored if both left and right are non-null.

## 实例方法

### positionedChildConstraints

```dart
BoxConstraints positionedChildConstraints(Size stackSize)
```

Computes the [BoxConstraints] the stack layout algorithm would give to this child, given the [Size] of the stack.

This method should only be called when [isPositioned] is true for the child.

