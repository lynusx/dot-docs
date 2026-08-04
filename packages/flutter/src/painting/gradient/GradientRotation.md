---
title: GradientRotation
slug: GradientRotation-class
---

A [GradientTransform] that rotates the gradient around the center-point of its bounding box.

{@tool snippet}

This sample would rotate a sweep gradient by a quarter turn clockwise:

```dart
const SweepGradient gradient = SweepGradient(
  colors: <Color>[Color(0xFFFFFFFF), Color(0xFF009900)],
  transform: GradientRotation(math.pi/4),
);
```
{@end-tool}

## 构造函数

### new

```dart
const GradientRotation(double radians)
```

Constructs a [GradientRotation] for the specified angle.

The angle is in radians in the clockwise direction.

## 实例属性

### radians
The angle of rotation in radians in the clockwise direction.

