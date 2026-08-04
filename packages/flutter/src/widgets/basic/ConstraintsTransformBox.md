---
title: ConstraintsTransformBox
slug: ConstraintsTransformBox-class
---

A container widget that applies an arbitrary transform to its constraints, and sizes its child using the resulting [BoxConstraints], optionally clipping, or treating the overflow as an error.

This container sizes its child using a [BoxConstraints] created by applying [constraintsTransform] to its own constraints. This container will then attempt to adopt the same size, within the limits of its own constraints. If it ends up with a different size, it will align the child based on [alignment]. If the container cannot expand enough to accommodate the entire child, the child will be clipped if [clipBehavior] is not [Clip.none].

In debug mode, if [clipBehavior] is [Clip.none] and the child overflows the container, a warning will be printed on the console, and black and yellow striped areas will appear where the overflow occurs.

When [child] is null, this widget becomes as small as possible and never overflows.

This widget can be used to ensure some of [child]'s natural dimensions are honored, and get an early warning otherwise during development. For instance, if [child] requires a minimum height to fully display its content, [constraintsTransform] can be set to [maxHeightUnconstrained], so that if the parent [RenderObject] fails to provide enough vertical space, a warning will be displayed in debug mode, while still allowing [child] to grow vertically:

{@tool snippet}

In the following snippet, the [Card] is guaranteed to be at least as tall as its "natural" height. Unlike [UnconstrainedBox], it will become taller if its "natural" height is smaller than 40 px. If the [Container] isn't high enough to show the full content of the [Card], in debug mode a warning will be given.

```dart
Container(
  constraints: const BoxConstraints(minHeight: 40, maxHeight: 100),
  alignment: Alignment.center,
  child: const ConstraintsTransformBox(
    constraintsTransform: ConstraintsTransformBox.maxHeightUnconstrained,
    child: Card(child: Text('Hello World!')),
  )
)
```
{@end-tool}

See also:

- [ConstrainedBox], which renders a box which imposes constraints on its child.
- [OverflowBox], a widget that imposes additional constraints on its child, and allows the child to overflow itself.
- [UnconstrainedBox] which allows its children to render themselves unconstrained and expands to fit them.

## 构造函数

### new

```dart
const ConstraintsTransformBox({
  Key? key,
  Widget? child,
  TextDirection? textDirection,
  AlignmentGeometry alignment = Alignment.center,
  required BoxConstraintsTransform constraintsTransform,
  Clip clipBehavior = Clip.none,
  String debugTransformType = '',
})
```

Creates a widget that uses a function to transform the constraints it passes to its child. If the child overflows the parent's constraints, a warning will be given in debug mode.

The `debugTransformType` argument adds a debug label to this widget.

The `alignment`, `clipBehavior` and `constraintsTransform` arguments must not be null.

## 静态方法

### heightUnconstrained

```dart
BoxConstraints heightUnconstrained(BoxConstraints constraints)
```

A [BoxConstraintsTransform] that removes the height constraints from the input.

Setting [constraintsTransform] to this allows [child] to render at its "natural" height (equivalent to an [UnconstrainedBox] with `constrainedAxis` set to [Axis.vertical]).

### maxHeightUnconstrained

```dart
BoxConstraints maxHeightUnconstrained(BoxConstraints constraints)
```

A [BoxConstraintsTransform] that removes the `maxHeight` constraint from the input.

Setting [constraintsTransform] to this allows [child] to render at its "natural" height or the `minHeight` of the incoming [BoxConstraints], whichever is larger.

### maxUnconstrained

```dart
BoxConstraints maxUnconstrained(BoxConstraints constraints)
```

A [BoxConstraintsTransform] that removes both the `maxWidth` and the `maxHeight` constraints from the input.

Setting [constraintsTransform] to this allows [child] to render at least its "natural" size, and grow along an axis if the incoming [BoxConstraints] has a larger minimum constraint on that axis.

### maxWidthUnconstrained

```dart
BoxConstraints maxWidthUnconstrained(BoxConstraints constraints)
```

A [BoxConstraintsTransform] that removes the `maxWidth` constraint from the input.

Setting [constraintsTransform] to this allows [child] to render at its "natural" width or the `minWidth` of the incoming [BoxConstraints], whichever is larger.

### unconstrained

```dart
BoxConstraints unconstrained(BoxConstraints constraints)
```

A [BoxConstraintsTransform] that always returns a [BoxConstraints] that imposes no constraints on either dimension (i.e. `const BoxConstraints()`).

Setting [constraintsTransform] to this allows [child] to render at its "natural" size (equivalent to an [UnconstrainedBox] with `constrainedAxis` set to null).

### unmodified

```dart
BoxConstraints unmodified(BoxConstraints constraints)
```

A [BoxConstraintsTransform] that always returns its argument as-is (i.e., it is an identity function).

The [ConstraintsTransformBox] becomes a proxy widget that has no effect on layout if [constraintsTransform] is set to this.

### widthUnconstrained

```dart
BoxConstraints widthUnconstrained(BoxConstraints constraints)
```

A [BoxConstraintsTransform] that removes the width constraints from the input.

Setting [constraintsTransform] to this allows [child] to render at its "natural" width (equivalent to an [UnconstrainedBox] with `constrainedAxis` set to [Axis.horizontal]).

## 实例属性

### alignment
The alignment to use when laying out the child, if it has a different size than this widget.

If this is an [AlignmentDirectional], then [textDirection] must not be null.

See also:

- [Alignment] for non-[Directionality]-aware alignments.
- [AlignmentDirectional] for [Directionality]-aware alignments.

### clipBehavior
{@macro flutter.material.Material.clipBehavior}

{@template flutter.widgets.ConstraintsTransformBox.clipBehavior}
In debug mode, if [clipBehavior] is [Clip.none], and the child overflows its constraints, a warning will be printed on the console, and black and yellow striped areas will appear where the overflow occurs. For other values of [clipBehavior], the contents are clipped accordingly.
{@endtemplate}

Defaults to [Clip.none].

### constraintsTransform
{@template flutter.widgets.constraintsTransform}
The function used to transform the incoming [BoxConstraints], to size [child].

The function must return a [BoxConstraints] that is [BoxConstraints.isNormalized].

See [ConstraintsTransformBox] for predefined common [BoxConstraintsTransform]s.
{@endtemplate}

### textDirection
The text direction to use when interpreting the [alignment] if it is an [AlignmentDirectional].

Defaults to null, in which case [Directionality.maybeOf] is used to determine the text direction.

