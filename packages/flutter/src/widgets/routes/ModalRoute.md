---
title: ModalRoute
slug: ModalRoute-class
---

A route that blocks interaction with previous routes.

[ModalRoute]s cover the entire [Navigator]. They are not necessarily [opaque], however; for example, a pop-up menu uses a [ModalRoute] but only shows the menu in a small box overlapping the previous route.

The `T` type argument is the return value of the route. If there is no return value, consider using `void` as the return value.

See also:

- [Route], which further documents the meaning of the `T` generic type argument.

## 构造函数

### new

```dart
ModalRoute({
  RouteSettings? settings,
  bool? requestFocus,
  ui.ImageFilter? filter,
  TraversalEdgeBehavior? traversalEdgeBehavior,
  TraversalEdgeBehavior? directionalTraversalEdgeBehavior,
})
```

Creates a route that blocks interaction with previous routes.

## 静态方法

### canPopOf

```dart
bool? canPopOf(BuildContext context)
```

Returns [ModalRoute.canPop] for the modal route most closely associated with the given context.

Returns null if the given context is not associated with a modal route.

Use of this method will cause the given [context] to rebuild any time that the [ModalRoute.canPop] property of the ancestor [_ModalScopeStatus] changes.

### isActiveOf

```dart
bool? isActiveOf(BuildContext context)
```

Returns [ModalRoute.isActive] for the modal route most closely associated with the given context.

Returns null if the given context is not associated with a modal route.

Calling this method creates a dependency on the [ModalRoute] associated with the given [context]. As a result, the widget corresponding to [context] will be rebuilt whenever the route's [ModalRoute.isActive] changes.

### isCurrentOf

```dart
bool? isCurrentOf(BuildContext context)
```

Returns [ModalRoute.isCurrent] for the modal route most closely associated with the given context.

Returns null if the given context is not associated with a modal route.

Use of this method will cause the given [context] to rebuild any time that the [ModalRoute.isCurrent] property of the ancestor [_ModalScopeStatus] changes.

### isFirstOf

```dart
bool? isFirstOf(BuildContext context)
```

Returns [ModalRoute.isFirst] for the modal route most closely associated with the given context.

Returns null if the given context is not associated with a modal route.

Calling this method creates a dependency on the [ModalRoute] associated with the given [context]. As a result, the widget corresponding to [context] will be rebuilt whenever the route's [ModalRoute.isFirst] changes.

### of

```dart
ModalRoute<T>? of(BuildContext context)
```

Returns the modal route most closely associated with the given context.

Returns null if the given context is not associated with a modal route.

{@tool snippet}

Typical usage is as follows:

```dart
ModalRoute<int>? route = ModalRoute.of<int>(context);
```
{@end-tool}

The given [BuildContext] will be rebuilt if the state of the route changes while it is visible (specifically, if [isCurrent] or [canPop] change value).

### opaqueOf

```dart
bool? opaqueOf(BuildContext context)
```

Returns [ModalRoute.opaque] for the modal route most closely associated with the given context.

Returns null if the given context is not associated with a modal route.

Calling this method creates a dependency on the [ModalRoute] associated with the given [context]. As a result, the widget corresponding to [context] will be rebuilt whenever the route's [ModalRoute.opaque] changes.

### popDispositionOf

```dart
RoutePopDisposition? popDispositionOf(BuildContext context)
```

Returns [ModalRoute.popDisposition] for the modal route most closely associated with the given context.

Returns null if the given context is not associated with a modal route.

Calling this method creates a dependency on the [ModalRoute] associated with the given [context]. As a result, the widget corresponding to [context] will be rebuilt whenever the route's [ModalRoute.popDisposition] changes.

### settingsOf

```dart
RouteSettings? settingsOf(BuildContext context)
```

Returns [ModalRoute.settings] for the modal route most closely associated with the given context.

Returns null if the given context is not associated with a modal route.

Calling this method creates a dependency on the [ModalRoute] associated with the given [context]. As a result, the widget corresponding to [context] will be rebuilt whenever the route's [ModalRoute.settings] changes.

### withName

```dart
RoutePredicate withName(String name)
```

Returns a predicate that's true if the route has the specified name and if popping the route will not yield the same route, i.e. if the route's [willHandlePopInternally] property is false.

This function is typically used with [Navigator.popUntil()].

## 实例属性

### barrierColor
no setter
{@template flutter.widgets.ModalRoute.barrierColor}
The color to use for the modal barrier. If this is null, the barrier will be transparent.

The modal barrier is the scrim that is rendered behind each route, which generally prevents the user from interacting with the route below the current route, and normally partially obscures such routes.

For example, when a dialog is on the screen, the page below the dialog is usually darkened by the modal barrier.

The color is ignored, and the barrier made invisible, when [ModalRoute.offstage] is true.

While the route is animating into position, the color is animated from transparent to the specified color.
{@endtemplate}

If this getter would ever start returning a different color, one of the [changedInternalState] or [changedExternalState] methods should be invoked so that the change can take effect.

It is safe to use `navigator.context` to look up inherited widgets here, because the [Navigator] calls [changedExternalState] whenever its dependencies change, and [changedExternalState] causes the modal barrier to rebuild.

{@tool snippet}

For example, to make the barrier color use the theme's background color, one could say:

```dart
Color get barrierColor => Theme.of(navigator.context).colorScheme.surface;
```

{@end-tool}

See also:

- [barrierDismissible], which controls the behavior of the barrier when tapped.
- [ModalBarrier], the widget that implements this feature.

### barrierCurve
no setter
The curve that is used for animating the modal barrier in and out.

The modal barrier is the scrim that is rendered behind each route, which generally prevents the user from interacting with the route below the current route, and normally partially obscures such routes.

For example, when a dialog is on the screen, the page below the dialog is usually darkened by the modal barrier.

While the route is animating into position, the color is animated from transparent to the specified [barrierColor].

If this getter would ever start returning a different curve, either [changedInternalState] or [changedExternalState] should be invoked so that the change can take effect.

It is safe to use `navigator.context` to look up inherited widgets here, because the [Navigator] calls [changedExternalState] whenever its dependencies change, and [changedExternalState] causes the modal barrier to rebuild.

It defaults to [Curves.ease].

See also:

- [barrierColor], which determines the color that the modal transitions to.
- [Curves] for a collection of common curves.
- [AnimatedModalBarrier], the widget that implements this feature.

### barrierDismissible
no setter
{@template flutter.widgets.ModalRoute.barrierDismissible}
Whether you can dismiss this route by tapping the modal barrier.

The modal barrier is the scrim that is rendered behind each route, which generally prevents the user from interacting with the route below the current route, and normally partially obscures such routes.

For example, when a dialog is on the screen, the page below the dialog is usually darkened by the modal barrier.

If [barrierDismissible] is true, then tapping this barrier, pressing the escape key on the keyboard, or calling route popping functions such as [Navigator.pop] will cause the current route to be popped with null as the value.

If [barrierDismissible] is false, then tapping the barrier has no effect.

If this getter would ever start returning a different value, either [changedInternalState] or [changedExternalState] should be invoked so that the change can take effect.

It is safe to use `navigator.context` to look up inherited widgets here, because the [Navigator] calls [changedExternalState] whenever its dependencies change, and [changedExternalState] causes the modal barrier to rebuild.

See also:

- [Navigator.pop], which is used to dismiss the route.
- [barrierColor], which controls the color of the scrim for this route.
- [ModalBarrier], the widget that implements this feature.
{@endtemplate}

### barrierLabel
no setter
{@template flutter.widgets.ModalRoute.barrierLabel}
The semantic label used for a dismissible barrier.

If the barrier is dismissible, this label will be read out if accessibility tools (like VoiceOver on iOS) focus on the barrier.

The modal barrier is the scrim that is rendered behind each route, which generally prevents the user from interacting with the route below the current route, and normally partially obscures such routes.

For example, when a dialog is on the screen, the page below the dialog is usually darkened by the modal barrier.
{@endtemplate}

If this getter would ever start returning a different label, either [changedInternalState] or [changedExternalState] should be invoked so that the change can take effect.

It is safe to use `navigator.context` to look up inherited widgets here, because the [Navigator] calls [changedExternalState] whenever its dependencies change, and [changedExternalState] causes the modal barrier to rebuild.

See also:

- [barrierDismissible], which controls the behavior of the barrier when tapped.
- [ModalBarrier], the widget that implements this feature.

### canPop
no setter
Whether this route can be popped.

A route can be popped if there is at least one active route below it, or if [willHandlePopInternally] returns true.

When this changes, if the route is visible, the route will rebuild, and any widgets that used [ModalRoute.of] will be notified.

### delegatedTransition
no setter
The [DelegatedTransitionBuilder] provided to the route below this one in the navigation stack.

{@template flutter.widgets.delegatedTransition}
Used for the purposes of coordinating transitions between two routes with different route transitions. When a route is added to the stack, the original topmost route will look for this transition, and if available, it will use the `delegatedTransition` from the incoming transition to animate off the screen.

If the return of the [DelegatedTransitionBuilder] is null, then by default the original transition of the routes will be used. This is useful if a route can conditionally provide a transition based on the [BuildContext].
{@endtemplate}

The [ModalRoute] receiving this transition will set it to their [receivedTransition] property.

{@tool dartpad}
This sample shows an app that uses three different page transitions, a Material Zoom transition, the standard Cupertino sliding transition, and a custom vertical transition. All of the page routes are able to inform the previous page how to transition off the screen to sync with the new page.

** See code in examples/api/lib/widgets/routes/flexible_route_transitions.0.dart **
{@end-tool}

{@tool dartpad}
This sample shows an app that uses the same transitions as the previous sample, this time in a [MaterialApp.router].

** See code in examples/api/lib/widgets/routes/flexible_route_transitions.1.dart **
{@end-tool}

### directionalTraversalEdgeBehavior
Controls the directional transfer of focus beyond the first and the last items of a [FocusScopeNode].

If set to null, [Navigator.routeDirectionalTraversalEdgeBehavior] is used.

### filter
The filter to add to the barrier.

If given, this filter will be applied to the modal barrier using [BackdropFilter]. This allows blur effects, for example.

### fullscreenDialog
no setter
{@macro flutter.widgets.RawDialogRoute.fullscreenDialog}

### hasScopedWillPopCallback
no setter
True if one or more [WillPopCallback] callbacks exist.

This method is used to disable the horizontal swipe pop gesture supported by [MaterialPageRoute] for [TargetPlatform.iOS] and [TargetPlatform.macOS]. If a pop might be vetoed, then the back gesture is disabled.

The [buildTransitions] method will not be called again if this changes, since it can change during the build as descendants of the route add or remove callbacks.

See also:

- [addScopedWillPopCallback], which adds a callback.
- [removeScopedWillPopCallback], which removes a callback.
- [willHandlePopInternally], which reports on another reason why a pop might be vetoed.

### impliesAppBarDismissal
no setter
Whether an [AppBar] in the route should automatically add a back button or close button.

This getter returns true if there is at least one active route below it, or there is at least one [LocalHistoryEntry] with [impliesAppBarDismissal] set to true

### maintainState
no setter
{@template flutter.widgets.ModalRoute.maintainState}
Whether the route should remain in memory when it is inactive.

If this is true, then the route is maintained, so that any futures it is holding from the next route will properly resolve when the next route pops. If this is not necessary, this can be set to false to allow the framework to entirely discard the route's widget hierarchy when it is not visible.

Setting [maintainState] to false does not guarantee that the route will be discarded. For instance, it will not be discarded if it is still visible because the next above it is not opaque (e.g. it is a popup dialog).
{@endtemplate}

If this getter would ever start returning a different value, the [changedInternalState] should be invoked so that the change can take effect.

See also:

- [OverlayEntry.maintainState], which is the underlying implementation of this property.

### offstage
no setter
Whether this route is currently offstage.

On the first frame of a route's entrance transition, the route is built [Offstage] using an animation progress of 1.0. The route is invisible and non-interactive, but each widget has its final size and position. This mechanism lets the [HeroController] determine the final local of any hero widgets being animated as part of the transition.

The modal barrier, if any, is not rendered if [offstage] is true (see [barrierColor]).

Whenever this changes value, [changedInternalState] is called.

### popDisposition
override
no setter
Returns [RoutePopDisposition.doNotPop] if any of the [PopEntry] instances registered with [registerPopEntry] have [PopEntry.canPopNotifier] set to false.

Typically this method is not overridden because applications usually don't create modal routes directly, they use higher level primitives like [showDialog]. The scoped [PopEntry] list makes it possible for ModalRoute descendants to collectively define the value of [popDisposition].

See also:

- [Form], which provides an `onPopInvokedWithResult` callback that is similar.
- [registerPopEntry], which adds a [PopEntry] to the list this method checks.
- [unregisterPopEntry], which removes a [PopEntry] from the list this method checks.

### popGestureEnabled
override
no setter
Whether a pop gesture can be started by the user for this route.

Returns true if the user can edge-swipe to a previous route.

This should only be used between frames, not during build.

### popGestureInProgress
no setter
True if a back gesture (iOS-style back swipe or Android predictive back) is currently underway for this route.

See also:

- [popGestureEnabled], which returns true if a user-triggered pop gesture would be allowed.

### receivedTransition
The [DelegatedTransitionBuilder] received from the route above this one in the navigation stack.

{@macro flutter.widgets.delegatedTransition}

The `receivedTransition` will use the above route's [delegatedTransition] in order to show the right route transition when the above route either enters or leaves the navigation stack. If not null, the `receivedTransition` will wrap the route content.

### semanticsDismissible
no setter
Whether the semantics of the modal barrier are included in the semantics tree.

The modal barrier is the scrim that is rendered behind each route, which generally prevents the user from interacting with the route below the current route, and normally partially obscures such routes.

If [semanticsDismissible] is true, then modal barrier semantics are included in the semantics tree.

If [semanticsDismissible] is false, then modal barrier semantics are excluded from the semantics tree and tapping on the modal barrier has no effect.

If this getter would ever start returning a different value, either [changedInternalState] or [changedExternalState] should be invoked so that the change can take effect.

It is safe to use `navigator.context` to look up inherited widgets here, because the [Navigator] calls [changedExternalState] whenever its dependencies change, and [changedExternalState] causes the modal barrier to rebuild.

### subtreeContext
no setter
The build context for the subtree containing the primary content of this route.

### traversalEdgeBehavior
Controls the transfer of focus beyond the first and the last items of a [FocusScopeNode].

If set to null, [Navigator.routeTraversalEdgeBehavior] is used.

## 实例方法

### addScopedWillPopCallback

```dart
void addScopedWillPopCallback(WillPopCallback callback)
```

Enables this route to veto attempts by the user to dismiss it.

This callback runs asynchronously and it's possible that it will be called after its route has been disposed. The callback should check [State.mounted] before doing anything.

A typical application of this callback would be to warn the user about unsaved [Form] data if the user attempts to back out of the form. In that case, use the [Form.onWillPop] property to register the callback.

See also:

- [WillPopScope], which manages the registration and unregistration process automatically.
- [Form], which provides an `onWillPop` callback that uses this mechanism.
- [willPop], which runs the callbacks added with this method.
- [removeScopedWillPopCallback], which removes a callback from the list that [willPop] checks.

### buildModalBarrier

```dart
Widget buildModalBarrier()
```

Build the barrier for this [ModalRoute], subclasses can override this method to create their own barrier with customized features such as color or accessibility focus size.

See also:
- [ModalBarrier], which is typically used to build a barrier.
- [ModalBottomSheetRoute], which overrides this method to build a customized barrier.

### buildPage

```dart
Widget buildPage(
  BuildContext context,
  Animation<double> animation,
  Animation<double> secondaryAnimation,
)
```

Override this method to build the primary content of this route.

The arguments have the following meanings:

- `context`: The context in which the route is being built.
- [animation]: The animation for this route's transition. When entering, the animation runs forward from 0.0 to 1.0. When exiting, this animation runs backwards from 1.0 to 0.0.
- [secondaryAnimation]: The animation for the route being pushed on top of this route. This animation lets this route coordinate with the entrance and exit transition of routes pushed on top of this route.

This method is only called when the route is first built, and rarely thereafter. In particular, it is not automatically called again when the route's state changes unless it uses [ModalRoute.of]. For a builder that is called every time the route's state changes, consider [buildTransitions]. For widgets that change their behavior when the route's state changes, consider [ModalRoute.of] to obtain a reference to the route; this will cause the widget to be rebuilt each time the route changes state.

In general, [buildPage] should be used to build the page contents, and [buildTransitions] for the widgets that change as the page is brought in and out of view. Avoid using [buildTransitions] for content that never changes; building such content once from [buildPage] is more efficient.

### buildTransitions

```dart
Widget buildTransitions(
  BuildContext context,
  Animation<double> animation,
  Animation<double> secondaryAnimation,
  Widget child,
)
```

Override this method to wrap the [child] with one or more transition widgets that define how the route arrives on and leaves the screen.

By default, the child (which contains the widget returned by [buildPage]) is not wrapped in any transition widgets.

The [buildTransitions] method, in contrast to [buildPage], is called each time the [Route]'s state changes while it is visible (e.g. if the value of [canPop] changes on the active route).

The [buildTransitions] method is typically used to define transitions that animate the new topmost route's comings and goings. When the [Navigator] pushes a route on the top of its stack, the new route's primary [animation] runs from 0.0 to 1.0. When the Navigator pops the topmost route, e.g. because the use pressed the back button, the primary animation runs from 1.0 to 0.0.

{@tool snippet}
The following example uses the primary animation to drive a [SlideTransition] that translates the top of the new route vertically from the bottom of the screen when it is pushed on the Navigator's stack. When the route is popped the SlideTransition translates the route from the top of the screen back to the bottom.

We've used [PageRouteBuilder] to demonstrate the [buildTransitions] method here. The body of an override of the [buildTransitions] method would be defined in the same way.

```dart
PageRouteBuilder<void>(
  pageBuilder: (BuildContext context,
      Animation<double> animation,
      Animation<double> secondaryAnimation,
  ) {
    return Scaffold(
      appBar: AppBar(title: const Text('Hello')),
      body: const Center(
        child: Text('Hello World'),
      ),
    );
  },
  transitionsBuilder: (
      BuildContext context,
      Animation<double> animation,
      Animation<double> secondaryAnimation,
      Widget child,
   ) {
    return SlideTransition(
      position: Tween<Offset>(
        begin: const Offset(0.0, 1.0),
        end: Offset.zero,
      ).animate(animation),
      child: child, // child is the value returned by pageBuilder
    );
  },
)
```
{@end-tool}

When the [Navigator] pushes a route on the top of its stack, the [secondaryAnimation] can be used to define how the route that was on the top of the stack leaves the screen. Similarly when the topmost route is popped, the secondaryAnimation can be used to define how the route below it reappears on the screen. When the Navigator pushes a new route on the top of its stack, the old topmost route's secondaryAnimation runs from 0.0 to 1.0. When the Navigator pops the topmost route, the secondaryAnimation for the route below it runs from 1.0 to 0.0.

{@tool snippet}
The example below adds a transition that's driven by the [secondaryAnimation]. When this route disappears because a new route has been pushed on top of it, it translates in the opposite direction of the new route. Likewise when the route is exposed because the topmost route has been popped off.

```dart
PageRouteBuilder<void>(
  pageBuilder: (BuildContext context,
      Animation<double> animation,
      Animation<double> secondaryAnimation,
  ) {
    return Scaffold(
      appBar: AppBar(title: const Text('Hello')),
      body: const Center(
        child: Text('Hello World'),
      ),
    );
  },
  transitionsBuilder: (
      BuildContext context,
      Animation<double> animation,
      Animation<double> secondaryAnimation,
      Widget child,
  ) {
    return SlideTransition(
      position: Tween<Offset>(
        begin: const Offset(0.0, 1.0),
        end: Offset.zero,
      ).animate(animation),
      child: SlideTransition(
        position: Tween<Offset>(
          begin: Offset.zero,
          end: const Offset(0.0, 1.0),
        ).animate(secondaryAnimation),
        child: child,
      ),
     );
  },
)
```
{@end-tool}

In practice the `secondaryAnimation` is used pretty rarely.

The arguments to this method are as follows:

- `context`: The context in which the route is being built.
- [animation]: When the [Navigator] pushes a route on the top of its stack, the new route's primary [animation] runs from 0.0 to 1.0. When the [Navigator] pops the topmost route this animation runs from 1.0 to 0.0.
- [secondaryAnimation]: When the Navigator pushes a new route on the top of its stack, the old topmost route's [secondaryAnimation] runs from 0.0 to 1.0. When the [Navigator] pops the topmost route, the [secondaryAnimation] for the route below it runs from 1.0 to 0.0.
- `child`, the page contents, as returned by [buildPage].

See also:

- [buildPage], which is used to describe the actual contents of the page, and whose result is passed to the `child` argument of this method.

### registerPopEntry

```dart
void registerPopEntry(PopEntry<Object?> popEntry)
```

Registers the existence of a [PopEntry] in the route.

[PopEntry] instances registered in this way will have their [PopEntry.onPopInvokedWithResult] callbacks called when a route is popped or a pop is attempted. They will also be able to block pop operations with [PopEntry.canPopNotifier] through this route's [popDisposition] method.

See also:

- [unregisterPopEntry], which performs the opposite operation.

### removeScopedWillPopCallback

```dart
void removeScopedWillPopCallback(WillPopCallback callback)
```

Remove one of the callbacks run by [willPop].

See also:

- [Form], which provides an `onWillPop` callback that uses this mechanism.
- [addScopedWillPopCallback], which adds callback to the list checked by [willPop].

### setState

```dart
void setState(VoidCallback fn)
```

Schedule a call to [buildTransitions].

Whenever you need to change internal state for a [ModalRoute] object, make the change in a function that you pass to [setState], as in:

```dart
setState(() { _myState = newValue; });
```

If you just change the state directly without calling [setState], then the route will not be scheduled for rebuilding, meaning that its rendering will not be updated.

### unregisterPopEntry

```dart
void unregisterPopEntry(PopEntry<Object?> popEntry)
```

Unregisters a [PopEntry] in the route's widget subtree.

See also:

- [registerPopEntry], which performs the opposite operation.

### willPop

```dart
Future<RoutePopDisposition> willPop()
```

override
Returns [RoutePopDisposition.doNotPop] if any of callbacks added with [addScopedWillPopCallback] returns either false or null. If they all return true, the base [Route.willPop]'s result will be returned. The callbacks will be called in the order they were added, and will only be called if all previous callbacks returned true.

Typically this method is not overridden because applications usually don't create modal routes directly, they use higher level primitives like [showDialog]. The scoped [WillPopCallback] list makes it possible for ModalRoute descendants to collectively define the value of [willPop].

See also:

- [Form], which provides an `onWillPop` callback that uses this mechanism.
- [addScopedWillPopCallback], which adds a callback to the list this method checks.
- [removeScopedWillPopCallback], which removes a callback from the list this method checks.

