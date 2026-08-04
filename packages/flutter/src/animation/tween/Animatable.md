---
title: Animatable
slug: Animatable-class
---

An object that can produce a value of type [T] given an [Animation<double>] as input.

Typically, the values of the input animation are nominally in the range 0.0 to 1.0. In principle, however, any value could be provided.

The main subclass of [Animatable] is [Tween].

## 构造函数

### new

```dart
const Animatable()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

### fromCallback

```dart
const Animatable.fromCallback(AnimatableCallback<T> callback)
```

Create a new [Animatable] from the provided [callback].

See also:

- [Animation.drive], which provides an example for how this can be used.

## 实例方法

### animate

```dart
Animation<T> animate(Animation<double> parent)
```

Returns a new [Animation] that is driven by the given animation but that takes on values determined by this object.

Essentially this returns an [Animation] that automatically applies the [evaluate] method to the parent's value.

See also:

- [AnimationController.drive], which does the same thing from the opposite starting point.

### chain

```dart
Animatable<T> chain(Animatable<double> parent)
```

Returns a new [Animatable] whose value is determined by first evaluating the given parent and then evaluating this object at the result.

This method represents function composition on [transform]: the [transform] method of the returned [Animatable] is the result of composing this object's [transform] method with the given parent's [transform] method.

This allows [Tween]s to be chained before obtaining an [Animation], without allocating an [Animation] for the intermediate result.

### evaluate

```dart
T evaluate(Animation<double> animation)
```

The current value of this object for the given [Animation].

This function is implemented by deferring to [transform]. Subclasses that want to provide custom behavior should override [transform], not [evaluate].

See also:

- [transform], which is similar but takes a `t` value directly instead of an [Animation].
- [animate], which creates an [Animation] out of this object, continually applying [evaluate].

### transform

```dart
T transform(double t)
```

Returns the value of the object at point `t`.

The value of `t` is nominally a fraction in the range 0.0 to 1.0, though in practice it may extend outside this range.

See also:

- [evaluate], which is a shorthand for applying [transform] to the value of an [Animation].
- [Curve.transform], a similar method for easing curves.

