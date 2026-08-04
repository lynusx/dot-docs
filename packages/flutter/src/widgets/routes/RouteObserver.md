---
title: RouteObserver
slug: RouteObserver-class
---

A [Navigator] observer that notifies [RouteAware]s of changes to the state of their [Route].

[RouteObserver] informs subscribers whenever a route of type `R` is pushed on top of their own route of type `R` or popped from it. This is for example useful to keep track of page transitions, e.g. a `RouteObserver<PageRoute>` will inform subscribed [RouteAware]s whenever the user navigates away from the current page route to another page route.

To be informed about route changes of any type, consider instantiating a `RouteObserver<Route>`.

## Type arguments

When using more aggressive [lints](https://dart.dev/lints), in particular lints such as `always_specify_types`, the Dart analyzer will require that certain types be given with their type arguments. Since the [Route] class and its subclasses have a type argument, this includes the arguments passed to this class. Consider using `dynamic` to specify the entire class of routes rather than only specific subtypes. For example, to watch for all [ModalRoute] variants, the `RouteObserver<ModalRoute<dynamic>>` type may be used.

{@tool dartpad}
This example demonstrates how to implement a [RouteObserver] that notifies [RouteAware] widget of changes to the state of their [Route].

** See code in examples/api/lib/widgets/routes/route_observer.0.dart **
{@end-tool}

See also:
- [RouteAware], this is used with [RouteObserver] to make a widget aware of changes to the [Navigator]'s session history.

## 实例方法

### debugObservingRoute

```dart
bool debugObservingRoute(R route)
```

Whether this observer is managing changes for the specified route.

If asserts are disabled, this method will throw an exception.

### subscribe

```dart
void subscribe(RouteAware routeAware, R route)
```

Subscribe [routeAware] to be informed about changes to [route].

Going forward, [routeAware] will be informed about qualifying changes to [route], e.g. when [route] is covered by another route or when [route] is popped off the [Navigator] stack.

### unsubscribe

```dart
void unsubscribe(RouteAware routeAware)
```

Unsubscribe [routeAware].

[routeAware] is no longer informed about changes to its route. If the given argument was subscribed to multiple types, this will unregister it (once) from each type.

