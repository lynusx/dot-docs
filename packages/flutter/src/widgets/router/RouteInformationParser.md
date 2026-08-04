---
title: RouteInformationParser
slug: RouteInformationParser-class
---

A delegate that is used by the [Router] widget to parse a route information into a configuration of type T.

This delegate is used when the [Router] widget is first built with initial route information from [Router.routeInformationProvider] and any subsequent new route notifications from it. The [Router] widget calls the [parseRouteInformation] with the route information from [Router.routeInformationProvider].

One of the [parseRouteInformation] or [parseRouteInformationWithDependencies] must be implemented, otherwise a runtime error will be thrown.

## 构造函数

### new

```dart
const RouteInformationParser()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例方法

### parseRouteInformation

```dart
Future<T> parseRouteInformation(RouteInformation routeInformation)
```

{@template flutter.widgets.RouteInformationParser.parseRouteInformation}
Converts the given route information into parsed data to pass to a [RouterDelegate].

The method should return a future which completes when the parsing is complete. The parsing may be asynchronous if, e.g., the parser needs to communicate with the OEM thread to obtain additional data about the route.

Consider using a [SynchronousFuture] if the result can be computed synchronously, so that the [Router] does not need to wait for the next microtask to pass the data to the [RouterDelegate].
{@endtemplate}

One can implement [parseRouteInformationWithDependencies] instead if the parsing depends on other dependencies from the [BuildContext].

### parseRouteInformationWithDependencies

```dart
Future<T> parseRouteInformationWithDependencies(
  RouteInformation routeInformation,
  BuildContext context,
)
```

{@macro flutter.widgets.RouteInformationParser.parseRouteInformation}

The input [BuildContext] can be used for looking up [InheritedWidget]s If one uses [BuildContext.dependOnInheritedWidgetOfExactType], a dependency will be created. The [Router] will re-parse the [RouteInformation] from its [RouteInformationProvider] if the dependency notifies its listeners.

One can also use [BuildContext.getElementForInheritedWidgetOfExactType] to look up [InheritedWidget]s without creating dependencies.

### restoreRouteInformation

```dart
RouteInformation? restoreRouteInformation(T configuration)
```

Restore the route information from the given configuration.

This may return null, in which case the browser history will not be updated and state restoration is disabled. See [Router]'s documentation for details.

The [parseRouteInformation] method must produce an equivalent configuration when passed this method's return value.

