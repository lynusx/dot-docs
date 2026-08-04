---
title: RenderFlex
slug: RenderFlex-class
---

Displays its children in a one-dimensional array.

## Layout algorithm

_This section describes how the framework causes [RenderFlex] to position its children._ _See [BoxConstraints] for an introduction to box layout models._

Layout for a [RenderFlex] proceeds in six steps:

1. Layout each child with a null or zero flex factor with unbounded main axis constraints and the incoming cross axis constraints. If the [crossAxisAlignment] is [CrossAxisAlignment.stretch], instead use tight cross axis constraints that match the incoming max extent in the cross axis. 2. Divide the remaining main axis space among the children with non-zero flex factors according to their flex factor. For example, a child with a flex factor of 2.0 will receive twice the amount of main axis space as a child with a flex factor of 1.0. 3. Layout each of the remaining children with the same cross axis constraints as in step 1, but instead of using unbounded main axis constraints, use max axis constraints based on the amount of space allocated in step 2. Children with [Flexible.fit] properties that are [FlexFit.tight] are given tight constraints (i.e., forced to fill the allocated space), and children with [Flexible.fit] properties that are [FlexFit.loose] are given loose constraints (i.e., not forced to fill the allocated space). 4. The cross axis extent of the [RenderFlex] is the maximum cross axis extent of the children (which will always satisfy the incoming constraints). 5. The main axis extent of the [RenderFlex] is determined by the [mainAxisSize] property. If the [mainAxisSize] property is [MainAxisSize.max], then the main axis extent of the [RenderFlex] is the max extent of the incoming main axis constraints. If the [mainAxisSize] property is [MainAxisSize.min], then the main axis extent of the [Flex] is the sum of the main axis extents of the children (subject to the incoming constraints). 6. Determine the position for each child according to the [mainAxisAlignment] and the [crossAxisAlignment]. For example, if the [mainAxisAlignment] is [MainAxisAlignment.spaceBetween], any main axis space that has not been allocated to children is divided evenly and placed between the children.

See also:

- [Flex], the widget equivalent.
- [Row] and [Column], direction-specific variants of [Flex].

## 构造函数

### new

```dart
RenderFlex({
  List<RenderBox>? children,
  Axis direction = Axis.horizontal,
  MainAxisSize mainAxisSize = MainAxisSize.max,
  MainAxisAlignment mainAxisAlignment = MainAxisAlignment.start,
  CrossAxisAlignment crossAxisAlignment = CrossAxisAlignment.center,
  TextDirection? textDirection,
  VerticalDirection verticalDirection = VerticalDirection.down,
  TextBaseline? textBaseline,
  Clip clipBehavior = Clip.none,
  double spacing = 0.0,
})
```

Creates a flex render object.

By default, the flex layout is horizontal and children are aligned to the start of the main axis and the center of the cross axis.

## 实例属性

### clipBehavior
no setter
{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.none].

### crossAxisAlignment
no setter
How the children should be placed along the cross axis.

If the [direction] is [Axis.horizontal], and the [crossAxisAlignment] is either [CrossAxisAlignment.start] or [CrossAxisAlignment.end], then the [verticalDirection] must not be null.

If the [direction] is [Axis.vertical], and the [crossAxisAlignment] is either [CrossAxisAlignment.start] or [CrossAxisAlignment.end], then the [textDirection] must not be null.

### direction
no setter
The direction to use as the main axis.

### mainAxisAlignment
no setter
How the children should be placed along the main axis.

If the [direction] is [Axis.horizontal], and the [mainAxisAlignment] is either [MainAxisAlignment.start] or [MainAxisAlignment.end], then the [textDirection] must not be null.

If the [direction] is [Axis.vertical], and the [mainAxisAlignment] is either [MainAxisAlignment.start] or [MainAxisAlignment.end], then the [verticalDirection] must not be null.

### mainAxisSize
no setter
How much space should be occupied in the main axis.

After allocating space to children, there might be some remaining free space. This value controls whether to maximize or minimize the amount of free space, subject to the incoming layout constraints.

If some children have a non-zero flex factors (and none have a fit of [FlexFit.loose]), they will expand to consume all the available space and there will be no remaining free space to maximize or minimize, making this value irrelevant to the final layout.

### spacing
no setter
{@template flutter.rendering.RenderFlex.spacing}
How much space to place between children in the main axis.

The spacing is only applied between children in the main axis.

If the [spacing] is 10.0 and the [mainAxisAlignment] is [MainAxisAlignment.start], then the first child will be placed at the start of the main axis, and the second child will be placed 10.0 pixels after the first child in the main axis, and so on. The [spacing] is not applied before the first child or after the last child.

If the [spacing] is 10.0 and the [mainAxisAlignment] is [MainAxisAlignment.end], then the last child will be placed at the end of the main axis, and the second-to-last child will be placed 10.0 pixels before the last child in the main axis, and so on. The [spacing] is not applied before the first child or after the last child.

If the [spacing] is 10.0 and the [mainAxisAlignment] is [MainAxisAlignment.center], then the children will be placed in the center of the main axis with 10.0 pixels of space between the children. The [spacing] is not applied before the first child or after the last child.

If the [spacing] is 10.0 and the [mainAxisAlignment] is [MainAxisAlignment.spaceBetween], then there will be a minimum of 10.0 pixels of space between each child in the main axis. If the free space is 100.0 pixels between the two children, then the minimum space between the children will be 10.0 pixels and the remaining 90.0 pixels will be the free space between the children. The [spacing] is not applied before the first child or after the last child.

If the [spacing] is 10.0 and the [mainAxisAlignment] is [MainAxisAlignment.spaceAround], then there will be a minimum of 10.0 pixels of space between each child in the main axis, and the remaining free space will be placed between the children as well as before the first child and after the last child. The [spacing] is not applied before the first child or after the last child.

If the [spacing] is 10.0 and the [mainAxisAlignment] is [MainAxisAlignment.spaceEvenly], then there will be a minimum of 10.0 pixels of space between each child in the main axis, and the remaining free space will be evenly placed between the children as well as before the first child and after the last child. The [spacing] is not applied before the first child or after the last child.

When the [spacing] is non-zero, the layout size will be larger than the sum of the children's layout sizes in the main axis.

When the total children's layout sizes and total spacing between the children is greater than the maximum constraints in the main axis, then the children will overflow. For example, if there are two children and the maximum constraint is 100.0 pixels, the children's layout sizes are 50.0 pixels each, and the spacing is 10.0 pixels, then the children will overflow by 10.0 pixels.

Defaults to 0.0.
{@endtemplate}

### textBaseline
no setter
If aligning items according to their baseline, which baseline to use.

Must not be null if [crossAxisAlignment] is [CrossAxisAlignment.baseline].

### textDirection
no setter
Determines the order to lay children out horizontally and how to interpret `start` and `end` in the horizontal direction.

If the [direction] is [Axis.horizontal], this controls the order in which children are positioned (left-to-right or right-to-left), and the meaning of the [mainAxisAlignment] property's [MainAxisAlignment.start] and [MainAxisAlignment.end] values.

If the [direction] is [Axis.horizontal], and either the [mainAxisAlignment] is either [MainAxisAlignment.start] or [MainAxisAlignment.end], or there's more than one child, then the [textDirection] must not be null.

If the [direction] is [Axis.vertical], this controls the meaning of the [crossAxisAlignment] property's [CrossAxisAlignment.start] and [CrossAxisAlignment.end] values.

If the [direction] is [Axis.vertical], and the [crossAxisAlignment] is either [CrossAxisAlignment.start] or [CrossAxisAlignment.end], then the [textDirection] must not be null.

### verticalDirection
no setter
Determines the order to lay children out vertically and how to interpret `start` and `end` in the vertical direction.

If the [direction] is [Axis.vertical], this controls which order children are painted in (down or up), the meaning of the [mainAxisAlignment] property's [MainAxisAlignment.start] and [MainAxisAlignment.end] values.

If the [direction] is [Axis.vertical], and either the [mainAxisAlignment] is either [MainAxisAlignment.start] or [MainAxisAlignment.end], or there's more than one child, then the [verticalDirection] must not be null.

If the [direction] is [Axis.horizontal], this controls the meaning of the [crossAxisAlignment] property's [CrossAxisAlignment.start] and [CrossAxisAlignment.end] values.

If the [direction] is [Axis.horizontal], and the [crossAxisAlignment] is either [CrossAxisAlignment.start] or [CrossAxisAlignment.end], then the [verticalDirection] must not be null.

