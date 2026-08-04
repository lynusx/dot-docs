---
title: RenderFittedBox
slug: RenderFittedBox-class
---

Scales and positions its child within itself according to [fit].

## 构造函数

### new

```dart
RenderFittedBox({
  BoxFit fit = BoxFit.contain,
  AlignmentGeometry alignment = Alignment.center,
  TextDirection? textDirection,
  RenderBox? child,
  Clip clipBehavior = Clip.none,
})
```

Scales and positions its child within itself.

## 实例属性

### alignment
no setter
How to align the child within its parent's bounds.

An alignment of (0.0, 0.0) aligns the child to the top-left corner of its parent's bounds. An alignment of (1.0, 0.5) aligns the child to the middle of the right edge of its parent's bounds.

If this is set to an [AlignmentDirectional] object, then [textDirection] must not be null.

### clipBehavior
no setter
{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.none].

### fit
no setter
How to inscribe the child into the space allocated during layout.

### textDirection
no setter
The text direction with which to resolve [alignment].

This may be changed to null, but only after [alignment] has been changed to a value that does not depend on the direction.

