---
title: Navigator
slug: Navigator-class
---

A widget that manages a set of child widgets with a stack discipline.

Many apps have a navigator near the top of their widget hierarchy in order to display their logical history using an [Overlay] with the most recently visited pages visually on top of the older pages. Using this pattern lets the navigator visually transition from one page to another by moving the widgets around in the overlay. Similarly, the navigator can be used to show a dialog by positioning the dialog widget above the current page.

## Using the Pages API

The [Navigator] will convert its [Navigator.pages] into a stack of [Route]s if it is provided. A change in [Navigator.pages] will trigger an update to the stack of [Route]s. The [Navigator] will update its routes to match the new configuration of its [Navigator.pages]. To use this API, one can create a [Page] subclass and defines a list of [Page]s for [Navigator.pages]. A [Navigator.onPopPage] callback is also required to properly clean up the input pages in case of a pop.

By Default, the [Navigator] will use [DefaultTransitionDelegate] to decide how routes transition in or out of the screen. To customize it, define a [TransitionDelegate] subclass and provide it to the [Navigator.transitionDelegate].

For more information on using the pages API, see the [Router] widget.

## Using the Navigator API

Mobile apps typically reveal their contents via full-screen elements called "screens" or "pages". In Flutter these elements are called routes and they're managed by a [Navigator] widget. The navigator manages a stack of [Route] objects and provides two ways for managing the stack, the declarative API [Navigator.pages] or imperative API [Navigator.push] and [Navigator.pop].

When your user interface fits this paradigm of a stack, where the user should be able to _navigate_ back to an earlier element in the stack, the use of routes and the Navigator is appropriate. On certain platforms, such as Android, the system UI will provide a back button (outside the bounds of your application) that will allow the user to navigate back to earlier routes in your application's stack. On platforms that don't have this built-in navigation mechanism, the use of an [AppBar] (typically used in the [Scaffold.appBar] property) can automatically add a back button for user navigation.

### Displaying a full-screen route

Although you can create a navigator directly, it's most common to use the navigator created by the `Router` which itself is created and configured by a [WidgetsApp] or a [MaterialApp] widget. You can refer to that navigator with [Navigator.of].

A [MaterialApp] is the simplest way to set things up. The [MaterialApp]'s home becomes the route at the bottom of the [Navigator]'s stack. It is what you see when the app is launched.

```dart
void main() {
  runApp(const MaterialApp(home: MyAppHome()));
}
```

To push a new route on the stack you can create an instance of [MaterialPageRoute] with a builder function that creates whatever you want to appear on the screen. For example:

```dart
Navigator.push(context, MaterialPageRoute<void>(
  builder: (BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('My Page')),
      body: Center(
        child: TextButton(
          child: const Text('POP'),
          onPressed: () {
            Navigator.pop(context);
          },
        ),
      ),
    );
  },
));
```

The route defines its widget with a builder function instead of a child widget because it will be built and rebuilt in different contexts depending on when it's pushed and popped.

As you can see, the new route can be popped, revealing the app's home page, with the Navigator's pop method:

```dart
Navigator.pop(context);
```

It usually isn't necessary to provide a widget that pops the Navigator in a route with a [Scaffold] because the Scaffold automatically adds a 'back' button to its AppBar. Pressing the back button causes [Navigator.pop] to be called. On Android, pressing the system back button does the same thing.

### Using named navigator routes

Mobile apps often manage a large number of routes and it's often easiest to refer to them by name. Route names, by convention, use a path-like structure (for example, '/a/b/c'). The app's home page route is named '/' by default.

The [MaterialApp] can be created with a [Map<String, WidgetBuilder>] which maps from a route's name to a builder function that will create it. The [MaterialApp] uses this map to create a value for its navigator's [onGenerateRoute] callback.

```dart
void main() {
  runApp(MaterialApp(
    home: const MyAppHome(), // becomes the route named '/'
    routes: <String, WidgetBuilder> {
      '/a': (BuildContext context) => const MyPage(title: Text('page A')),
      '/b': (BuildContext context) => const MyPage(title: Text('page B')),
      '/c': (BuildContext context) => const MyPage(title: Text('page C')),
    },
  ));
}
```

To show a route by name:

```dart
Navigator.pushNamed(context, '/b');
```

### Routes can return a value

When a route is pushed to ask the user for a value, the value can be returned via the [pop] method's result parameter.

Methods that push a route return a [Future]. The Future resolves when the route is popped and the [Future]'s value is the [pop] method's `result` parameter.

For example if we wanted to ask the user to press 'OK' to confirm an operation we could `await` the result of [Navigator.push]:

```dart
bool? value = await Navigator.push(context, MaterialPageRoute<bool>(
  builder: (BuildContext context) {
    return Center(
      child: GestureDetector(
        child: const Text('OK'),
        onTap: () { Navigator.pop(context, true); }
      ),
    );
  }
));
```

If the user presses 'OK' then value will be true. If the user backs out of the route, for example by pressing the Scaffold's back button, the value will be null.

When a route is used to return a value, the route's type parameter must match the type of [pop]'s result. That's why we've used `MaterialPageRoute<bool>` instead of `MaterialPageRoute<void>` or just `MaterialPageRoute`. (If you prefer to not specify the types, though, that's fine too.)

### Popup routes

Routes don't have to obscure the entire screen. [PopupRoute]s cover the screen with a [ModalRoute.barrierColor] that can be only partially opaque to allow the current screen to show through. Popup routes are "modal" because they block input to the widgets below.

There are functions which create and show popup routes. For example: [showDialog], [showMenu], and [showModalBottomSheet]. These functions return their pushed route's Future as described above. Callers can await the returned value to take an action when the route is popped, or to discover the route's value.

There are also widgets which create popup routes, like [PopupMenuButton] and [DropdownButton]. These widgets create internal subclasses of PopupRoute and use the Navigator's push and pop methods to show and dismiss them.

### Custom routes

You can create your own subclass of one of the widget library route classes like [PopupRoute], [ModalRoute], or [PageRoute], to control the animated transition employed to show the route, the color and behavior of the route's modal barrier, and other aspects of the route.

The [PageRouteBuilder] class makes it possible to define a custom route in terms of callbacks. Here's an example that rotates and fades its child when the route appears or disappears. This route does not obscure the entire screen because it specifies `opaque: false`, just as a popup route does.

```dart
Navigator.push(context, PageRouteBuilder<void>(
  opaque: false,
  pageBuilder: (BuildContext context, _, _) {
    return const Center(child: Text('My PageRoute'));
  },
  transitionsBuilder: (_, Animation<double> animation, _, Widget child) {
    return FadeTransition(
      opacity: animation,
      child: RotationTransition(
        turns: Tween<double>(begin: 0.5, end: 1.0).animate(animation),
        child: child,
      ),
    );
  }
));
```

The page route is built in two parts, the "page" and the "transitions". The page becomes a descendant of the child passed to the `transitionsBuilder` function. Typically the page is only built once, because it doesn't depend on its animation parameters (elided with `_` in this example). The transition is built on every frame for its duration.

(In this example, `void` is used as the return type for the route, because it does not return a value.)

### Nesting Navigators

An app can use more than one [Navigator]. Nesting one [Navigator] below another [Navigator] can be used to create an "inner journey" such as tabbed navigation, user registration, store checkout, or other independent journeys that represent a subsection of your overall application.

#### Example

It is standard practice for iOS apps to use tabbed navigation where each tab maintains its own navigation history. Therefore, each tab has its own [Navigator], creating a kind of "parallel navigation."

In addition to the parallel navigation of the tabs, it is still possible to launch full-screen pages that completely cover the tabs. For example: an on-boarding flow, or an alert dialog. Therefore, there must exist a "root" [Navigator] that sits above the tab navigation. As a result, each of the tab's [Navigator]s are actually nested [Navigator]s sitting below a single root [Navigator].

In practice, the nested [Navigator]s for tabbed navigation sit in the [WidgetsApp] and [CupertinoTabView] widgets and do not need to be explicitly created or managed.

{@tool sample}
The following example demonstrates how a nested [Navigator] can be used to present a standalone user registration journey.

Even though this example uses two [Navigator]s to demonstrate nested [Navigator]s, a similar result is possible using only a single [Navigator].

Run this example with `flutter run --route=/signup` to start it with the signup flow instead of on the home page.

** See code in examples/api/lib/widgets/navigator/navigator.0.dart **
{@end-tool}

[Navigator.of] operates on the nearest ancestor [Navigator] from the given [BuildContext]. Be sure to provide a [BuildContext] below the intended [Navigator], especially in large `build` methods where nested [Navigator]s are created. The [Builder] widget can be used to access a [BuildContext] at a desired location in the widget subtree.

### Finding the enclosing route

In the common case of a modal route, the enclosing route can be obtained from inside a build method using [ModalRoute.of]. To determine if the enclosing route is the active route (e.g. so that controls can be dimmed when the route is not active), the [Route.isCurrent] property can be checked on the returned route.

## State Restoration

If provided with a [restorationScopeId] and when surrounded by a valid [RestorationScope] the [Navigator] will restore its state by recreating the current history stack of [Route]s during state restoration and by restoring the internal state of those [Route]s. However, not all [Route]s on the stack can be restored:

- [Page]-based routes restore their state if [Page.restorationId] is provided.
- [Route]s added with the classic imperative API ([push], [pushNamed], and friends) can never restore their state.
- A [Route] added with the restorable imperative API ([restorablePush], [restorablePushNamed], and all other imperative methods with "restorable" in their name) restores its state if all routes below it up to and including the first [Page]-based route below it are restored. If there is no [Page]-based route below it, it only restores its state if all routes below it restore theirs.

If a [Route] is deemed restorable, the [Navigator] will set its [Route.restorationScopeId] to a non-null value. Routes can use that ID to store and restore their own state. As an example, the [ModalRoute] will use this ID to create a [RestorationScope] for its content widgets.

## 构造函数

### new

```dart
const Navigator({
  Key? key,
  List<Page<dynamic>> pages = const <Page<dynamic>>[],
  PopPageCallback? onPopPage,
  String? initialRoute,
  RouteListFactory onGenerateInitialRoutes =
      Navigator.defaultGenerateInitialRoutes,
  RouteFactory? onGenerateRoute,
  RouteFactory? onUnknownRoute,
  TransitionDelegate<dynamic> transitionDelegate =
      const DefaultTransitionDelegate<dynamic>(),
  bool reportsRouteUpdateToEngine = false,
  Clip clipBehavior = Clip.hardEdge,
  List<NavigatorObserver> observers = const <NavigatorObserver>[],
  bool requestFocus = true,
  String? restorationScopeId,
  TraversalEdgeBehavior routeTraversalEdgeBehavior =
      kDefaultRouteTraversalEdgeBehavior,
  TraversalEdgeBehavior routeDirectionalTraversalEdgeBehavior =
      kDefaultRouteDirectionalTraversalEdgeBehavior,
  DidRemovePageCallback? onDidRemovePage,
})
```

Creates a widget that maintains a stack-based history of child widgets.

If the [pages] is not empty, the [onPopPage] must not be null.

## 静态属性

### defaultRouteName
The name for the default route of the application.

See also:

- [dart:ui.PlatformDispatcher.defaultRouteName], which reflects the route that the application was started with.

## 静态方法

### canPop

```dart
bool canPop(BuildContext context)
```

Whether the navigator that most tightly encloses the given context can be popped.

{@template flutter.widgets.navigator.canPop}
The initial route cannot be popped off the navigator, which implies that this function returns true only if popping the navigator would not remove the initial route.

If there is no [Navigator] in scope, returns false.

Does not consider anything that might externally prevent popping, such as [PopEntry].
{@endtemplate}

See also:

- [Route.isFirst], which returns true for routes for which [canPop] returns false.

### defaultGenerateInitialRoutes

```dart
List<Route<dynamic>> defaultGenerateInitialRoutes(
  NavigatorState navigator,
  String initialRouteName,
)
```

Turn a route name into a set of [Route] objects.

This is the default value of [onGenerateInitialRoutes], which is used if [initialRoute] is not null.

If this string starts with a `/` character and has multiple `/` characters in it, then the string is split on those characters and substrings from the start of the string up to each such character are, in turn, used as routes to push.

For example, if the route `/stocks/HOOLI` was used as the [initialRoute], then the [Navigator] would push the following routes on startup: `/`, `/stocks`, `/stocks/HOOLI`. This enables deep linking while allowing the application to maintain a predictable route history.

### maybeOf

```dart
NavigatorState? maybeOf(
  BuildContext context, {
  bool rootNavigator = false,
})
```

The state from the closest instance of this class that encloses the given context, if any.

Typical usage is as follows:

```dart
NavigatorState? navigatorState = Navigator.maybeOf(context);
if (navigatorState != null) {
  navigatorState
    ..pop()
    ..pop()
    ..pushNamed('/settings');
}
```

If `rootNavigator` is set to true, the state from the furthest instance of this class is given instead. Useful for pushing contents above all subsequent instances of [Navigator].

Will return null if there is no ancestor [Navigator] in the `context`.

This method can be expensive (it walks the element tree).

### maybePop

```dart
Future<bool> maybePop(BuildContext context, [T? result])
```

Consults the current route's [Route.popDisposition] getter or [Route.willPop] method, and acts accordingly, potentially popping the route as a result; returns whether the pop request should be considered handled.

{@template flutter.widgets.navigator.maybePop}
If the [RoutePopDisposition] is [RoutePopDisposition.pop], then the [pop] method is called, and this method returns true, indicating that it handled the pop request.

If the [RoutePopDisposition] is [RoutePopDisposition.doNotPop], then this method returns true, but does not do anything beyond that.

If the [RoutePopDisposition] is [RoutePopDisposition.bubble], then this method returns false, and the caller is responsible for sending the request to the containing scope (e.g. by closing the application).

This method is typically called for a user-initiated [pop]. For example on Android it's called by the binding for the system's back button.

The `T` type argument is the type of the return value of the current route. (Typically this isn't known; consider specifying `dynamic` or `Null`.)
{@endtemplate}

See also:

- [Form], which provides an `onWillPop` callback that enables the form to veto a [pop] initiated by the app's back button.
- [ModalRoute], which provides a `scopedWillPopCallback` that can be used to define the route's `willPop` method.

### of

```dart
NavigatorState of(
  BuildContext context, {
  bool rootNavigator = false,
})
```

The state from the closest instance of this class that encloses the given context.

Typical usage is as follows:

```dart
Navigator.of(context)
  ..pop()
  ..pop()
  ..pushNamed('/settings');
```

If `rootNavigator` is set to true, the state from the furthest instance of this class is given instead. Useful for pushing contents above all subsequent instances of [Navigator].

If there is no [Navigator] in the given `context`, this function will throw a [FlutterError] in debug mode, and an exception in release mode.

This method can be expensive (it walks the element tree).

### pop

```dart
void pop(BuildContext context, [T? result])
```

Pop the top-most route off the navigator that most tightly encloses the given context.

{@template flutter.widgets.navigator.pop}
The current route's [Route.didPop] method is called first. If that method returns false, then the route remains in the [Navigator]'s history (the route is expected to have popped some internal state; see e.g. [LocalHistoryRoute]). Otherwise, the rest of this description applies.

If non-null, `result` will be used as the result of the route that is popped; the future that had been returned from pushing the popped route will complete with `result`. Routes such as dialogs or popup menus typically use this mechanism to return the value selected by the user to the widget that created their route. The type of `result`, if provided, must match the type argument of the class of the popped route (`T`).

The popped route and the route below it are notified (see [Route.didPop], [Route.didComplete], and [Route.didPopNext]). If the [Navigator] has any [Navigator.observers], they will be notified as well (see [NavigatorObserver.didPop]).

The `T` type argument is the type of the return value of the popped route.

The type of `result`, if provided, must match the type argument of the class of the popped route (`T`).
{@endtemplate}

{@tool snippet}

Typical usage for closing a route is as follows:

```dart
void _close() {
  Navigator.pop(context);
}
```
{@end-tool}

A dialog box might be closed with a result:

```dart
void _accept() {
  Navigator.pop(context, true); // dialog returns true
}
```

### popAndPushNamed

```dart
Future<T?> popAndPushNamed(
  BuildContext context,
  String routeName, {
  TO? result,
  Object? arguments,
})
```

Pop the current route off the navigator that most tightly encloses the given context and push a named route in its place.

{@template flutter.widgets.navigator.popAndPushNamed}
The popping of the previous route is handled as per [pop].

The new route's name will be passed to the [Navigator.onGenerateRoute] callback. The returned route will be pushed into the navigator.

The new route, the old route, and the route below the old route (if any) are all notified (see [Route.didPop], [Route.didComplete], [Route.didPopNext], [Route.didPush], and [Route.didChangeNext]). If the [Navigator] has any [Navigator.observers], they will be notified as well (see [NavigatorObserver.didPop] and [NavigatorObserver.didPush]). The animations for the pop and the push are performed simultaneously, so the route below may be briefly visible even if both the old route and the new route are opaque (see [TransitionRoute.opaque]).

Ongoing gestures within the current route are canceled when a new route is pushed.

The `T` type argument is the type of the return value of the new route, and `TO` is the return value type of the old route.

To use [popAndPushNamed], a [Navigator.onGenerateRoute] callback must be provided.
{@endtemplate}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@macro flutter.widgets.Navigator.pushNamed}

{@tool snippet}

Typical usage is as follows:

```dart
void _selectAccessibility() {
  Navigator.popAndPushNamed(context, '/settings/accessibility');
}
```
{@end-tool}

See also:

- [restorablePopAndPushNamed], which pushes a new route that can be restored during state restoration.

### popUntil

```dart
void popUntil(BuildContext context, RoutePredicate predicate)
```

Calls [pop] repeatedly on the navigator that most tightly encloses the given context until the predicate returns true.

{@template flutter.widgets.navigator.popUntil}
The predicate may be applied to the same route more than once if [Route.willHandlePopInternally] is true.

To pop until a route with a certain name, use the [RoutePredicate] returned from [ModalRoute.withName].

The routes are closed with null as their `return` value.

See [pop] for more details of the semantics of popping a route.
{@endtemplate}

{@tool snippet}

Typical usage is as follows:

```dart
void _logout() {
  Navigator.popUntil(context, ModalRoute.withName('/login'));
}
```
{@end-tool}

### popUntilWithResult

```dart
void popUntilWithResult(
  BuildContext context,
  RoutePredicate predicate,
  T? result,
)
```

Calls [pop] repeatedly on the navigator that most tightly encloses the given context until the predicate returns true, returning the [result] to the last popped route.

The `T` type argument is the type of the return value of the last popped route.

{@macro flutter.widgets.navigator.popUntil}

### push

```dart
Future<T?> push(BuildContext context, Route<T> route)
```

Push the given route onto the navigator that most tightly encloses the given context.

{@template flutter.widgets.navigator.push}
The new route and the previous route (if any) are notified (see [Route.didPush] and [Route.didChangeNext]). If the [Navigator] has any [Navigator.observers], they will be notified as well (see [NavigatorObserver.didPush]).

Ongoing gestures within the current route are canceled when a new route is pushed.

The `T` type argument is the type of the return value of the route.
{@endtemplate}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@tool snippet}

Typical usage is as follows:

```dart
void _openMyPage() {
  Navigator.push<void>(
    context,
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
  BuildContext context,
  Route<T> newRoute,
  RoutePredicate predicate,
)
```

Push the given route onto the navigator that most tightly encloses the given context, and then remove all the previous routes until the `predicate` returns true.

{@template flutter.widgets.navigator.pushAndRemoveUntil}
The predicate may be applied to the same route more than once if [Route.willHandlePopInternally] is true.

To remove routes until a route with a certain name, use the [RoutePredicate] returned from [ModalRoute.withName].

To remove all the routes below the pushed route, use a [RoutePredicate] that always returns false (e.g. `(Route<dynamic> route) => false`).

The removed routes are removed without being completed, so this method does not take a return value argument.

The newly pushed route and its preceding route are notified for [Route.didPush]. After removal, the new route and its new preceding route, (the route below the bottommost removed route) are notified through [Route.didChangeNext]). If the [Navigator] has any [Navigator.observers], they will be notified as well (see [NavigatorObserver.didPush] and [NavigatorObserver.didRemove]). The removed routes are disposed of and notified, once the new route has finished animating. The futures that had been returned from pushing those routes will complete.

Ongoing gestures within the current route are canceled when a new route is pushed.

The `T` type argument is the type of the return value of the new route.
{@endtemplate}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@tool snippet}

Typical usage is as follows:

```dart
void _finishAccountCreation() {
  Navigator.pushAndRemoveUntil<void>(
    context,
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
Future<T?> pushNamed(
  BuildContext context,
  String routeName, {
  Object? arguments,
})
```

Push a named route onto the navigator that most tightly encloses the given context.

{@template flutter.widgets.navigator.pushNamed}
The route name will be passed to the [Navigator.onGenerateRoute] callback. The returned route will be pushed into the navigator.

The new route and the previous route (if any) are notified (see [Route.didPush] and [Route.didChangeNext]). If the [Navigator] has any [Navigator.observers], they will be notified as well (see [NavigatorObserver.didPush]).

Ongoing gestures within the current route are canceled when a new route is pushed.

The `T` type argument is the type of the return value of the route.

To use [pushNamed], an [Navigator.onGenerateRoute] callback must be provided,
{@endtemplate}

{@template flutter.widgets.navigator.pushNamed.returnValue}
Returns a [Future] that completes to the `result` value passed to [pop] when the pushed route is popped off the navigator.
{@endtemplate}

{@template flutter.widgets.Navigator.pushNamed}
The provided `arguments` are passed to the pushed route via [RouteSettings.arguments]. Any object can be passed as `arguments` (e.g. a [String], [int], or an instance of a custom `MyRouteArguments` class). Often, a [Map] is used to pass key-value pairs.

The `arguments` may be used in [Navigator.onGenerateRoute] or [Navigator.onUnknownRoute] to construct the route.
{@endtemplate}

{@tool snippet}

Typical usage is as follows:

```dart
void _didPushButton() {
  Navigator.pushNamed(context, '/settings');
}
```
{@end-tool}

{@tool snippet}

The following example shows how to pass additional `arguments` to the route:

```dart
void _showBerlinWeather() {
  Navigator.pushNamed(
    context,
    '/weather',
    arguments: <String, String>{
      'city': 'Berlin',
      'country': 'Germany',
    },
  );
}
```
{@end-tool}

{@tool snippet}

The following example shows how to pass a custom Object to the route:

```dart
class WeatherRouteArguments {
  WeatherRouteArguments({ required this.city, required this.country });
  final String city;
  final String country;

  bool get isGermanCapital {
    return country == 'Germany' && city == 'Berlin';
  }
}

void _showWeather() {
  Navigator.pushNamed(
    context,
    '/weather',
    arguments: WeatherRouteArguments(city: 'Berlin', country: 'Germany'),
  );
}
```
{@end-tool}

See also:

- [restorablePushNamed], which pushes a route that can be restored during state restoration.

### pushNamedAndRemoveUntil

```dart
Future<T?> pushNamedAndRemoveUntil(
  BuildContext context,
  String newRouteName,
  RoutePredicate predicate, {
  Object? arguments,
})
```

Push the route with the given name onto the navigator that most tightly encloses the given context, and then remove all the previous routes until the `predicate` returns true.

{@template flutter.widgets.navigator.pushNamedAndRemoveUntil}
The predicate may be applied to the same route more than once if [Route.willHandlePopInternally] is true.

To remove routes until a route with a certain name, use the [RoutePredicate] returned from [ModalRoute.withName].

To remove all the routes below the pushed route, use a [RoutePredicate] that always returns false (e.g. `(Route<dynamic> route) => false`).

The removed routes are removed without being completed, so this method does not take a return value argument.

The new route's name (`routeName`) will be passed to the [Navigator.onGenerateRoute] callback. The returned route will be pushed into the navigator.

The new route and the route below the bottommost removed route (which becomes the route below the new route) are notified (see [Route.didPush] and [Route.didChangeNext]). If the [Navigator] has any [Navigator.observers], they will be notified as well (see [NavigatorObserver.didPush] and [NavigatorObserver.didRemove]). The removed routes are disposed, once the new route has finished animating, and the futures that had been returned from pushing those routes will complete.

Ongoing gestures within the current route are canceled when a new route is pushed.

The `T` type argument is the type of the return value of the new route.

To use [pushNamedAndRemoveUntil], an [Navigator.onGenerateRoute] callback must be provided.
{@endtemplate}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@macro flutter.widgets.Navigator.pushNamed}

{@tool snippet}

Typical usage is as follows:

```dart
void _resetToCalendar() {
  Navigator.pushNamedAndRemoveUntil(context, '/calendar', ModalRoute.withName('/'));
}
```
{@end-tool}

See also:

- [restorablePushNamedAndRemoveUntil], which pushes a new route that can be restored during state restoration.

### pushReplacement

```dart
Future<T?> pushReplacement(
  BuildContext context,
  Route<T> newRoute, {
  TO? result,
})
```

Replace the current route of the navigator that most tightly encloses the given context by pushing the given route and then disposing the previous route once the new route has finished animating in.

{@template flutter.widgets.navigator.pushReplacement}
If non-null, `result` will be used as the result of the route that is removed; the future that had been returned from pushing that old route will complete with `result`. Routes such as dialogs or popup menus typically use this mechanism to return the value selected by the user to the widget that created their route. The type of `result`, if provided, must match the type argument of the class of the old route (`TO`).

The new route and the route below the removed route are notified (see [Route.didPush] and [Route.didChangeNext]). If the [Navigator] has any [Navigator.observers], they will be notified as well (see [NavigatorObserver.didReplace]). The removed route is notified once the new route has finished animating (see [Route.didComplete]).

Ongoing gestures within the current route are canceled when a new route is pushed.

The `T` type argument is the type of the return value of the new route, and `TO` is the type of the return value of the old route.
{@endtemplate}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@tool snippet}

Typical usage is as follows:

```dart
void _completeLogin() {
  Navigator.pushReplacement<void, void>(
    context,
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
  BuildContext context,
  String routeName, {
  TO? result,
  Object? arguments,
})
```

Replace the current route of the navigator that most tightly encloses the given context by pushing the route named [routeName] and then disposing the previous route once the new route has finished animating in.

{@template flutter.widgets.navigator.pushReplacementNamed}
If non-null, `result` will be used as the result of the route that is removed; the future that had been returned from pushing that old route will complete with `result`. Routes such as dialogs or popup menus typically use this mechanism to return the value selected by the user to the widget that created their route. The type of `result`, if provided, must match the type argument of the class of the old route (`TO`).

The route name will be passed to the [Navigator.onGenerateRoute] callback. The returned route will be pushed into the navigator.

The new route and the route below the removed route are notified (see [Route.didPush] and [Route.didChangeNext]). If the [Navigator] has any [Navigator.observers], they will be notified as well (see [NavigatorObserver.didReplace]). The removed route is notified once the new route has finished animating (see [Route.didComplete]). The removed route's exit animation is not run (see [popAndPushNamed] for a variant that animates the removed route).

Ongoing gestures within the current route are canceled when a new route is pushed.

The `T` type argument is the type of the return value of the new route, and `TO` is the type of the return value of the old route.

To use [pushReplacementNamed], a [Navigator.onGenerateRoute] callback must be provided.
{@endtemplate}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@macro flutter.widgets.Navigator.pushNamed}

{@tool snippet}

Typical usage is as follows:

```dart
void _switchToBrightness() {
  Navigator.pushReplacementNamed(context, '/settings/brightness');
}
```
{@end-tool}

See also:

- [restorablePushReplacementNamed], which pushes a replacement route that can be restored during state restoration.

### removeRoute

```dart
void removeRoute(BuildContext context, Route<T> route, [T? result])
```

Immediately remove `route` from the navigator that most tightly encloses the given context, and [Route.dispose] it.

{@template flutter.widgets.navigator.removeRoute}
No animations are run as a result of this method call.

The routes below and above the removed route are notified (see [Route.didChangeNext] and [Route.didChangePrevious]). If the [Navigator] has any [Navigator.observers], they will be notified as well (see [NavigatorObserver.didRemove]). The removed route is disposed with its future completed.

The given `route` must be in the history; this method will throw an exception if it is not.

If non-null, `result` will be used as the result of the route that is removed; the future that had been returned from pushing the removed route will complete with `result`. If provided, must match the type argument of the class of the popped route (`T`).

The `T` type argument is the type of the return value of the popped route.

The type of `result`, if provided, must match the type argument of the class of the removed route (`T`).

Ongoing gestures within the current route are canceled.
{@endtemplate}

This method is used, for example, to instantly dismiss dropdown menus that are up when the screen's orientation changes.

### removeRouteBelow

```dart
void removeRouteBelow(
  BuildContext context,
  Route<T> anchorRoute, [
  T? result,
])
```

Immediately remove a route from the navigator that most tightly encloses the given context, and [Route.dispose] it. The route to be removed is the one below the given `anchorRoute`.

{@template flutter.widgets.navigator.removeRouteBelow}
No animations are run as a result of this method call.

The routes below and above the removed route are notified (see [Route.didChangeNext] and [Route.didChangePrevious]). If the [Navigator] has any [Navigator.observers], they will be notified as well (see [NavigatorObserver.didRemove]). The removed route is disposed with its future completed.

The given `anchorRoute` must be in the history and must have a route below it; this method will throw an exception if it is not or does not.

If non-null, `result` will be used as the result of the route that is removed; the future that had been returned from pushing the removed route will complete with `result`. If provided, must match the type argument of the class of the popped route (`T`).

The `T` type argument is the type of the return value of the popped route.

The type of `result`, if provided, must match the type argument of the class of the removed route (`T`).

Ongoing gestures within the current route are canceled.
{@endtemplate}

### replace

```dart
void replace(
  BuildContext context, {
  required Route<dynamic> oldRoute,
  required Route<T> newRoute,
})
```

Replaces a route on the navigator that most tightly encloses the given context with a new route.

{@template flutter.widgets.navigator.replace}
The old route must not be currently visible, as this method skips the animations and therefore the removal would be jarring if it was visible. To replace the top-most route, consider [pushReplacement] instead, which _does_ animate the new route, and delays removing the old route until the new route has finished animating.

The removed route is removed and completed with a `null` value.

The new route, the route below the new route (if any), and the route above the new route, are all notified (see [Route.didReplace], [Route.didChangeNext], and [Route.didChangePrevious]). If the [Navigator] has any [Navigator.observers], they will be notified as well (see [NavigatorObserver.didReplace]). The removed route is disposed with its future completed.

This can be useful in combination with [removeRouteBelow] when building a non-linear user experience.

The `T` type argument is the type of the return value of the new route.
{@endtemplate}

See also:

- [replaceRouteBelow], which is the same but identifies the route to be removed by reference to the route above it, rather than directly.
- [restorableReplace], which adds a replacement route that can be restored during state restoration.

### replaceRouteBelow

```dart
void replaceRouteBelow(
  BuildContext context, {
  required Route<dynamic> anchorRoute,
  required Route<T> newRoute,
})
```

Replaces a route on the navigator that most tightly encloses the given context with a new route. The route to be replaced is the one below the given `anchorRoute`.

{@template flutter.widgets.navigator.replaceRouteBelow}
The old route must not be current visible, as this method skips the animations and therefore the removal would be jarring if it was visible. To replace the top-most route, consider [pushReplacement] instead, which _does_ animate the new route, and delays removing the old route until the new route has finished animating.

The removed route is removed and completed with a `null` value.

The new route, the route below the new route (if any), and the route above the new route, are all notified (see [Route.didReplace], [Route.didChangeNext], and [Route.didChangePrevious]). If the [Navigator] has any [Navigator.observers], they will be notified as well (see [NavigatorObserver.didReplace]). The removed route is disposed with its future completed.

The `T` type argument is the type of the return value of the new route.
{@endtemplate}

See also:

- [replace], which is the same but identifies the route to be removed directly.
- [restorableReplaceRouteBelow], which adds a replacement route that can be restored during state restoration.

### restorablePopAndPushNamed

```dart
String restorablePopAndPushNamed(
  BuildContext context,
  String routeName, {
  TO? result,
  Object? arguments,
})
```

Pop the current route off the navigator that most tightly encloses the given context and push a named route in its place.

{@template flutter.widgets.navigator.restorablePopAndPushNamed}
Unlike [Route]s pushed via [popAndPushNamed], [Route]s pushed with this method are restored during state restoration according to the rules outlined in the "State Restoration" section of [Navigator].
{@endtemplate}

{@macro flutter.widgets.navigator.popAndPushNamed}

{@macro flutter.widgets.Navigator.restorablePushNamed.arguments}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool snippet}

Typical usage is as follows:

```dart
void _selectNetwork() {
  Navigator.restorablePopAndPushNamed(context, '/settings/network');
}
```
{@end-tool}

### restorablePush

```dart
String restorablePush(
  BuildContext context,
  RestorableRouteBuilder<T> routeBuilder, {
  Object? arguments,
})
```

Push a new route onto the navigator that most tightly encloses the given context.

{@template flutter.widgets.navigator.restorablePush}
Unlike [Route]s pushed via [push], [Route]s pushed with this method are restored during state restoration according to the rules outlined in the "State Restoration" section of [Navigator].
{@endtemplate}

{@macro flutter.widgets.navigator.push}

{@template flutter.widgets.Navigator.restorablePush}
The method takes a [RestorableRouteBuilder] as argument, which must be a _static_ function annotated with `@pragma('vm:entry-point')`. It must instantiate and return a new [Route] object that will be added to the navigator. The provided `arguments` object is passed to the `routeBuilder`. The navigator calls the static `routeBuilder` function again during state restoration to re-create the route object.

Any object that is serializable via the [StandardMessageCodec] can be passed as `arguments`. Often, a Map is used to pass key-value pairs.
{@endtemplate}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool dartpad}
Typical usage is as follows:

** See code in examples/api/lib/widgets/navigator/navigator.restorable_push.0.dart **
{@end-tool}

### restorablePushAndRemoveUntil

```dart
String restorablePushAndRemoveUntil(
  BuildContext context,
  RestorableRouteBuilder<T> newRouteBuilder,
  RoutePredicate predicate, {
  Object? arguments,
})
```

Push a new route onto the navigator that most tightly encloses the given context, and then remove all the previous routes until the `predicate` returns true.

{@template flutter.widgets.navigator.restorablePushAndRemoveUntil}
Unlike [Route]s pushed via [pushAndRemoveUntil], [Route]s pushed with this method are restored during state restoration according to the rules outlined in the "State Restoration" section of [Navigator].
{@endtemplate}

{@macro flutter.widgets.navigator.pushAndRemoveUntil}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool dartpad}
Typical usage is as follows:

** See code in examples/api/lib/widgets/navigator/navigator.restorable_push_and_remove_until.0.dart **
{@end-tool}

### restorablePushNamed

```dart
String restorablePushNamed(
  BuildContext context,
  String routeName, {
  Object? arguments,
})
```

Push a named route onto the navigator that most tightly encloses the given context.

{@template flutter.widgets.navigator.restorablePushNamed}
Unlike [Route]s pushed via [pushNamed], [Route]s pushed with this method are restored during state restoration according to the rules outlined in the "State Restoration" section of [Navigator].
{@endtemplate}

{@macro flutter.widgets.navigator.pushNamed}

{@template flutter.widgets.Navigator.restorablePushNamed.arguments}
The provided `arguments` are passed to the pushed route via [RouteSettings.arguments]. Any object that is serializable via the [StandardMessageCodec] can be passed as `arguments`. Often, a Map is used to pass key-value pairs.

The arguments may be used in [Navigator.onGenerateRoute] or [Navigator.onUnknownRoute] to construct the route.
{@endtemplate}

{@template flutter.widgets.Navigator.restorablePushNamed.returnValue}
The method returns an opaque ID for the pushed route that can be used by the [RestorableRouteFuture] to gain access to the actual [Route] object added to the navigator and its return value. You can ignore the return value of this method, if you do not care about the route object or the route's return value.
{@endtemplate}

{@tool snippet}

Typical usage is as follows:

```dart
void _showParisWeather() {
  Navigator.restorablePushNamed(
    context,
    '/weather',
    arguments: <String, String>{
      'city': 'Paris',
      'country': 'France',
    },
  );
}
```
{@end-tool}

### restorablePushNamedAndRemoveUntil

```dart
String restorablePushNamedAndRemoveUntil(
  BuildContext context,
  String newRouteName,
  RoutePredicate predicate, {
  Object? arguments,
})
```

Push the route with the given name onto the navigator that most tightly encloses the given context, and then remove all the previous routes until the `predicate` returns true.

{@template flutter.widgets.navigator.restorablePushNamedAndRemoveUntil}
Unlike [Route]s pushed via [pushNamedAndRemoveUntil], [Route]s pushed with this method are restored during state restoration according to the rules outlined in the "State Restoration" section of [Navigator].
{@endtemplate}

{@macro flutter.widgets.navigator.pushNamedAndRemoveUntil}

{@macro flutter.widgets.Navigator.restorablePushNamed.arguments}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool snippet}

Typical usage is as follows:

```dart
void _resetToOverview() {
  Navigator.restorablePushNamedAndRemoveUntil(context, '/overview', ModalRoute.withName('/'));
}
```
{@end-tool}

### restorablePushReplacement

```dart
String restorablePushReplacement(
  BuildContext context,
  RestorableRouteBuilder<T> routeBuilder, {
  TO? result,
  Object? arguments,
})
```

Replace the current route of the navigator that most tightly encloses the given context by pushing a new route and then disposing the previous route once the new route has finished animating in.

{@template flutter.widgets.navigator.restorablePushReplacement}
Unlike [Route]s pushed via [pushReplacement], [Route]s pushed with this method are restored during state restoration according to the rules outlined in the "State Restoration" section of [Navigator].
{@endtemplate}

{@macro flutter.widgets.navigator.pushReplacement}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool dartpad}
Typical usage is as follows:

** See code in examples/api/lib/widgets/navigator/navigator.restorable_push_replacement.0.dart **
{@end-tool}

### restorablePushReplacementNamed

```dart
String restorablePushReplacementNamed(
  BuildContext context,
  String routeName, {
  TO? result,
  Object? arguments,
})
```

Replace the current route of the navigator that most tightly encloses the given context by pushing the route named [routeName] and then disposing the previous route once the new route has finished animating in.

{@template flutter.widgets.navigator.restorablePushReplacementNamed}
Unlike [Route]s pushed via [pushReplacementNamed], [Route]s pushed with this method are restored during state restoration according to the rules outlined in the "State Restoration" section of [Navigator].
{@endtemplate}

{@macro flutter.widgets.navigator.pushReplacementNamed}

{@macro flutter.widgets.Navigator.restorablePushNamed.arguments}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool snippet}

Typical usage is as follows:

```dart
void _switchToAudioVolume() {
  Navigator.restorablePushReplacementNamed(context, '/settings/volume');
}
```
{@end-tool}

### restorableReplace

```dart
String restorableReplace(
  BuildContext context, {
  required Route<dynamic> oldRoute,
  required RestorableRouteBuilder<T> newRouteBuilder,
  Object? arguments,
})
```

Replaces a route on the navigator that most tightly encloses the given context with a new route.

{@template flutter.widgets.navigator.restorableReplace}
Unlike [Route]s added via [replace], [Route]s added with this method are restored during state restoration according to the rules outlined in the "State Restoration" section of [Navigator].
{@endtemplate}

{@macro flutter.widgets.navigator.replace}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

### restorableReplaceRouteBelow

```dart
String restorableReplaceRouteBelow(
  BuildContext context, {
  required Route<dynamic> anchorRoute,
  required RestorableRouteBuilder<T> newRouteBuilder,
  Object? arguments,
})
```

Replaces a route on the navigator that most tightly encloses the given context with a new route. The route to be replaced is the one below the given `anchorRoute`.

{@template flutter.widgets.navigator.restorableReplaceRouteBelow}
Unlike [Route]s added via [restorableReplaceRouteBelow], [Route]s added with this method are restored during state restoration according to the rules outlined in the "State Restoration" section of [Navigator].
{@endtemplate}

{@macro flutter.widgets.navigator.replaceRouteBelow}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

## 实例属性

### clipBehavior
{@macro flutter.material.Material.clipBehavior}

In cases where clipping is not desired, consider setting this property to [Clip.none].

Defaults to [Clip.hardEdge].

### initialRoute
The name of the first route to show.

Defaults to [Navigator.defaultRouteName].

The value is interpreted according to [onGenerateInitialRoutes], which defaults to [defaultGenerateInitialRoutes].

Changing the [initialRoute] will have no effect, as it only controls the _initial_ route. To change the route while the application is running, use the static functions on this class, such as [push] or [replace].

### observers
A list of observers for this navigator.

### onDidRemovePage
Called when the [Route] associated with the given [Page] has been removed from the Navigator.

This can happen when the route is removed or completed through [Navigator.pop], [Navigator.pushReplacement], or its friends.

This callback is responsible for removing the given page from the list of [pages].

The [Navigator] widget should be rebuilt with a [pages] list that does not contain the given page [Page]. The next time the [pages] list is updated, if the given [Page] is still present, it will be interpreted as a new page to display.

### onGenerateInitialRoutes
Called when the widget is created to generate the initial list of [Route] objects if [initialRoute] is not null.

Defaults to [defaultGenerateInitialRoutes].

The [NavigatorState] and [initialRoute] will be passed to the callback. The callback must return a list of [Route] objects with which the history will be primed.

When parsing the initialRoute, if there's any chance that it may contain complex characters, it's best to use the [characters](https://pub.dev/packages/characters) API. This will ensure that extended grapheme clusters and surrogate pairs are treated as single characters by the code, the same way that they appear to the user. For example, the string "👨‍👩‍👦" appears to the user as a single character and `string.characters.length` intuitively returns 1. On the other hand, `string.length` returns 8, and `string.runes.length` returns 5!

### onGenerateRoute
Called to generate a route for a given [RouteSettings].

### onPopPage
This is deprecated and replaced by [onDidRemovePage].

Called when [pop] is invoked but the current [Route] corresponds to a [Page] found in the [pages] list.

The `result` argument is the value with which the route is to complete (e.g. the value returned from a dialog).

This callback is responsible for calling [Route.didPop] and returning whether this pop is successful.

The [Navigator] widget should be rebuilt with a [pages] list that does not contain the [Page] for the given [Route]. The next time the [pages] list is updated, if the [Page] corresponding to this [Route] is still present, it will be interpreted as a new route to display.

### onUnknownRoute
Called when [onGenerateRoute] fails to generate a route.

This callback is typically used for error handling. For example, this callback might always generate a "not found" page that describes the route that wasn't found.

Unknown routes can arise either from errors in the app or from external requests to push routes, such as from Android intents.

### pages
The list of pages with which to populate the history.

Pages are turned into routes using [Page.createRoute] in a manner analogous to how [Widget]s are turned into [Element]s (and [State]s or [RenderObject]s) using [Widget.createElement] (and [StatefulWidget.createState] or [RenderObjectWidget.createRenderObject]).

When this list is updated, the new list is compared to the previous list and the set of routes is updated accordingly.

Some [Route]s do not correspond to [Page] objects, namely, those that are added to the history using the [Navigator] API ([push] and friends). A [Route] that does not correspond to a [Page] object is called a pageless route and is tied to the [Route] that _does_ correspond to a [Page] object that is below it in the history.

Pages that are added or removed may be animated as controlled by the [transitionDelegate]. If a page is removed that had other pageless routes pushed on top of it using [push] and friends, those pageless routes are also removed with or without animation as determined by the [transitionDelegate].

To use this API, an [onPopPage] callback must also be provided to properly clean up this list if a page has been popped.

If [initialRoute] is non-null when the widget is first created, then [onGenerateInitialRoutes] is used to generate routes that are above those corresponding to [pages] in the initial history.

### reportsRouteUpdateToEngine
Whether this navigator should report route update message back to the engine when the top-most route changes.

If the property is set to true, this navigator automatically sends the route update message to the engine when it detects top-most route changes. The messages are used by the web engine to update the browser URL bar.

If the property is set to true when the [Navigator] is first created, single-entry history mode is requested using [SystemNavigator.selectSingleEntryHistory]. This means this property should not be used at the same time as [PlatformRouteInformationProvider] is used with a [Router] (including when used with [MaterialApp.router], for example).

If there are multiple navigators in the widget tree, at most one of them can set this property to true (typically, the top-most one created from the [WidgetsApp]). Otherwise, the web engine may receive multiple route update messages from different navigators and fail to update the URL bar.

Defaults to false.

### requestFocus
Whether or not the navigator and it's new topmost route should request focus when the new route is pushed onto the navigator.

If [Route.requestFocus] is set on the topmost route, that will take precedence over this value.

Defaults to true.

### restorationScopeId
Restoration ID to save and restore the state of the navigator, including its history.

{@template flutter.widgets.navigator.restorationScopeId}
If a restoration ID is provided, the navigator will persist its internal state (including the route history as well as the restorable state of the routes) and restore it during state restoration.

If no restoration ID is provided, the route history stack will not be restored and state restoration is disabled for the individual routes as well.

The state is persisted in a [RestorationBucket] claimed from the surrounding [RestorationScope] using the provided restoration ID. Within that bucket, the [Navigator] also creates a new [RestorationScope] for its children (the [Route]s).

See also:

- [RestorationManager], which explains how state restoration works in Flutter.
- [RestorationMixin], which contains a runnable code sample showcasing state restoration in Flutter.
- [Navigator], which explains under the heading "state restoration" how and under what conditions the navigator restores its state.
- [Navigator.restorablePush], which includes an example showcasing how to push a restorable route onto the navigator.
{@endtemplate}

### routeDirectionalTraversalEdgeBehavior
Controls the directional transfer of focus beyond the first and the last items of a focus scope that defines focus traversal of widgets within a route.

{@macro flutter.widgets.navigator.routeTraversalEdgeBehavior}

### routeTraversalEdgeBehavior
Controls the transfer of focus beyond the first and the last items of a focus scope that defines focus traversal of widgets within a route.

{@template flutter.widgets.navigator.routeTraversalEdgeBehavior}
The focus inside routes installed in the top of the app affects how the app behaves with respect to the platform content surrounding it. For example, on the web, an app is at a minimum surrounded by browser UI, such as the address bar, browser tabs, and more. The user should be able to reach browser UI using normal focus shortcuts. Similarly, if the app is embedded within an `<iframe>` or inside a custom element, it should be able to participate in the overall focus traversal, including elements not rendered by Flutter.
{@endtemplate}

### transitionDelegate
The delegate used for deciding how routes transition in or off the screen during the [pages] updates.

Defaults to [DefaultTransitionDelegate].

