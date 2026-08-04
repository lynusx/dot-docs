---
title: TransitionRoute
slug: TransitionRoute-class
---

A route with entrance and exit transitions.

See also:

- [Route], which documents the meaning of the `T` generic type argument.

## 构造函数

### new

```dart
TransitionRoute({RouteSettings? settings, bool? requestFocus})
```

Creates a route that animates itself when it is pushed or popped.

## 实例属性

### allowSnapshotting
no setter
{@template flutter.widgets.TransitionRoute.allowSnapshotting}
Whether the route transition will prefer to animate a snapshot of the entering/exiting routes.

When this value is true, certain route transitions (such as the Android zoom page transition) will snapshot the entering and exiting routes. These snapshots are then animated in place of the underlying widgets to improve performance of the transition.

Generally this means that animations that occur on the entering/exiting route while the route animation plays may appear frozen - unless they are a hero animation or something that is drawn in a separate overlay.
{@endtemplate}

### animation
no setter
The animation that drives the route's transition and the previous route's forward transition.

### completed
no setter
This future completes only once the transition itself has finished, after the overlay entries have been removed from the navigator's overlay.

This future completes once the animation has been dismissed. That will be after [popped], because [popped] typically completes before the animation even starts, as soon as the route is popped.

### controller
no setter
The animation controller that the route uses to drive the transitions.

The animation itself is exposed by the [animation] property.

### debugLabel
no setter
A short description of this route useful for debugging.

### opaque
no setter
{@template flutter.widgets.TransitionRoute.opaque}
Whether the route obscures previous routes when the transition is complete.

When an opaque route's entrance transition is complete, the routes behind the opaque route will not be built to save resources.
{@endtemplate}

### reverseTransitionDuration
no setter
{@template flutter.widgets.TransitionRoute.reverseTransitionDuration}
The duration the transition going in reverse.

By default, the reverse transition duration is set to the value of the forwards [transitionDuration].
{@endtemplate}

### secondaryAnimation
no setter
The animation for the route being pushed on top of this route. This animation lets this route coordinate with the entrance and exit transition of route pushed on top of this route.

### transitionDuration
no setter
{@template flutter.widgets.TransitionRoute.transitionDuration}
The duration the transition going forwards.

See also:

- [reverseTransitionDuration], which controls the duration of the transition when it is in reverse.
{@endtemplate}

### willDisposeAnimationController
Whether to takeover the [controller] created by [createAnimationController].

If true, this route will call [AnimationController.dispose] when the controller is no longer needed. If false, the controller should be disposed by whoever owned it.

It defaults to `true`.

## 实例方法

### canTransitionFrom

```dart
bool canTransitionFrom(TransitionRoute<dynamic> previousRoute)
```

Returns true if [previousRoute] should animate when this route is pushed on top of it or when then this route is popped off of it.

Subclasses can override this method to restrict the set of routes they need to coordinate transitions with.

If true, and `previousRoute.canTransitionTo()` is true, then the previous route's [ModalRoute.buildTransitions] `secondaryAnimation` will run from 0.0 - 1.0 when this route is pushed on top of it. Similarly, if this route is popped off of [previousRoute] the previous route's `secondaryAnimation` will run from 1.0 - 0.0.

If false, then the previous route's [ModalRoute.buildTransitions] `secondaryAnimation` value will be kAlwaysDismissedAnimation. In other words [previousRoute] will not animate when this route is pushed on top of it or when then this route is popped off of it.

Returns true by default.

See also:

- [canTransitionTo], which must be true for [previousRoute] for its [ModalRoute.buildTransitions] `secondaryAnimation` to run.

### canTransitionTo

```dart
bool canTransitionTo(TransitionRoute<dynamic> nextRoute)
```

Returns true if this route supports a transition animation that runs when [nextRoute] is pushed on top of it or when [nextRoute] is popped off of it.

Subclasses can override this method to restrict the set of routes they need to coordinate transitions with.

If true, and `nextRoute.canTransitionFrom()` is true, then the [ModalRoute.buildTransitions] `secondaryAnimation` will run from 0.0 - 1.0 when [nextRoute] is pushed on top of this one. Similarly, if the [nextRoute] is popped off of this route, the `secondaryAnimation` will run from 1.0 - 0.0.

If false, this route's [ModalRoute.buildTransitions] `secondaryAnimation` parameter value will be [kAlwaysDismissedAnimation]. In other words, this route will not animate when [nextRoute] is pushed on top of it or when [nextRoute] is popped off of it.

Returns true by default.

See also:

- [canTransitionFrom], which must be true for [nextRoute] for the [ModalRoute.buildTransitions] `secondaryAnimation` to run.

### createAnimation

```dart
Animation<double> createAnimation()
```

Called to create the animation that exposes the current progress of the transition controlled by the animation controller created by [createAnimationController()].

### createAnimationController

```dart
AnimationController createAnimationController()
```

Called to create the animation controller that will drive the transitions to this route from the previous one, and back to the previous route from this one.

The returned controller will be disposed by [AnimationController.dispose] if the [willDisposeAnimationController] is `true`.

### createSimulation

```dart
Simulation? createSimulation({required bool forward})
```

Creates the simulation that drives the transition animation for this route.

By default, this method returns null, indicating that the route doesn't use simulations, but initiates the transition by calling either [AnimationController.forward] or [AnimationController.reverse] with [transitionDuration] and the controller's curve.

Subclasses can override this method to return a non-null [Simulation]. In this case, the [controller] will instead use the provided simulation to animate the transition using [AnimationController.animateWith] or [AnimationController.animateBackWith], and the [Simulation.x] is forwarded to the value of [animation]. The [controller]'s curve and [transitionDuration] are ignored.

This method is invoked each time the navigator pushes or pops this route. The `forward` parameter indicates the direction of the transition: true when the route is pushed, and false when it is popped.

### debugTransitionCompleted

```dart
bool debugTransitionCompleted()
```

Returns true if the transition has completed.

It is equivalent to whether the future returned by [completed] has completed.

This method only works if assert is enabled. Otherwise it always returns false.

