---
title: RenderStack
slug: RenderStack-class
---

Implements the stack layout algorithm.

In a stack layout, the children are positioned on top of each other in the order in which they appear in the child list. First, the non-positioned children (those with null values for top, right, bottom, and left) are laid out and initially placed in the upper-left corner of the stack. The stack is then sized to enclose all of the non-positioned children. If there are no non-positioned children, the stack becomes as large as possible.

The final location of non-positioned children is determined by the alignment parameter. The left of each non-positioned child becomes the difference between the stack's width and the child's width multiplied by (alignment.x + 1.0) / 2.0. The top of each non-positioned child is computed similarly from the stack's height, the child's height, and `alignment.y`.

So if the alignment x and y properties are -1.0, then the non-positioned children remain in the upper-left corner (the top-start). If the alignment x and y properties are 0.0, then the non-positioned children are centered within the stack.

Next, the positioned children are laid out. If a child has top and bottom values that are both non-null, the child is given a fixed height determined by subtracting the sum of the top and bottom values from the height of the stack. Similarly, if the child has right and left values that are both non-null, the child is given a fixed width derived from the stack's width. Otherwise, the child is given unbounded constraints in the non-fixed dimensions.

Once the child is laid out, the stack positions the child according to the top, right, bottom, and left properties of their [StackParentData]. For example, if the bottom value is 10.0, the bottom edge of the child will be inset 10.0 pixels from the bottom edge of the stack. If the child extends beyond the bounds of the stack, the stack will clip the child's painting to the bounds of the stack.

See also:

- [RenderFlow]

## 构造函数

### new

```dart
RenderStack({
  List<RenderBox>? children,
  AlignmentGeometry alignment = AlignmentDirectional.topStart,
  TextDirection? textDirection,
  StackFit fit = StackFit.loose,
  Clip clipBehavior = Clip.hardEdge,
})
```

Creates a stack render object.

By default, the non-positioned children of the stack are aligned by their top left corners.

## 静态方法

### getIntrinsicDimension

```dart
double getIntrinsicDimension(
  RenderBox? firstChild,
  double Function(RenderBox child) mainChildSizeGetter,
)
```

Helper function for calculating the intrinsics metrics of a Stack.

### layoutPositionedChild

```dart
bool layoutPositionedChild(
  RenderBox child,
  StackParentData childParentData,
  Size size,
  Alignment alignment,
)
```

Lays out the positioned `child` according to `alignment` within a Stack of `size`.

Returns true when the child has visual overflow.

## 实例属性

### alignment
no setter
How to align the non-positioned or partially-positioned children in the stack.

The non-positioned children are placed relative to each other such that the points determined by [alignment] are co-located. For example, if the [alignment] is [Alignment.topLeft], then the top left corner of each non-positioned child will be located at the same global coordinate.

Partially-positioned children, those that do not specify an alignment in a particular axis (e.g. that have neither `top` nor `bottom` set), use the alignment to determine how they should be positioned in that under-specified axis.

If this is set to an [AlignmentDirectional] object, then [textDirection] must not be null.

### clipBehavior
no setter
{@macro flutter.material.Material.clipBehavior}

Stacks only clip children whose geometry overflow the stack. A child that paints outside its bounds (e.g. a box with a shadow) will not be clipped, regardless of the value of this property. Similarly, a child that itself has a descendant that overflows the stack will not be clipped, as only the geometry of the stack's direct children are considered.

To clip children whose geometry does not overflow the stack, consider using a [RenderClipRect] render object.

Defaults to [Clip.hardEdge].

### fit
no setter
How to size the non-positioned children in the stack.

The constraints passed into the [RenderStack] from its parent are either loosened ([StackFit.loose]) or tightened to their biggest size ([StackFit.expand]).

### textDirection
no setter
The text direction with which to resolve [alignment].

This may be changed to null, but only after the [alignment] has been changed to a value that does not depend on the direction.

## 实例方法

### paintStack

```dart
void paintStack(PaintingContext context, Offset offset)
```

Override in subclasses to customize how the stack paints.

By default, the stack uses [defaultPaint]. This function is called by [paint] after potentially applying a clip to contain visual overflow.

