---
title: BoxConstraints
slug: BoxConstraints-class
---

Immutable layout constraints for [RenderBox] layout.

A [Size] respects a [BoxConstraints] if, and only if, all of the following relations hold:

- [minWidth] <= [Size.width] <= [maxWidth]
- [minHeight] <= [Size.height] <= [maxHeight]

The constraints themselves must satisfy these relations:

- 0.0 <= [minWidth] <= [maxWidth] <= [double.infinity]
- 0.0 <= [minHeight] <= [maxHeight] <= [double.infinity]

[double.infinity] is a legal value for each constraint.

## The box layout model

Render objects in the Flutter framework are laid out by a one-pass layout model which walks down the render tree passing constraints, then walks back up the render tree passing concrete geometry.

For boxes, the constraints are [BoxConstraints], which, as described herein, consist of four numbers: a minimum width [minWidth], a maximum width [maxWidth], a minimum height [minHeight], and a maximum height [maxHeight].

The geometry for boxes consists of a [Size], which must satisfy the constraints described above.

Each [RenderBox] (the objects that provide the layout models for box widgets) receives [BoxConstraints] from its parent, then lays out each of its children, then picks a [Size] that satisfies the [BoxConstraints].

Render objects position their children independently of laying them out. Frequently, the parent will use the children's sizes to determine their position. A child does not know its position and will not necessarily be laid out again, or repainted, if its position changes.

## Terminology

When the minimum constraints and the maximum constraint in an axis are the same, that axis is _tightly_ constrained. See: [ BoxConstraints.tightFor], [BoxConstraints.tightForFinite], [tighten], [hasTightWidth], [hasTightHeight], [isTight].

An axis with a minimum constraint of 0.0 is _loose_ (regardless of the maximum constraint; if it is also 0.0, then the axis is simultaneously tight and loose!). See: [BoxConstraints.loose], [loosen].

An axis whose maximum constraint is not infinite is _bounded_. See: [hasBoundedWidth], [hasBoundedHeight].

An axis whose maximum constraint is infinite is _unbounded_. An axis is _expanding_ if it is tightly infinite (its minimum and maximum constraints are both infinite). See: [BoxConstraints.expand].

An axis whose _minimum_ constraint is infinite is just said to be _infinite_ (since by definition the maximum constraint must also be infinite in that case). See: [hasInfiniteWidth], [hasInfiniteHeight].

A size is _constrained_ when it satisfies a [BoxConstraints] description. See: [constrain], [constrainWidth], [constrainHeight], [constrainDimensions], [constrainSizeAndAttemptToPreserveAspectRatio], [isSatisfiedBy].

## 构造函数

### new

```dart
const BoxConstraints({
  double minWidth = 0.0,
  double maxWidth = double.infinity,
  double minHeight = 0.0,
  double maxHeight = double.infinity,
})
```

Creates box constraints with the given constraints.

### expand

```dart
const BoxConstraints.expand({double? width, double? height})
```

Creates box constraints that expand to fill another box constraints.

If width or height is given, the constraints will require exactly the given value in the given dimension.

### fromViewConstraints

```dart
BoxConstraints.fromViewConstraints(ui.ViewConstraints constraints)
```

Creates box constraints that match the given view constraints.

### loose

```dart
BoxConstraints.loose(Size size)
```

Creates box constraints that forbid sizes larger than the given size.

### tight

```dart
BoxConstraints.tight(Size size)
```

Creates box constraints that is respected only by the given size.

### tightFor

```dart
const BoxConstraints.tightFor({double? width, double? height})
```

Creates box constraints that require the given width or height.

See also:

- [BoxConstraints.tightForFinite], which is similar but instead of being tight if the value is non-null, is tight if the value is not infinite.

### tightForFinite

```dart
const BoxConstraints.tightForFinite({
  double width = double.infinity,
  double height = double.infinity,
})
```

Creates box constraints that require the given width or height, except if they are infinite.

See also:

- [BoxConstraints.tightFor], which is similar but instead of being tight if the value is not infinite, is tight if the value is non-null.

## 静态方法

### lerp

```dart
BoxConstraints? lerp(BoxConstraints? a, BoxConstraints? b, double t)
```

Linearly interpolate between two BoxConstraints.

If either is null, this function interpolates from a [BoxConstraints] object whose fields are all set to 0.0.

{@macro dart.ui.shadow.lerp}

## 实例属性

### biggest
no setter
The biggest size that satisfies the constraints.

### flipped
no setter
A box constraints with the width and height constraints flipped.

### hasBoundedHeight
no setter
Whether there is an upper bound on the maximum height.

See also:

- [hasBoundedWidth], the equivalent for the horizontal axis.
- [hasInfiniteHeight], which describes whether the minimum height constraint is infinite.

### hasBoundedWidth
no setter
Whether there is an upper bound on the maximum width.

See also:

- [hasBoundedHeight], the equivalent for the vertical axis.
- [hasInfiniteWidth], which describes whether the minimum width constraint is infinite.

### hasInfiniteHeight
no setter
Whether the height constraint is infinite.

Such a constraint is used to indicate that a box should grow as large as some other constraint (in this case, vertically). If constraints are infinite, then they must have other (non-infinite) constraints [enforce]d upon them, or must be [tighten]ed, before they can be used to derive a [Size] for a [RenderBox.size].

See also:

- [hasInfiniteWidth], the equivalent for the horizontal axis.
- [hasBoundedHeight], which describes whether the maximum height constraint is finite.

### hasInfiniteWidth
no setter
Whether the width constraint is infinite.

Such a constraint is used to indicate that a box should grow as large as some other constraint (in this case, horizontally). If constraints are infinite, then they must have other (non-infinite) constraints [enforce]d upon them, or must be [tighten]ed, before they can be used to derive a [Size] for a [RenderBox.size].

See also:

- [hasInfiniteHeight], the equivalent for the vertical axis.
- [hasBoundedWidth], which describes whether the maximum width constraint is finite.

### hasTightHeight
no setter
Whether there is exactly one height value that satisfies the constraints.

### hasTightWidth
no setter
Whether there is exactly one width value that satisfies the constraints.

### isNormalized
override
no setter
Returns whether the object's constraints are normalized. Constraints are normalized if the minimums are less than or equal to the corresponding maximums.

For example, a BoxConstraints object with a minWidth of 100.0 and a maxWidth of 90.0 is not normalized.

Most of the APIs on BoxConstraints expect the constraints to be normalized and have undefined behavior when they are not. In debug mode, many of these APIs will assert if the constraints are not normalized.

### isTight
override
no setter
Whether there is exactly one size that satisfies the constraints.

### maxHeight
The maximum height that satisfies the constraints.

Might be [double.infinity].

### maxWidth
The maximum width that satisfies the constraints.

Might be [double.infinity].

### minHeight
The minimum height that satisfies the constraints.

### minWidth
The minimum width that satisfies the constraints.

### smallest
no setter
The smallest size that satisfies the constraints.

## 实例方法

### constrain

```dart
Size constrain(Size size)
```

Returns the size that both satisfies the constraints and is as close as possible to the given size.

See also:

- [constrainDimensions], which applies the same algorithm to separately provided widths and heights.

### constrainDimensions

```dart
Size constrainDimensions(double width, double height)
```

Returns the size that both satisfies the constraints and is as close as possible to the given width and height.

When you already have a [Size], prefer [constrain], which applies the same algorithm to a [Size] directly.

### constrainHeight

```dart
double constrainHeight([double height = double.infinity])
```

Returns the height that both satisfies the constraints and is as close as possible to the given height.

### constrainSizeAndAttemptToPreserveAspectRatio

```dart
Size constrainSizeAndAttemptToPreserveAspectRatio(Size size)
```

Returns a size that attempts to meet the following conditions, in order:

- The size must satisfy these constraints.
- The aspect ratio of the returned size matches the aspect ratio of the given size.
- The returned size is as big as possible while still being equal to or smaller than the given size.

### constrainWidth

```dart
double constrainWidth([double width = double.infinity])
```

Returns the width that both satisfies the constraints and is as close as possible to the given width.

### copyWith

```dart
BoxConstraints copyWith({
  double? minWidth,
  double? maxWidth,
  double? minHeight,
  double? maxHeight,
})
```

Creates a copy of this box constraints but with the given fields replaced with the new values.

### deflate

```dart
BoxConstraints deflate(EdgeInsetsGeometry edges)
```

Returns new box constraints that are smaller by the given edge dimensions.

### enforce

```dart
BoxConstraints enforce(BoxConstraints constraints)
```

Returns new box constraints that respect the given constraints while being as close as possible to the original constraints.

### heightConstraints

```dart
BoxConstraints heightConstraints()
```

Returns box constraints with the same height constraints but with unconstrained width.

### isSatisfiedBy

```dart
bool isSatisfiedBy(Size size)
```

Whether the given size satisfies the constraints.

### loosen

```dart
BoxConstraints loosen()
```

Returns new box constraints that remove the minimum width and height requirements.

### normalize

```dart
BoxConstraints normalize()
```

Returns a box constraints that [isNormalized].

The returned [maxWidth] is at least as large as the [minWidth]. Similarly, the returned [maxHeight] is at least as large as the [minHeight].

### tighten

```dart
BoxConstraints tighten({double? width, double? height})
```

Returns new box constraints with a tight width and/or height as close to the given width and height as possible while still respecting the original box constraints.

### widthConstraints

```dart
BoxConstraints widthConstraints()
```

Returns box constraints with the same width constraints but with unconstrained height.

## 操作符

### %

```dart
BoxConstraints operator %(double value)
```

Computes the remainder of each constraint parameter by the given value.

### *

```dart
BoxConstraints operator *(double factor)
```

Scales each constraint parameter by the given factor.

### /

```dart
BoxConstraints operator /(double factor)
```

Scales each constraint parameter by the inverse of the given factor.

### ~/

```dart
BoxConstraints operator ~/(double factor)
```

Scales each constraint parameter by the inverse of the given factor, rounded to the nearest integer.

