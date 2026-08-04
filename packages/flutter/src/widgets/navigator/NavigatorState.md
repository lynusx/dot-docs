---
title: NavigatorState
slug: NavigatorState-class
---

The state for a [Navigator] widget.

A reference to this class can be obtained by calling [Navigator.of].

## 实例属性

### focusNode
The [FocusNode] for the [Focus] that encloses the routes.

### overlay
no setter
The overlay this navigator uses for its visual presentation.

### userGestureInProgress
no setter
Whether a route is currently being manipulated by the user, e.g. as during an iOS back gesture.

See also:

- [userGestureInProgressNotifier], which notifies its listeners if the value of [userGestureInProgress] changes.

### userGestureInProgressNotifier
Notifies its listeners if the value of [userGestureInProgress] changes.

## 实例方法

### canPop

```dart
bool canPop()
```

Whether the navigator can be popped.

{@macro flutter.widgets.navigator.canPop}

See also:

- [Route.isFirst], which returns true for routes for which [canPop] returns false.

### didStartUserGesture

```dart
void didStartUserGesture()
```

The navigator is being controlled by a user gesture.

For example, called when the user beings an iOS back gesture.

When the gesture finishes, call [didStopUserGesture].

### didStopUserGesture

```dart
void didStopUserGesture()
```

A user gesture completed.

Notifies the navigator that a gesture regarding which the navigator was previously notified with [didStartUserGesture] has completed.

### finalizeRoute

```dart
void finalizeRoute(Route<dynamic> route)
```

Complete the lifecycle for a route that has been popped off the navigator.

When the navigator pops a route, the navigator retains a reference to the route in order to call [Route.dispose] if the navigator itself is removed from the tree. When the route is finished with any exit animation, the route should call this function to complete its lifecycle (e.g., to receive a call to [Route.dispose]).

The given `route` must have already received a call to [Route.didPop]. This function may be called directly from [Route.didPop] if [Route.didPop] will return true.

### maybePop

```dart
Future<bool> maybePop([T? result])
```

Consults the current route's [Route.popDisposition] method, and acts accordingly, potentially popping the route as a result; returns whether the pop request should be considered handled.

{@macro flutter.widgets.navigator.maybePop}

See also:

- [Form], which provides a [Form.canPop] boolean that enables the form to prevent any [pop]s initiated by the app's back button.
- [ModalRoute], which provides a `scopedOnPopCallback` that can be used to define the route's `willPop` method.

### pop

```dart
void pop([T? result])
```

Pop the top-most route off the navigator.

{@macro flutter.widgets.navigator.pop}

{@tool snippet}

Typical usage for closing a route is as follows:

```dart
void _handleClose() {
  navigator.pop();
}
```
{@end-tool}
{@tool snippet}

A dialog box might be closed with a result:

```dart
void _handleAccept() {
  navigator.pop(true); // dialog returns true
}
```
{@end-tool}

### popAndPushNamed

```dart
Future<T?> popAndPushNamed(
  String routeName, {
  TO? result,
  Object? arguments,
})
```

Pop the current route off the navigator and push a named route in its place.

{@macro flutter.widgets.navigator.popAndPushNamed}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@macro flutter.widgets.Navigator.pushNamed}

{@tool snippet}

Typical usage is as follows:

```dart
void _begin() {
  navigator.popAndPushNamed('/nyc/1776');
}
```
{@end-tool}

See also:

- [restorablePopAndPushNamed], which pushes a new route that can be restored during state restoration.

### popUntil

```dart
void popUntil(RoutePredicate predicate)
```

Calls [pop] repeatedly until the predicate returns true.

{@macro flutter.widgets.navigator.popUntil}

{@tool snippet}

Typical usage is as follows:

```dart
void _doLogout() {
  navigator.popUntil(ModalRoute.withName('/login'));
}
```
{@end-tool}

### popUntilWithResult

```dart
void popUntilWithResult(RoutePredicate predicate, T? result)
```

Calls [pop] repeatedly until the predicate returns true, returning the [result] to the last popped route.

{@macro flutter.widgets.navigator.popUntil}

### push

```dart
Future<T?> push(Route<T> route)
```

Push the given route onto the navigator.

{@macro flutter.widgets.navigator.push}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@tool snippet}

Typical usage is as follows:

```dart
void _openPage() {
  navigator.push<void>(
    MaterialPageRoute<void>(
      builder: (BuildContext context) => const MyPage(),
    ),
  );
}
```
{@end-tool}

See also:

- [restorablePush], which pushes a route that can be restored during state restoration.

### pushAndRemoveUntil

```dart
Future<T?> pushAndRemoveUntil(
  Route<T> newRoute,
  RoutePredicate predicate,
)
```

Push the given route onto the navigator, and then remove all the previous routes until the `predicate` returns true.

{@macro flutter.widgets.navigator.pushAndRemoveUntil}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@tool snippet}

Typical usage is as follows:

```dart
void _resetAndOpenPage() {
  navigator.pushAndRemoveUntil<void>(
    MaterialPageRoute<void>(builder: (BuildContext context) => const MyHomePage()),
    ModalRoute.withName('/'),
  );
}
```
{@end-tool}


See also:

- [restorablePushAndRemoveUntil], which pushes a route that can be restored during state restoration.

### pushNamed

```dart
Future<T?> pushNamed(String routeName, {Object? arguments})
```

Push a named route onto the navigator.

{@macro flutter.widgets.navigator.pushNamed}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@macro flutter.widgets.Navigator.pushNamed}

{@tool snippet}

Typical usage is as follows:

```dart
void _aaronBurrSir() {
  navigator.pushNamed('/nyc/1776');
}
```
{@end-tool}

See also:

- [restorablePushNamed], which pushes a route that can be restored during state restoration.

### pushNamedAndRemoveUntil

```dart
Future<T?> pushNamedAndRemoveUntil(
  String newRouteName,
  RoutePredicate predicate, {
  Object? arguments,
})
```

Push the route with the given name onto the navigator, and then remove all the previous routes until the `predicate` returns true.

{@macro flutter.widgets.navigator.pushNamedAndRemoveUntil}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@macro flutter.widgets.Navigator.pushNamed}

{@tool snippet}

Typical usage is as follows:

```dart
void _handleOpenCalendar() {
  navigator.pushNamedAndRemoveUntil('/calendar', ModalRoute.withName('/'));
}
```
{@end-tool}

See also:

- [restorablePushNamedAndRemoveUntil], which pushes a new route that can be restored during state restoration.

### pushReplacement

```dart
Future<T?> pushReplacement(Route<T> newRoute, {TO? result})
```

Replace the current route of the navigator by pushing the given route and then disposing the previous route once the new route has finished animating in.

{@macro flutter.widgets.navigator.pushReplacement}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@tool snippet}

Typical usage is as follows:

```dart
void _doOpenPage() {
  navigator.pushReplacement<void, void>(
    MaterialPageRoute<void>(
      builder: (BuildContext context) => const MyHomePage(),
    ),
  );
}
```
{@end-tool}

See also:

- [restorablePushReplacement], which pushes a replacement route that can be restored during state restoration.

### pushReplacementNamed

```dart
Future<T?> pushReplacementNamed(
  String routeName, {
  TO? result,
  Object? arguments,
})
```

Replace the current route of the navigator by pushing the route named [routeName] and then disposing the previous route once the new route has finished animating in.

{@macro flutter.widgets.navigator.pushReplacementNamed}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@macro flutter.widgets.Navigator.pushNamed}

{@tool snippet}

Typical usage is as follows:

```dart
void _startBike() {
  navigator.pushReplacementNamed('/jouett/1781');
}
```
{@end-tool}

See also:

- [restorablePushReplacementNamed], which pushes a replacement route that can be restored during state restoration.

### removeRoute

```dart
void removeRoute(Route<T> route, [T? result])
```

Immediately remove `route` from the navigator, and [Route.dispose] it.

{@macro flutter.widgets.navigator.removeRoute}

### removeRouteBelow

```dart
void removeRouteBelow(Route<T> anchorRoute, [T? result])
```

Immediately remove a route from the navigator, and [Route.dispose] it. The route to be removed is the one below the given `anchorRoute`.

{@macro flutter.widgets.navigator.removeRouteBelow}

### replace

```dart
void replace({
  required Route<dynamic> oldRoute,
  required Route<T> newRoute,
})
```

Replaces a route on the navigator with a new route.

{@macro flutter.widgets.navigator.replace}

See also:

- [replaceRouteBelow], which is the same but identifies the route to be removed by reference to the route above it, rather than directly.
- [restorableReplace], which adds a replacement route that can be restored during state restoration.

### replaceRouteBelow

```dart
void replaceRouteBelow({
  required Route<dynamic> anchorRoute,
  required Route<T> newRoute,
})
```

Replaces a route on the navigator with a new route. The route to be replaced is the one below the given `anchorRoute`.

{@macro flutter.widgets.navigator.replaceRouteBelow}

See also:

- [replace], which is the same but identifies the route to be removed directly.
- [restorableReplaceRouteBelow], which adds a replacement route that can be restored during state restoration.

### restorablePopAndPushNamed

```dart
String restorablePopAndPushNamed(
  String routeName, {
  TO? result,
  Object? arguments,
})
```

Pop the current route off the navigator and push a named route in its place.

{@macro flutter.widgets.navigator.restorablePopAndPushNamed}

{@macro flutter.widgets.navigator.popAndPushNamed}

{@macro flutter.widgets.Navigator.restorablePushNamed.arguments}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool snippet}

Typical usage is as follows:

```dart
void _end() {
  navigator.restorablePopAndPushNamed('/nyc/1776');
}
```
{@end-tool}

### restorablePush

```dart
String restorablePush(
  RestorableRouteBuilder<T> routeBuilder, {
  Object? arguments,
})
```

Push a new route onto the navigator.

{@macro flutter.widgets.navigator.restorablePush}

{@macro flutter.widgets.navigator.push}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool dartpad}
Typical usage is as follows:

** See code in examples/api/lib/widgets/navigator/navigator_state.restorable_push.0.dart **
{@end-tool}

### restorablePushAndRemoveUntil

```dart
String restorablePushAndRemoveUntil(
  RestorableRouteBuilder<T> newRouteBuilder,
  RoutePredicate predicate, {
  Object? arguments,
})
```

Push a new route onto the navigator, and then remove all the previous routes until the `predicate` returns true.

{@macro flutter.widgets.navigator.restorablePushAndRemoveUntil}

{@macro flutter.widgets.navigator.pushAndRemoveUntil}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool dartpad}
Typical usage is as follows:

** See code in examples/api/lib/widgets/navigator/navigator_state.restorable_push_and_remove_until.0.dart **
{@end-tool}

### restorablePushNamed

```dart
String restorablePushNamed(String routeName, {Object? arguments})
```

Push a named route onto the navigator.

{@macro flutter.widgets.navigator.restorablePushNamed}

{@macro flutter.widgets.navigator.pushNamed}

{@macro flutter.widgets.Navigator.restorablePushNamed.arguments}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool snippet}

Typical usage is as follows:

```dart
void _openDetails() {
  navigator.restorablePushNamed('/nyc/1776');
}
```
{@end-tool}

### restorablePushNamedAndRemoveUntil

```dart
String restorablePushNamedAndRemoveUntil(
  String newRouteName,
  RoutePredicate predicate, {
  Object? arguments,
})
```

Push the route with the given name onto the navigator, and then remove all the previous routes until the `predicate` returns true.

{@macro flutter.widgets.navigator.restorablePushNamedAndRemoveUntil}

{@macro flutter.widgets.navigator.pushNamedAndRemoveUntil}

{@macro flutter.widgets.Navigator.restorablePushNamed.arguments}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool snippet}

Typical usage is as follows:

```dart
void _openCalendar() {
  navigator.restorablePushNamedAndRemoveUntil('/calendar', ModalRoute.withName('/'));
}
```
{@end-tool}

### restorablePushReplacement

```dart
String restorablePushReplacement(
  RestorableRouteBuilder<T> routeBuilder, {
  TO? result,
  Object? arguments,
})
```

Replace the current route of the navigator by pushing a new route and then disposing the previous route once the new route has finished animating in.

{@macro flutter.widgets.navigator.restorablePushReplacement}

{@macro flutter.widgets.navigator.pushReplacement}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool dartpad}
Typical usage is as follows:

** See code in examples/api/lib/widgets/navigator/navigator_state.restorable_push_replacement.0.dart **
{@end-tool}

### restorablePushReplacementNamed

```dart
String restorablePushReplacementNamed(
  String routeName, {
  TO? result,
  Object? arguments,
})
```

Replace the current route of the navigator by pushing the route named [routeName] and then disposing the previous route once the new route has finished animating in.

{@macro flutter.widgets.navigator.restorablePushReplacementNamed}

{@macro flutter.widgets.navigator.pushReplacementNamed}

{@macro flutter.widgets.Navigator.restorablePushNamed.arguments}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool snippet}

Typical usage is as follows:

```dart
void _startCar() {
  navigator.restorablePushReplacementNamed('/jouett/1781');
}
```
{@end-tool}

### restorableReplace

```dart
String restorableReplace({
  required Route<dynamic> oldRoute,
  required RestorableRouteBuilder<T> newRouteBuilder,
  Object? arguments,
})
```

Replaces a route on the navigator with a new route.

{@macro flutter.widgets.navigator.restorableReplace}

{@macro flutter.widgets.navigator.replace}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

### restorableReplaceRouteBelow

```dart
String restorableReplaceRouteBelow({
  required Route<dynamic> anchorRoute,
  required RestorableRouteBuilder<T> newRouteBuilder,
  Object? arguments,
})
```

Replaces a route on the navigator with a new route. The route to be replaced is the one below the given `anchorRoute`.

{@macro flutter.widgets.navigator.restorableReplaceRouteBelow}

{@macro flutter.widgets.navigator.replaceRouteBelow}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

