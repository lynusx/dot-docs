---
title: SizedOverflowBox
slug: SizedOverflowBox-class
---

A widget that is a specific size but passes its original constraints through to its child, which may then overflow.

See also:

- [OverflowBox], A widget that imposes different constraints on its child than it gets from its parent, possibly allowing the child to overflow the parent.
- [ConstrainedBox], a widget that imposes additional constraints on its child.
- [UnconstrainedBox], a container that tries to let its child draw without constraints.
- The [catalog of layout widgets](https://flutter.dev/widgets/layout/).

## 构造函数

### new

```dart
const SizedOverflowBox({
  Key? key,
  required Size size,
  AlignmentGeometry alignment = Alignment.center,
  Widget? child,
})
```

Creates a widget of a given size that lets its child overflow.

## 实例属性

### alignment
How to align the child.

The x and y values of the alignment control the horizontal and vertical alignment, respectively. An x value of -1.0 means that the left edge of the child is aligned with the left edge of the parent whereas an x value of 1.0 means that the right edge of the child is aligned with the right edge of the parent. Other values interpolate (and extrapolate) linearly. For example, a value of 0.0 means that the center of the child is aligned with the center of the parent.

Defaults to [Alignment.center].

See also:

- [Alignment], a class with convenient constants typically used to specify an [AlignmentGeometry].
- [AlignmentDirectional], like [Alignment] for specifying alignments relative to text direction.

### size
The size this widget should attempt to be.

