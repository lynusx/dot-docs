---
title: RestorableRouteFuture
slug: RestorableRouteFuture-class
---

Gives access to a [Route] object and its return value that was added to a navigator via one of its "restorable" API methods.

When a [State] object wants access to the return value of a [Route] object it has pushed onto the [Navigator], a [RestorableRouteFuture] ensures that it will also have access to that value after state restoration.

To show a new route on the navigator defined by the [navigatorFinder], call [present], which will invoke the [onPresent] callback. The [onPresent] callback must add a new route to the navigator provided to it using one of the "restorable" API methods. When the newly added route completes, the [onComplete] callback executes. It is given the return value of the route, which may be null.

While the route added via [present] is shown on the navigator, it can be accessed via the [route] getter.

If the property is restored to a state in which [present] had been called on it, but the route has not completed yet, the [RestorableRouteFuture] will obtain the restored route object from the navigator again and call [onComplete] once it completes.

The [RestorableRouteFuture] can only keep track of one active [route]. When [present] has been called to add a route, it may only be called again after the previously added route has completed.

{@tool dartpad}
This example uses a [RestorableRouteFuture] in the `_MyHomeState` to push a new `MyCounter` route and to retrieve its return value.

** See code in examples/api/lib/widgets/navigator/restorable_route_future.0.dart **
{@end-tool}

## 构造函数

### new

```dart
RestorableRouteFuture({
  NavigatorFinderCallback navigatorFinder = _defaultNavigatorFinder,
  required RoutePresentationCallback onPresent,
  RouteCompletionCallback<T>? onComplete,
})
```

Creates a [RestorableRouteFuture].

## 实例属性

### isPresent
no setter
Whether the [Route] created by [present] is currently shown.

Returns true after [present] has been called until the [Route] completes.

### navigatorFinder
A callback that given the [BuildContext] of the [State] object to which this property is registered returns the [NavigatorState] of the navigator to which the route instantiated in [onPresent] is added.

### onComplete
A callback that is invoked when the [Route] added via [onPresent] completes.

The return value of that route is passed to this method.

### onPresent
A callback that add a new [Route] to the provided navigator.

The callback must use one of the API methods on the [NavigatorState] that have "restorable" in their name (e.g. [NavigatorState.restorablePush], [NavigatorState.restorablePushNamed], etc.) and return the opaque ID returned by those methods.

This callback is invoked when [present] is called with the `arguments` Object that was passed to that method and the [NavigatorState] obtained from [navigatorFinder].

### route
no setter
The route that [present] added to the Navigator.

Returns null when currently no route is shown

## 实例方法

### present

```dart
void present([Object? arguments])
```

Shows the route created by [onPresent] and invoke [onComplete] when it completes.

The `arguments` object is passed to [onPresent] and can be used to customize the route. It must be serializable via the [StandardMessageCodec]. Often, a [Map] is used to pass key-value pairs.

