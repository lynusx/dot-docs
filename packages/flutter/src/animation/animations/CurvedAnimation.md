---
title: CurvedAnimation
slug: CurvedAnimation-class
---

An animation that applies a curve to another animation.

[CurvedAnimation] is useful when you want to apply a non-linear [Curve] to an animation object, especially if you want different curves when the animation is going forward vs when it is going backward.

Depending on the given curve, the output of the [CurvedAnimation] could have a wider range than its input. For example, elastic curves such as [Curves.elasticIn] will significantly overshoot or undershoot the default range of 0.0 to 1.0.

If you want to apply a [Curve] to a [Tween], consider using [CurveTween].

A [CurvedAnimation] should be disposed when no longer needed to clean up any listeners that it may have added. Disposing the parent animation (typically the [AnimationController]) will also clean up this object. Do not create a [CurvedAnimation] inside a `build` method because it would leak any added listeners on every rebuild. If [reverseCurve] is not needed, prefer `parent.drive(CurveTween(curve: curve))` which does not require separate disposal.

{@tool snippet}

The following code snippet shows how you can apply a curve to a linear animation produced by an [AnimationController] `controller`.

```dart
final Animation<double> animation = CurvedAnimation(
  parent: controller,
  curve: Curves.ease,
);
```
{@end-tool}
{@tool snippet}

This second code snippet shows how to apply a different curve in the forward direction than in the reverse direction. This can't be done using a [CurveTween] (since [Tween]s are not aware of the animation direction when they are applied).

```dart
final Animation<double> animation = CurvedAnimation(
  parent: controller,
  curve: Curves.easeIn,
  reverseCurve: Curves.easeOut,
);
```
{@end-tool}

By default, the [reverseCurve] matches the forward [curve].

See also:

- [CurveTween], for an alternative way of expressing the first sample above.
- [AnimationController], for examples of creating and disposing of an [AnimationController].
- [Curve.flipped] and [FlippedCurve], which provide the reverse of a [Curve].

## 构造函数

### new

```dart
CurvedAnimation({
  required Animation<double> parent,
  required Curve curve,
  Curve? reverseCurve,
})
```

Creates a curved animation.

## 实例属性

### curve
The curve to use in the forward direction.

### isDisposed
True if this CurvedAnimation has been disposed.

### parent
override
The animation to which this animation applies a curve.

### reverseCurve
The curve to use in the reverse direction.

If the parent animation changes direction without first reaching the [AnimationStatus.completed] or [AnimationStatus.dismissed] status, the [CurvedAnimation] stays on the same curve (albeit in the opposite direction) to avoid visual discontinuities.

Because [CurvedAnimation] may add listeners to its parent, it must be created once (for example in [State.initState]) and disposed in [State.dispose]. Do not recreate it on every build as it would leak any added listeners on every rebuild. If [reverseCurve] is not needed, prefer `parent.drive(CurveTween(curve: curve))` which does not require separate disposal.

If this field is null, uses [curve] in both directions.

## 实例方法

### dispose

```dart
void dispose()
```

Cleans up any listeners added by this CurvedAnimation.

