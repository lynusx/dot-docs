---
title: RenderPadding
slug: RenderPadding-class
---

Insets its child by the given padding.

When passing layout constraints to its child, padding shrinks the constraints by the given padding, causing the child to layout at a smaller size. Padding then sizes itself to its child's size, inflated by the padding, effectively creating empty space around the child.

## 构造函数

### new

```dart
RenderPadding({
  required EdgeInsetsGeometry padding,
  TextDirection? textDirection,
  RenderBox? child,
})
```

Creates a render object that insets its child.

The [padding] argument must have non-negative insets.

## 实例属性

### padding
no setter
The amount to pad the child in each dimension.

If this is set to an [EdgeInsetsDirectional] object, then [textDirection] must not be null.

### textDirection
no setter
The text direction with which to resolve [padding].

This may be changed to null, but only after the [padding] has been changed to a value that does not depend on the direction.

