---
title: FractionallySizedBox
slug: FractionallySizedBox-class
---

A widget that sizes its child to a fraction of the total available space. For more details about the layout algorithm, see [RenderFractionallySizedOverflowBox].

{@youtube 560 315 https://www.youtube.com/watch?v=PEsY654EGZ0}

{@tool dartpad}
This sample shows a [FractionallySizedBox] whose one child is 50% of the box's size per the width and height factor parameters, and centered within that box by the alignment parameter.

** See code in examples/api/lib/widgets/basic/fractionally_sized_box.0.dart **
{@end-tool}

See also:

- [Align], which sizes itself based on its child's size and positions the child according to an [Alignment] value.
- [OverflowBox], a widget that imposes different constraints on its child than it gets from its parent, possibly allowing the child to overflow the parent.
- The [catalog of layout widgets](https://flutter.dev/widgets/layout/).

## 构造函数

### new

```dart
const FractionallySizedBox({
  Key? key,
  AlignmentGeometry alignment = Alignment.center,
  double? widthFactor,
  double? heightFactor,
  Widget? child,
})
```

Creates a widget that sizes its child to a fraction of the total available space.

If non-null, the [widthFactor] and [heightFactor] arguments must be non-negative.

## 实例属性

### alignment
{@template flutter.widgets.basic.fractionallySizedBox.alignment}
How to align the child.

The x and y values of the alignment control the horizontal and vertical alignment, respectively. An x value of -1.0 means that the left edge of the child is aligned with the left edge of the parent whereas an x value of 1.0 means that the right edge of the child is aligned with the right edge of the parent. Other values interpolate (and extrapolate) linearly. For example, a value of 0.0 means that the center of the child is aligned with the center of the parent.

Defaults to [Alignment.center].

See also:

- [Alignment], a class with convenient constants typically used to specify an [AlignmentGeometry].
- [AlignmentDirectional], like [Alignment] for specifying alignments relative to text direction.
{@endtemplate}

### heightFactor
{@template flutter.widgets.basic.fractionallySizedBox.heightFactor}
If non-null, the fraction of the incoming height given to the child.

If non-null, the child is given a tight height constraint that is the max incoming height constraint multiplied by this factor.

If null, the incoming height constraints are passed to the child unmodified.
{@endtemplate}

### widthFactor
{@template flutter.widgets.basic.fractionallySizedBox.widthFactor}
If non-null, the fraction of the incoming width given to the child.

If non-null, the child is given a tight width constraint that is the max incoming width constraint multiplied by this factor.

If null, the incoming width constraints are passed to the child unmodified.
{@endtemplate}

