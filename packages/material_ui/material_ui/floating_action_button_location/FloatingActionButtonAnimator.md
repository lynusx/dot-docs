---
title: FloatingActionButtonAnimator
slug: FloatingActionButtonAnimator-class
---

Provider of animations to move the [FloatingActionButton] between [FloatingActionButtonLocation]s.

The [Scaffold] uses [Scaffold.floatingActionButtonAnimator] to define:

- The [Offset] of the [FloatingActionButton] between the old and new [FloatingActionButtonLocation]s as part of the transition animation.
- An [Animation] to scale the [FloatingActionButton] during the transition.
- An [Animation] to rotate the [FloatingActionButton] during the transition.
- Where to start a new animation from if an animation is interrupted.

See also:

- [FloatingActionButton], which is a circular button typically shown in the bottom right corner of the app.
- [FloatingActionButtonLocation], which the [Scaffold] uses to place the [Scaffold.floatingActionButton] within the [Scaffold]'s layout.

## 构造函数

### new

```dart
const FloatingActionButtonAnimator()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 静态属性

### noAnimation

Creates an instance of [FloatingActionButtonAnimator] where the [FloatingActionButton] does not animate on entrance and exit when [FloatingActionButtonLocation] is shown or hidden and when transitioning between [FloatingActionButtonLocation]s.

<callout-box>

This sample showcases how to override [FloatingActionButton] entrance and exit animations using [FloatingActionButtonAnimator.noAnimation] in [Scaffold.floatingActionButtonAnimator].

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold.floating_action_button_animator.0.dart#body}

</callout-box>

### scaling

Moves the [FloatingActionButton] by scaling out and then in at a new [FloatingActionButtonLocation].

This animator shrinks the [FloatingActionButton] down until it disappears, then grows it back to full size at its new [FloatingActionButtonLocation].

This is the default [FloatingActionButton] motion animation.

## 实例方法

### getAnimationRestart

```dart
double getAnimationRestart(double previousValue)
```

Gets the progress value to restart a motion animation from when the animation is interrupted.

[previousValue] is the value of the animation before it was interrupted.

The restart of the animation will affect all three parts of the motion animation: offset animation, scale animation, and rotation animation.

An interruption triggers if the [Scaffold] is given a new [FloatingActionButtonLocation] while it is still animating a transition between two previous [FloatingActionButtonLocation]s.

A sensible default is usually 0.0, which is the same as restarting the animation from the beginning, regardless of the original state of the animation.

### getOffset

```dart
Offset getOffset({
  required Offset begin,
  required Offset end,
  required double progress,
})
```

Gets the [FloatingActionButton]'s position relative to the origin of the [Scaffold] based on [progress].

[begin] is the [Offset] provided by the previous [FloatingActionButtonLocation].

[end] is the [Offset] provided by the new [FloatingActionButtonLocation].

[progress] is the current progress of the transition animation. When [progress] is 0.0, the returned [Offset] should be equal to [begin]. when [progress] is 1.0, the returned [Offset] should be equal to [end].

### getRotationAnimation

```dart
Animation<double> getRotationAnimation({
  required Animation<double> parent,
})
```

Animates the rotation of [Scaffold.floatingActionButton].

The animation should both start and end with a value of 0.0 or 1.0.

The animation values are a fraction of a full circle, with 0.0 and 1.0 corresponding to 0 and 360 degrees, while 0.5 corresponds to 180 degrees.

For example, to create a rotation animation that rotates the [FloatingActionButton] through a full circle:

```dart
@override
Animation<double> getRotationAnimation({required Animation<double> parent}) {
  return Tween<double>(begin: 0.0, end: 1.0).animate(parent);
}
```

### getScaleAnimation

```dart
Animation<double> getScaleAnimation({
  required Animation<double> parent,
})
```

Animates the scale of the [FloatingActionButton].

The animation should both start and end with a value of 1.0.

For example, to create an animation that linearly scales out and then back in, you could join animations that pass each other:

```dart
  @override
  Animation<double> getScaleAnimation({required Animation<double> parent}) {
    // The animations will cross at value 0, and the train will return to 1.0.
    return TrainHoppingAnimation(
      Tween<double>(begin: 1.0, end: -1.0).animate(parent),
      Tween<double>(begin: -1.0, end: 1.0).animate(parent),
    );
  }
```
