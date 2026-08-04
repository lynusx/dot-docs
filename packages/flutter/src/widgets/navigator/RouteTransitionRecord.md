---
title: RouteTransitionRecord
slug: RouteTransitionRecord-class
---

A [Route] wrapper interface that can be staged for [TransitionDelegate] to decide how its underlying [Route] should transition on or off screen.

## 实例属性

### isWaitingForEnteringDecision
no setter
Whether this route is waiting for the decision on how to enter the screen.

If this property is true, this route requires an explicit decision on how to transition into the screen. Such a decision should be made in the [TransitionDelegate.resolve].

### isWaitingForExitingDecision
no setter
Whether this route is waiting for the decision on how to exit the screen.

If this property is true, this route requires an explicit decision on how to transition off the screen. Such a decision should be made in the [TransitionDelegate.resolve].

### route
no setter
Retrieves the wrapped [Route].

## 实例方法

### markForAdd

```dart
void markForAdd()
```

Marks the [route] to be added without transition.

During [TransitionDelegate.resolve], this can be called on an entering route (where [RouteTransitionRecord.isWaitingForEnteringDecision] is true) in indicate that the route should be added onto the [Navigator] without an animated transition.

### markForComplete

```dart
void markForComplete([dynamic result])
```

Marks the [route] to be completed without transition.

During [TransitionDelegate.resolve], this can be called on an exiting route to indicate that the route should be completed with the provided result and removed from the [Navigator] without an animated transition.

### markForPop

```dart
void markForPop([dynamic result])
```

Marks the [route] to be popped with transition.

During [TransitionDelegate.resolve], this can be called on an exiting route to indicate that the route should be popped off the [Navigator] with an animated transition.

### markForPush

```dart
void markForPush()
```

Marks the [route] to be pushed with transition.

During [TransitionDelegate.resolve], this can be called on an entering route (where [RouteTransitionRecord.isWaitingForEnteringDecision] is true) in indicate that the route should be pushed onto the [Navigator] with an animated transition.

### markForRemove

```dart
void markForRemove()
```

Marks the [route] to be removed without transition.

During [TransitionDelegate.resolve], this can be called on an exiting route to indicate that the route should be removed from the [Navigator] without completing and without an animated transition.

