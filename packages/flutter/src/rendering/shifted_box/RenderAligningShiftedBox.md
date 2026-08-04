---
title: RenderAligningShiftedBox
slug: RenderAligningShiftedBox-class
---

Abstract class for one-child-layout render boxes that use a [AlignmentGeometry] to align their children.

## 构造函数

### new

```dart
RenderAligningShiftedBox({
  AlignmentGeometry alignment = Alignment.center,
  required TextDirection? textDirection,
  RenderBox? child,
})
```

Initializes member variables for subclasses.

The [textDirection] must be non-null if the [alignment] is direction-sensitive.

## 实例属性

### alignment
no setter
How to align the child.

The x and y values of the alignment control the horizontal and vertical alignment, respectively. An x value of -1.0 means that the left edge of the child is aligned with the left edge of the parent whereas an x value of 1.0 means that the right edge of the child is aligned with the right edge of the parent. Other values interpolate (and extrapolate) linearly. For example, a value of 0.0 means that the center of the child is aligned with the center of the parent.

If this is set to an [AlignmentDirectional] object, then [textDirection] must not be null.

### alignment
Sets the alignment to a new value, and triggers a layout update.

### resolvedAlignment
no setter
The [Alignment] to use for aligning the child.

This is the [alignment] resolved against [textDirection]. Subclasses should use [resolvedAlignment] instead of [alignment] directly, for computing the child's offset.

The [performLayout] method will be called when the value changes.

### textDirection
no setter
The text direction with which to resolve [alignment].

This may be changed to null, but only after [alignment] has been changed to a value that does not depend on the direction.

## 实例方法

### alignChild

```dart
void alignChild()
```

Apply the current [alignment] to the [child].

Subclasses should call this method if they have a child, to have this class perform the actual alignment. If there is no child, do not call this method.

This method must be called after the child has been laid out and this object's own size has been set.

