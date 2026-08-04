---
title: AnimatedContainer
slug: AnimatedContainer-class
---

Animated version of [Container] that gradually changes its values over a period of time.

The [AnimatedContainer] will automatically animate between the old and new values of properties when they change using the provided curve and duration. Properties that are null are not animated. Its child and descendants are not animated.

This class is useful for generating simple implicit transitions between different parameters to [Container] with its internal [AnimationController]. For more complex animations, you'll likely want to use a subclass of [AnimatedWidget] such as the [DecoratedBoxTransition] or use your own [AnimationController].

{@youtube 560 315 https://www.youtube.com/watch?v=yI-8QHpGIP4}

{@tool dartpad}
The following example (depicted above) transitions an AnimatedContainer between two states. It adjusts the `height`, `width`, `color`, and [alignment] properties when tapped.

** See code in examples/api/lib/widgets/implicit_animations/animated_container.0.dart **
{@end-tool}

See also:

- [AnimatedPadding], which is a subset of this widget that only supports animating the [padding].
- The [catalog of layout widgets](https://flutter.dev/widgets/layout/).
- [AnimatedPositioned], which, as a child of a [Stack], automatically transitions its child's position over a given duration whenever the given position changes.
- [AnimatedAlign], which automatically transitions its child's position over a given duration whenever the given [AnimatedAlign.alignment] changes.
- [AnimatedSwitcher], which switches out a child for a new one with a customizable transition.
- [AnimatedCrossFade], which fades between two children and interpolates their sizes.

## 构造函数

### new

```dart
AnimatedContainer({
  Key? key,
  AlignmentGeometry? alignment,
  EdgeInsetsGeometry? padding,
  Color? color,
  Decoration? decoration,
  Decoration? foregroundDecoration,
  double? width,
  double? height,
  BoxConstraints? constraints,
  EdgeInsetsGeometry? margin,
  Matrix4? transform,
  AlignmentGeometry? transformAlignment,
  Widget? child,
  Clip clipBehavior = Clip.none,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
})
```

Creates a container that animates its parameters implicitly.

## 实例属性

### alignment
Align the [child] within the container.

If non-null, the container will expand to fill its parent and position its child within itself according to the given value. If the incoming constraints are unbounded, then the child will be shrink-wrapped instead.

Ignored if [child] is null.

See also:

- [Alignment], a class with convenient constants typically used to specify an [AlignmentGeometry].
- [AlignmentDirectional], like [Alignment] for specifying alignments relative to text direction.

### child
The [child] contained by the container.

If null, and if the [constraints] are unbounded or also null, the container will expand to fill all available space in its parent, unless the parent provides unbounded constraints, in which case the container will attempt to be as small as possible.

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior
The clip behavior when [AnimatedContainer.decoration] is not null.

Defaults to [Clip.none]. Must be [Clip.none] if [decoration] is null.

Unlike other properties of [AnimatedContainer], changes to this property apply immediately and have no animation.

If a clip is to be applied, the [Decoration.getClipPath] method for the provided decoration must return a clip path. (This is not supported by all decorations; the default implementation of that method throws an [UnsupportedError].)

### constraints
Additional constraints to apply to the child.

The constructor `width` and `height` arguments are combined with the `constraints` argument to set this property.

The [padding] goes inside the constraints.

### decoration
The decoration to paint behind the [child].

A shorthand for specifying just a solid color is available in the constructor: set the `color` argument instead of the `decoration` argument.

### foregroundDecoration
The decoration to paint in front of the child.

### margin
Empty space to surround the [decoration] and [child].

### padding
Empty space to inscribe inside the [decoration]. The [child], if any, is placed inside this padding.

### transform
The transformation matrix to apply before painting the container.

### transformAlignment
The alignment of the origin, relative to the size of the container, if [transform] is specified.

When [transform] is null, the value of this property is ignored.

See also:

- [Transform.alignment], which is set by this property.

