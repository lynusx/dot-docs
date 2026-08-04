---
title: RouteAware
slug: RouteAware-class
---

An interface for objects that are aware of their current [Route].

This is used with [RouteObserver] to make a widget aware of changes to the [Navigator]'s session history.

## 实例方法

### didPop

```dart
void didPop()
```

Called when the current route has been popped off.

### didPopNext

```dart
void didPopNext()
```

Called when the top route has been popped off, and the current route shows up.

### didPush

```dart
void didPush()
```

Called when the current route has been pushed.

### didPushNext

```dart
void didPushNext()
```

Called when a new route has been pushed on top of this route, temporarily obscuring it.

This method is called synchronously during the push operation, before the transition animation completes. The current route may still be partially visible as it animates out. To perform actions after the route is fully obscured, consider using [ModalRoute.secondaryAnimation] to listen for animation completion, for example:

{@tool snippet}
```dart
ModalRoute.of(context)?.secondaryAnimation?.addStatusListener((AnimationStatus status) {
  if (status == AnimationStatus.completed) {
    // This route is now fully obscured by the new route.
  }
});
```
{@end-tool}

