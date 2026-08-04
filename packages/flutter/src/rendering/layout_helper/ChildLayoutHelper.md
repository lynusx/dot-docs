---
title: ChildLayoutHelper
slug: ChildLayoutHelper-class
---

A collection of static functions to layout a [RenderBox] child with the given set of [BoxConstraints].

All of the functions adhere to the [ChildLayouter] signature.

## 静态方法

### dryLayoutChild

```dart
Size dryLayoutChild(RenderBox child, BoxConstraints constraints)
```

Returns the [Size] that the [RenderBox] would have if it were to be laid out with the given [BoxConstraints].

This method calls [RenderBox.getDryLayout] on the given [RenderBox].

This method should only be called by the parent of the provided [RenderBox] child as it binds parent and child together (if the child is marked as dirty, the child will also be marked as dirty).

See also:

- [layoutChild], which actually lays out the child with the given constraints.

### getBaseline

```dart
double? getBaseline(
  RenderBox child,
  BoxConstraints constraints,
  TextBaseline baseline,
)
```

Convenience function that calls [RenderBox.getDistanceToBaseline].

The given `child` must be already laid out with `constraints`.

### getDryBaseline

```dart
double? getDryBaseline(
  RenderBox child,
  BoxConstraints constraints,
  TextBaseline baseline,
)
```

Convenience function that calls [RenderBox.getDryBaseline].

### layoutChild

```dart
Size layoutChild(RenderBox child, BoxConstraints constraints)
```

Lays out the [RenderBox] with the given constraints and returns its [Size].

This method calls [RenderBox.layout] on the given [RenderBox] with `parentUsesSize` set to true to receive its [Size].

This method should only be called by the parent of the provided [RenderBox] child as it binds parent and child together (if the child is marked as dirty, the child will also be marked as dirty).

See also:

- [dryLayoutChild], which does not perform a real layout of the child.

