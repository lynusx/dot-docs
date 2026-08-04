---
title: RenderBaseline
slug: RenderBaseline-class
---

Shifts the child down such that the child's baseline (or the bottom of the child, if the child has no baseline) is [baseline] logical pixels below the top of this box, then sizes this box to contain the child.

If [baseline] is less than the distance from the top of the child to the baseline of the child, then the child will overflow the top of the box. This is typically not desirable, in particular, that part of the child will not be found when doing hit tests, so the user cannot interact with that part of the child.

This box will be sized so that its bottom is coincident with the bottom of the child. This means if this box shifts the child down, there will be space between the top of this box and the top of the child, but there is never space between the bottom of the child and the bottom of the box.

## 构造函数

### new

```dart
RenderBaseline({
  RenderBox? child,
  required double baseline,
  required TextBaseline baselineType,
})
```

Creates a [RenderBaseline] object.

## 实例属性

### baseline
no setter
The number of logical pixels from the top of this box at which to position the child's baseline.

### baselineType
no setter
The type of baseline to use for positioning the child.

