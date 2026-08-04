---
title: WidgetsBindingObserver
slug: WidgetsBindingObserver-class
---

Interface for classes that register with the Widgets layer binding.

This can be used by any class, not just widgets. It provides an interface which is used by [WidgetsBinding.addObserver] and [WidgetsBinding.removeObserver] to notify objects of changes in the environment, such as changes to the device metrics or accessibility settings. It is used to implement features such as [MediaQuery].

This class can be extended directly, or mixed in, to get default behaviors for all of the handlers. Alternatively it can be used with the `implements` keyword, in which case all the handlers must be implemented (and the analyzer will list those that have been omitted).

To start receiving notifications, call `WidgetsBinding.instance.addObserver` with a reference to the object implementing the [WidgetsBindingObserver] interface. To avoid memory leaks, call `WidgetsBinding.instance.removeObserver` to unregister the object when it reaches the end of its lifecycle.

{@tool dartpad}
This sample shows how to implement parts of the [State] and [WidgetsBindingObserver] protocols necessary to react to application lifecycle messages. See [didChangeAppLifecycleState].

To respond to other notifications, replace the [didChangeAppLifecycleState] method in this example with other methods from this class.

** See code in examples/api/lib/widgets/binding/widget_binding_observer.0.dart **
{@end-tool}

## 实例方法

### didChangeAccessibilityFeatures

```dart
void didChangeAccessibilityFeatures()
```

Called when the system changes the set of currently active accessibility features.

This method exposes notifications from [dart:ui.PlatformDispatcher.onAccessibilityFeaturesChanged].

### didChangeAppLifecycleState

```dart
void didChangeAppLifecycleState(AppLifecycleState state)
```

Called when the system puts the app in the background or returns the app to the foreground.

An example of implementing this method is provided in the class-level documentation for the [WidgetsBindingObserver] class.

This method exposes notifications from [SystemChannels.lifecycle].

See also:

- [AppLifecycleListener], an alternative API for responding to application lifecycle changes.

### didChangeLocales

```dart
void didChangeLocales(List<Locale>? locales)
```

Called when the system tells the app that the user's locale has changed. For example, if the user changes the system language settings.

This method exposes notifications from [dart:ui.PlatformDispatcher.onLocaleChanged].

### didChangeMetrics

```dart
void didChangeMetrics()
```

Called when the application's dimensions change. For example, when a phone is rotated.

This method exposes notifications from [dart:ui.PlatformDispatcher.onMetricsChanged].

{@tool snippet}

This [StatefulWidget] implements the parts of the [State] and [WidgetsBindingObserver] protocols necessary to react when the device is rotated (or otherwise changes dimensions).

```dart
class MetricsReactor extends StatefulWidget {
  const MetricsReactor({ super.key });

  @override
  State<MetricsReactor> createState() => _MetricsReactorState();
}

class _MetricsReactorState extends State<MetricsReactor> with WidgetsBindingObserver {
  late Size _lastSize;

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
  }

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    // [View.of] exposes the view from `WidgetsBinding.instance.platformDispatcher.views`
    // into which this widget is drawn.
    _lastSize = View.of(context).physicalSize;
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this);
    super.dispose();
  }

  @override
  void didChangeMetrics() {
    setState(() { _lastSize = View.of(context).physicalSize; });
  }

  @override
  Widget build(BuildContext context) {
    return Text('Current size: $_lastSize');
  }
}
```
{@end-tool}

In general, this is unnecessary as the layout system takes care of automatically recomputing the application geometry when the application size changes.

See also:

- [MediaQuery.sizeOf], which provides a similar service with less boilerplate.

### didChangePlatformBrightness

```dart
void didChangePlatformBrightness()
```

Called when the platform brightness changes.

This method exposes notifications from [dart:ui.PlatformDispatcher.onPlatformBrightnessChanged].

See also:

- [MediaQuery.platformBrightnessOf], which provides a similar service with less boilerplate.

### didChangeTextScaleFactor

```dart
void didChangeTextScaleFactor()
```

Called when the platform's text scale factor changes.

This typically happens as the result of the user changing system preferences, and it should affect all of the text sizes in the application.

This method exposes notifications from [dart:ui.PlatformDispatcher.onTextScaleFactorChanged].

{@tool snippet}

```dart
class TextScaleFactorReactor extends StatefulWidget {
  const TextScaleFactorReactor({super.key});

  @override
  State<TextScaleFactorReactor> createState() => _TextScaleFactorReactorState();
}

class _TextScaleFactorReactorState extends State<TextScaleFactorReactor>
    with WidgetsBindingObserver {
  double _lastTextScaleFactor =
      WidgetsBinding.instance.platformDispatcher.textScaleFactor;

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this);
    super.dispose();
  }

  @override
  void didChangeTextScaleFactor() {
    setState(() {
      _lastTextScaleFactor =
          WidgetsBinding.instance.platformDispatcher.textScaleFactor;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Text('Current scale factor: $_lastTextScaleFactor');
  }
}
```
{@end-tool}

See also:

- [MediaQuery.textScaleFactorOf], which provides a similar service with less boilerplate.

### didChangeViewFocus

```dart
void didChangeViewFocus(ViewFocusEvent event)
```

Called whenever the [PlatformDispatcher] receives a notification that the focus state on a view has changed.

The [event] contains the view ID for the view that changed its focus state.

The view ID of the [FlutterView] in which a particular [BuildContext] resides can be retrieved with `View.of(context).viewId`, so that it may be compared with the view ID in the `event` to see if the event pertains to the given context.

### didHaveMemoryPressure

```dart
void didHaveMemoryPressure()
```

Called when the system is running low on memory.

This method exposes the `memoryPressure` notification from [SystemChannels.system].

### didPopRoute

```dart
Future<bool> didPopRoute()
```

Called when the system tells the app to pop the current route, such as after a system back button press or back gesture.

Observers are notified in registration order until one returns true. If none return true, the application quits.

Observers are expected to return true if they were able to handle the notification, for example by closing an active dialog box, and false otherwise. The [WidgetsApp] widget uses this mechanism to notify the [Navigator] widget that it should pop its current route if possible.

This method exposes the `popRoute` notification from [SystemChannels.navigation].

{@macro flutter.widgets.AndroidPredictiveBack}

### didPushRoute

```dart
Future<bool> didPushRoute(String route)
```

Called when the host tells the application to push a new route onto the navigator.

Observers are expected to return true if they were able to handle the notification. Observers are notified in registration order until one returns true.

This method exposes the `pushRoute` notification from [SystemChannels.navigation].

### didPushRouteInformation

```dart
Future<bool> didPushRouteInformation(
  RouteInformation routeInformation,
)
```

Called when the host tells the application to push a new [RouteInformation] and a restoration state onto the router.

Observers are expected to return true if they were able to handle the notification. Observers are notified in registration order until one returns true.

This method exposes the `pushRouteInformation` notification from [SystemChannels.navigation].

The default implementation is to call the [didPushRoute] directly with the string constructed from [RouteInformation.uri]'s path and query parameters.

### didRequestAppExit

```dart
Future<AppExitResponse> didRequestAppExit()
```

Called when a request is received from the system to exit the application.

If any observer responds with [AppExitResponse.cancel], it will cancel the exit. All observers will be asked before exiting.

{@macro flutter.services.binding.ServicesBinding.requestAppExit}

See also:

- [ServicesBinding.exitApplication] for a function to call that will request that the application exits.

### handleCancelBackGesture

```dart
void handleCancelBackGesture()
```

Called when a predictive back gesture is canceled, indicating that no navigation should occur.

The observer which was notified of this gesture's [handleStartBackGesture] is the same observer notified for this.

Currently, this is only used on Android devices that support the predictive back feature.

### handleCommitBackGesture

```dart
void handleCommitBackGesture()
```

Called when a predictive back gesture is finished successfully, indicating that the current route should be popped.

The observer which was notified of this gesture's [handleStartBackGesture] is the same observer notified for this. If there is none, then a navigation pop will result, as in a non-predictive system back gesture.

Currently, this is only used on Android devices that support the predictive back feature.

### handleStartBackGesture

```dart
bool handleStartBackGesture(PredictiveBackEvent backEvent)
```

Called at the start of a predictive back gesture.

Observers are notified in registration order until one returns true or all observers have been notified. If an observer returns true then that observer, and only that observer, will be notified of subsequent events in this same gesture (for example [handleUpdateBackGestureProgress], etc.).

Observers are expected to return true if they were able to handle the notification, for example by starting a predictive back animation, and false otherwise. [PredictiveBackPageTransitionsBuilder] uses this mechanism to listen for predictive back gestures.

If all observers indicate they are not handling this back gesture by returning false, then a navigation pop will result when [handleCommitBackGesture] is called, as in a non-predictive system back gesture.

Currently, this is only used on Android devices that support the predictive back feature.

### handleStatusBarTap

```dart
void handleStatusBarTap()
```

Called when the user taps the status bar on iOS, to scroll a scroll view to the top.

This event should usually only be handled by at most one scroll view, so implementer(s) of this callback must coordinate to determine the most suitable scroll view for handling this event.

This callback is only called on iOS. The default implementation provided by [WidgetsBindingObserver] does nothing.

See also:

- [Scaffold] and [CupertinoPageScaffold] which use this callback to implement iOS scroll-to-top.

### handleUpdateBackGestureProgress

```dart
void handleUpdateBackGestureProgress(PredictiveBackEvent backEvent)
```

Called when a predictive back gesture moves.

The observer which was notified of this gesture's [handleStartBackGesture] is the same observer notified for this.

Currently, this is only used on Android devices that support the predictive back feature.

