---
title: RouterDelegate
slug: RouterDelegate-class
---

A delegate that is used by the [Router] widget to build and configure a navigating widget.

This delegate is the core piece of the [Router] widget. It responds to push route and pop route intents from the engine and notifies the [Router] to rebuild. It also acts as a builder for the [Router] widget and builds a navigating widget, typically a [Navigator], when the [Router] widget builds.

When the engine pushes a new route, the route information is parsed by the [RouteInformationParser] to produce a configuration of type T. The router delegate receives the configuration through [setInitialRoutePath] or [setNewRoutePath] to configure itself and builds the latest navigating widget when asked ([build]).

When implementing subclasses, consider defining a [Listenable] app state object to be used for building the navigating widget. The router delegate would update the app state accordingly and notify its own listeners when the app state has changed and when it receive route related engine intents (e.g. [setNewRoutePath], [setInitialRoutePath], or [popRoute]).

All subclass must implement [setNewRoutePath], [popRoute], and [build].

## State Restoration

If the [Router] owning this delegate is configured for state restoration, it will persist and restore the configuration of this [RouterDelegate] using the following mechanism: Before the app is killed by the operating system, the value of [currentConfiguration] is serialized out and persisted. After the app has restarted, the value is deserialized and passed back to the [RouterDelegate] via a call to [setRestoredRoutePath] (which by default just calls [setNewRoutePath]). It is the responsibility of the [RouterDelegate] to use the configuration information provided to restore its internal state.

See also:

- [RouteInformationParser], which is responsible for parsing the route information to a configuration before passing in to router delegate.
- [Router], which is the widget that wires all the delegates together to provide a fully functional routing solution.

## 实例属性

### currentConfiguration
no setter
Called by the [Router] when it detects a route information may have changed as a result of rebuild.

If this getter returns non-null, the [Router] will start to report new route information back to the engine. In web applications, the new route information is used for populating browser history in order to support the forward and the backward buttons.

When overriding this method, the configuration returned by this getter must be able to construct the current app state and build the widget with the same configuration in the [build] method if it is passed back to the [setNewRoutePath]. Otherwise, the browser backward and forward buttons will not work properly.

By default, this getter returns null, which prevents the [Router] from reporting the route information. To opt in, a subclass can override this getter to return the current configuration.

At most one [Router] can opt in to route information reporting. Typically, only the top-most [Router] created by [WidgetsApp.router] should opt for route information reporting.

## State Restoration

This getter is also used by the [Router] to implement state restoration. During state serialization, the [Router] will persist the current configuration and during state restoration pass it back to the delegate by calling [setRestoredRoutePath].

## 实例方法

### build

```dart
Widget build(BuildContext context)
```

Called by the [Router] to obtain the widget tree that represents the current state.

This is called whenever the [Future]s returned by [setInitialRoutePath], [setNewRoutePath], or [setRestoredRoutePath] complete as well as when this notifies its clients (see the [Listenable] interface, which this interface includes). In addition, it may be called at other times. It is important, therefore, that the methods above do not update the state that the [build] method uses before they complete their respective futures.

Typically this method returns a suitably-configured [Navigator]. If you do plan to create a navigator, consider using the [PopNavigatorRouterDelegateMixin]. If state restoration is enabled for the [Router] using this delegate, consider providing a non-null [Navigator.restorationScopeId] to the [Navigator] returned by this method.

This method must not return null.

The `context` is the [Router]'s build context.

### popRoute

```dart
Future<bool> popRoute()
```

Called by the [Router] when the [Router.backButtonDispatcher] reports that the operating system is requesting that the current route be popped.

The method should return a boolean [Future] to indicate whether this delegate handles the request. Returning true indicates that the request has been handled and prevents it from bubbling up. Returning false means this delegate did not handle the request, so the request may continue to a parent [BackButtonDispatcher] in a nested [Router] setup. If the request reaches the root [WidgetsBinding] and remains unhandled, the platform is requested to pop the application by calling [SystemNavigator.pop].

Consider using a [SynchronousFuture] if the result can be computed synchronously, so that the [Router] does not need to wait for the next microtask to schedule a build.

### setInitialRoutePath

```dart
Future<void> setInitialRoutePath(T configuration)
```

Called by the [Router] at startup with the structure that the [RouteInformationParser] obtained from parsing the initial route.

This should configure the [RouterDelegate] so that when [build] is invoked, it will create a widget tree that matches the initial route.

By default, this method forwards the [configuration] to [setNewRoutePath].

Consider using a [SynchronousFuture] if the result can be computed synchronously, so that the [Router] does not need to wait for the next microtask to schedule a build.

See also:

- [setRestoredRoutePath], which is called instead of this method during state restoration.

### setNewRoutePath

```dart
Future<void> setNewRoutePath(T configuration)
```

Called by the [Router] when the [Router.routeInformationProvider] reports that a new route has been pushed to the application by the operating system.

Consider using a [SynchronousFuture] if the result can be computed synchronously, so that the [Router] does not need to wait for the next microtask to schedule a build.

### setRestoredRoutePath

```dart
Future<void> setRestoredRoutePath(T configuration)
```

Called by the [Router] during state restoration.

When the [Router] is configured for state restoration, it will persist the value of [currentConfiguration] during state serialization. During state restoration, the [Router] calls this method (instead of [setInitialRoutePath]) to pass the previous configuration back to the delegate. It is the responsibility of the delegate to restore its internal state based on the provided configuration.

By default, this method forwards the `configuration` to [setNewRoutePath].

