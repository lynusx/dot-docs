---
title: NavigatorObserver
slug: NavigatorObserver-class
---

An interface for observing the behavior of a [Navigator].

## 实例属性

### navigator
no setter
The navigator that the observer is observing, if any.

## 实例方法

### didChangeTop

```dart
void didChangeTop(
  Route<dynamic> topRoute,
  Route<dynamic>? previousTopRoute,
)
```

The top most route has changed.

The `topRoute` is the new top most route. This can be a new route pushed on top of the screen, or an existing route that becomes the new top-most route because the previous top-most route has been popped.

The `previousTopRoute` was the top most route before the change. This can be a route that was popped off the screen, or a route that will be covered by the `topRoute`. This can also be null if this is the first build.

### didPop

```dart
void didPop(Route<dynamic> route, Route<dynamic>? previousRoute)
```

The [Navigator] popped `route`.

The route immediately below that one, and thus the newly active route, is `previousRoute`.

### didPush

```dart
void didPush(Route<dynamic> route, Route<dynamic>? previousRoute)
```

The [Navigator] pushed `route`.

The route immediately below that one, and thus the previously active route, is `previousRoute`.

### didRemove

```dart
void didRemove(Route<dynamic> route, Route<dynamic>? previousRoute)
```

The [Navigator] removed `route`.

If only one route is being removed, then the route immediately below that one, if any, is `previousRoute`.

If multiple routes are being removed, then the route below the bottommost route being removed, if any, is `previousRoute`, and this method will be called once for each removed route, from the topmost route to the bottommost route.

### didReplace

```dart
void didReplace({
  Route<dynamic>? newRoute,
  Route<dynamic>? oldRoute,
})
```

The [Navigator] replaced `oldRoute` with `newRoute`.

### didStartUserGesture

```dart
void didStartUserGesture(
  Route<dynamic> route,
  Route<dynamic>? previousRoute,
)
```

The [Navigator]'s routes are being moved by a user gesture.

For example, this is called when an iOS back gesture starts, and is used to disable hero animations during such interactions.

### didStopUserGesture

```dart
void didStopUserGesture()
```

User gesture is no longer controlling the [Navigator].

Paired with an earlier call to [didStartUserGesture].

