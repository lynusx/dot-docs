---
title: Route
slug: Route-class
---

An abstraction for an entry managed by a [Navigator].

This class defines an abstract interface between the navigator and the "routes" that are pushed on and popped off the navigator. Most routes have visual affordances, which they place in the navigators [Overlay] using one or more [OverlayEntry] objects.

See [Navigator] for more explanation of how to use a [Route] with navigation, including code examples.

See [MaterialPageRoute] for a route that replaces the entire screen with a platform-adaptive transition.

A route can belong to a page if the [settings] are a subclass of [Page]. A page-based route, as opposed to a pageless route, is created from [Page.createRoute] during [Navigator.pages] updates. The page associated with this route may change during the lifetime of the route. If the [Navigator] updates the page of this route, it calls [changedInternalState] to notify the route that the page has been updated.

The type argument `T` is the route's return type, as used by [currentResult], [popped], and [didPop]. The type `void` may be used if the route does not return a value.

## 构造函数

### new

```dart
Route({RouteSettings? settings, bool? requestFocus})
```

Initialize the [Route].

If the [settings] are not provided, an empty [RouteSettings] object is used instead.

{@template flutter.widgets.navigator.Route.requestFocus}
If [requestFocus] is not provided, the value of [Navigator.requestFocus] is used instead.
{@endtemplate}

## 实例属性

### currentResult
no setter
When this route is popped (see [Navigator.pop]) if the result isn't specified or if it's null, this value will be used instead.

This fallback is implemented by [didComplete]. This value is used if the argument to that method is null.

### hasActiveRouteBelow
no setter
Whether there is at least one active route underneath this route.

### isActive
no setter
Whether this route is on the navigator.

If the route is not only active, but also the current route (the top-most route), then [isCurrent] will also be true. If it is the first route (the bottom-most route), then [isFirst] will also be true.

If a higher route is entirely opaque, then the route will be active but not rendered. It is even possible for the route to be active but for the stateful widgets within the route to not be instantiated. See [ModalRoute.maintainState].

### isCurrent
no setter
Whether this route is the top-most route on the navigator.

If this is true, then [isActive] is also true.

### isFirst
no setter
Whether this route is the bottom-most active route on the navigator.

If [isFirst] and [isCurrent] are both true then this is the only route on the navigator (and [isActive] will also be true).

### navigator
no setter
The navigator that the route is in, if any.

### overlayEntries
no setter
The overlay entries of this route.

These are typically populated by [install]. The [Navigator] is in charge of adding them to and removing them from the [Overlay].

There must be at least one entry in this list after [install] has been invoked.

The [Navigator] will take care of keeping the entries together if the route is moved in the history.

### popDisposition
no setter
Returns whether calling [Navigator.maybePop] when this [Route] is current ([isCurrent]) should do anything.

[Navigator.maybePop] is usually used instead of [Navigator.pop] to handle the system back button, when it hasn't been disabled via [SystemNavigator.setFrameworkHandlesBack].

By default, if a [Route] is the first route in the history (i.e., if [isFirst]), it reports that pops should be bubbled ([RoutePopDisposition.bubble]). This behavior prevents the user from popping the first route off the history and being stranded at a blank screen; instead, the larger scope is popped (e.g. the application quits, so that the user returns to the previous application).

In other cases, the default behavior is to accept the pop ([RoutePopDisposition.pop]).

The third possible value is [RoutePopDisposition.doNotPop], which causes the pop request to be ignored entirely.

See also:

- [Form], which provides a [Form.canPop] boolean that is similar.
- [PopScope], a widget that provides a way to intercept the back button.
- [Page.canPop], a way for [Page] to affect this property.

### popped
no setter
A future that completes when this route is popped off the navigator.

The future completes with the value given to [Navigator.pop], if any, or else the value of [currentResult]. See [didComplete] for more discussion on this topic.

### requestFocus
no setter
When the route state is updated, request focus if the current route is at the top.

If not provided in the constructor, [Navigator.requestFocus] is used instead.

### restorationScopeId
no setter
The restoration scope ID to be used for the [RestorationScope] surrounding this route.

The restoration scope ID is null if restoration is currently disabled for this route.

If the restoration scope ID changes (e.g. because restoration is enabled or disabled) during the life of the route, the [ValueListenable] notifies its listeners. As an example, the ID changes to null while the route is transitioning off screen, which triggers a notification on this field. At that point, the route is considered as no longer present for restoration purposes and its state will not be restored.

### settings
no setter
The settings for this route.

See [RouteSettings] for details.

The settings can change during the route's lifetime. If the settings change, the route's overlays will be marked dirty (see [changedInternalState]).

If the route is created from a [Page] in the [Navigator.pages] list, then this will be a [Page] subclass, and it will be updated each time its corresponding [Page] in the [Navigator.pages] has changed. Once the [Route] is removed from the history, this value stops updating (and remains with its last value).

### willHandlePopInternally
no setter
Whether calling [didPop] would return false.

## 实例方法

### changedExternalState

```dart
void changedExternalState()
```

Called whenever the [Navigator] has updated in some manner that might affect routes, to indicate that the route may wish to rebuild as well.

This is called by the [Navigator] whenever the [NavigatorState]'s [State.widget] changes (as in [State.didUpdateWidget]), for example because the [MaterialApp] has been rebuilt. This ensures that routes that directly refer to the state of the widget that built the [MaterialApp] will be notified when that widget rebuilds, since it would otherwise be difficult to notify the routes that state they depend on may have changed.

It is also called whenever the [Navigator]'s dependencies change (as in [State.didChangeDependencies]). This allows routes to use the [Navigator]'s context ([NavigatorState.context]), for example in [ModalRoute.barrierColor], and update accordingly.

The [ModalRoute] subclass overrides this to force the barrier overlay to rebuild.

See also:

- [changedInternalState], the equivalent but for changes to the internal state of the route.

### changedInternalState

```dart
void changedInternalState()
```

Called whenever the internal state of the route has changed.

This should be called whenever [willHandlePopInternally], [didPop], [ModalRoute.offstage], or other internal state of the route changes value. It is used by [ModalRoute], for example, to report the new information via its inherited widget to any children of the route.

See also:

- [changedExternalState], which is called when the [Navigator] has updated in some manner that might affect the routes.

### didAdd

```dart
void didAdd()
```

Called after [install] when the route is added to the navigator.

This method is called instead of [didPush] when the route immediately appears on screen without any push transition.

The [didChangeNext] and [didChangePrevious] methods are typically called immediately after this method is called.

### didChangeNext

```dart
void didChangeNext(Route<dynamic>? nextRoute)
```

This route's next route has changed to the given new route.

This is called on a route whenever the next route changes for any reason, so long as it is in the history, including when a route is first added to a [Navigator] (e.g. by [Navigator.push]), except for cases when [didPopNext] would be called.

The `nextRoute` argument will be null if there's no new next route (i.e. if [isCurrent] is true).

### didChangePrevious

```dart
void didChangePrevious(Route<dynamic>? previousRoute)
```

This route's previous route has changed to the given new route.

This is called on a route whenever the previous route changes for any reason, so long as it is in the history, except for immediately after the route itself has been pushed (in which case [didPush] or [didReplace] will be called instead).

The `previousRoute` argument will be null if there's no previous route (i.e. if [isFirst] is true).

### didComplete

```dart
void didComplete(T? result)
```

The route was popped or is otherwise being removed somewhat gracefully.

This is called by [didPop] and in response to [NavigatorState.pushReplacement]. If [didPop] was not called, then the [NavigatorState.finalizeRoute] method must be called immediately, and no exit animation will run.

The [popped] future is completed by this method. The `result` argument specifies the value that this future is completed with, unless it is null, in which case [currentResult] is used instead.

This should be called before the pop animation, if any, takes place, though in some cases the animation may be driven by the user before the route is committed to being popped; this can in particular happen with the iOS-style back gesture. See [NavigatorState.didStartUserGesture].

### didPop

```dart
bool didPop(T? result)
```

A request was made to pop this route. If the route can handle it internally (e.g. because it has its own stack of internal state) then return false, otherwise return true (by returning the value of calling `super.didPop`). Returning false will prevent the default behavior of [NavigatorState.pop].

When this function returns true, the navigator removes this route from the history but does not yet call [dispose]. Instead, it is the route's responsibility to call [NavigatorState.finalizeRoute], which will in turn call [dispose] on the route. This sequence lets the route perform an exit animation (or some other visual effect) after being popped but prior to being disposed.

This method should call [didComplete] to resolve the [popped] future (and this is all that the default implementation does); routes should not wait for their exit animation to complete before doing so.

See [popped], [didComplete], and [currentResult] for a discussion of the `result` argument.

### didPopNext

```dart
void didPopNext(Route<dynamic> nextRoute)
```

The given route, which was above this one, has been popped off the navigator.

This route is now the current route ([isCurrent] is now true), and there is no next route.

### didPush

```dart
TickerFuture didPush()
```

Called after [install] when the route is pushed onto the navigator.

The returned value resolves when the push transition is complete.

The [didAdd] method will be called instead of [didPush] when the route immediately appears on screen without any push transition.

The [didChangeNext] and [didChangePrevious] methods are typically called immediately after this method is called.

### didReplace

```dart
void didReplace(Route<dynamic>? oldRoute)
```

Called after [install] when the route replaced another in the navigator.

The [didChangeNext] and [didChangePrevious] methods are typically called immediately after this method is called.

### dispose

```dart
void dispose()
```

Discards any resources used by the object.

This method should not remove its [overlayEntries] from the [Overlay]. The object's owner is in charge of doing that.

After this is called, the object is not in a usable state and should be discarded.

This method should only be called by the object's owner; typically the [Navigator] owns a route and so will call this method when the route is removed, after which the route is no longer referenced by the navigator.

### install

```dart
void install()
```

Called when the route is inserted into the navigator.

Uses this to populate [overlayEntries]. There must be at least one entry in this list after [install] has been invoked. The [Navigator] will be in charge to add them to the [Overlay] or remove them from it by calling [OverlayEntry.remove].

### onPopInvoked

```dart
void onPopInvoked(bool didPop)
```

Called after a route pop was handled.

Even when the pop is canceled, for example by a [PopScope] widget, this will still be called. The `didPop` parameter indicates whether or not the back navigation actually happened successfully.

### onPopInvokedWithResult

```dart
void onPopInvokedWithResult(bool didPop, T? result)
```

{@template flutter.widgets.navigator.onPopInvokedWithResult}
Called after a route pop was handled.

Even when the pop is canceled, for example by a [PopScope] widget, this will still be called. The `didPop` parameter indicates whether or not the back navigation actually happened successfully.
{@endtemplate}

### willPop

```dart
Future<RoutePopDisposition> willPop()
```

Returns whether calling [Navigator.maybePop] when this [Route] is current ([isCurrent]) should do anything.

[Navigator.maybePop] is usually used instead of [Navigator.pop] to handle the system back button.

By default, if a [Route] is the first route in the history (i.e., if [isFirst]), it reports that pops should be bubbled ([RoutePopDisposition.bubble]). This behavior prevents the user from popping the first route off the history and being stranded at a blank screen; instead, the larger scope is popped (e.g. the application quits, so that the user returns to the previous application).

In other cases, the default behavior is to accept the pop ([RoutePopDisposition.pop]).

The third possible value is [RoutePopDisposition.doNotPop], which causes the pop request to be ignored entirely.

See also:

- [Form], which provides a [Form.onWillPop] callback that uses this mechanism.
- [WillPopScope], another widget that provides a way to intercept the back button.

