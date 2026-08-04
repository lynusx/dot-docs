---
title: PlatformDispatcher
slug: PlatformDispatcher-class
---

Platform event dispatcher singleton.

The most basic interface to the host operating system's interface.

This is the central entry point for platform messages and configuration events from the platform.

It exposes the core scheduler API, the input event callback, the graphics drawing API, and other such core services.

It manages the list of the application's [views] as well as the [configuration] of various platform attributes.

Consider avoiding static references to this singleton through [PlatformDispatcher.instance] and instead prefer using a binding for dependency resolution such as `WidgetsBinding.instance.platformDispatcher`. See [PlatformDispatcher.instance] for more information about why this is preferred.

## 构造函数

### _

```dart
PlatformDispatcher._()
```

Private constructor, since only dart:ui is supposed to create one of these. Use [instance] to access the singleton.

## 静态属性

### instance
no setter
The [PlatformDispatcher] singleton.

Consider avoiding static references to this singleton through [PlatformDispatcher.instance] and instead prefer using a binding for dependency resolution such as `WidgetsBinding.instance.platformDispatcher`.

Static access of this object means that Flutter has few, if any options to fake or mock the given object in tests. Even in cases where Dart offers special language constructs to forcefully shadow such properties, those mechanisms would only be reasonable for tests and they would not be reasonable for a future of Flutter where we legitimately want to select an appropriate implementation at runtime.

The only place that `WidgetsBinding.instance.platformDispatcher` is inappropriate is if access to these APIs is required before the binding is initialized by invoking `runApp()` or `WidgetsFlutterBinding.instance.ensureInitialized()`. In that case, it is necessary (though unfortunate) to use the [PlatformDispatcher.instance] object statically.

## 实例属性

### accessibilityFeatures
no setter
Additional accessibility features that may be enabled by the platform.

### alwaysUse24HourFormat
no setter
The setting indicating whether time should always be shown in the 24-hour format.

This option is used by [showTimePicker].

### brieflyShowPassword
no setter
Whether briefly displaying the characters as you type in obscured text fields is enabled in system settings.

See also:

- [EditableText.obscureText], which when set to true hides the text in the text field.

### defaultRouteName
no setter
The route or path that the embedder requested when the application was launched.

This will be the string "`/`" if no particular route was requested.

## Android

On Android, calling [`FlutterView.setInitialRoute`](/javadoc/io/flutter/view/FlutterView.html#setInitialRoute-java.lang.String-) will set this value. The value must be set sufficiently early, i.e. before the [runApp] call is executed in Dart, for this to have any effect on the framework. The `createFlutterView` method in your `FlutterActivity` subclass is a suitable time to set the value. The application's `AndroidManifest.xml` file must also be updated to have a suitable [`<intent-filter>`](https://developer.android.com/guide/topics/manifest/intent-filter-element.html).

## iOS

On iOS, calling [`FlutterViewController.setInitialRoute`](/ios-embedder/interface_flutter_view_controller.html#a7f269c2da73312f856d42611cc12a33f) will set this value. The value must be set sufficiently early, i.e. before the [runApp] call is executed in Dart, for this to have any effect on the framework. The `application:didFinishLaunchingWithOptions:` method is a suitable time to set this value.

See also:

- [Navigator], a widget that handles routing.
- [SystemChannels.navigation], which handles subsequent navigation requests from the embedder.

### displays
no setter
The current list of displays.

If any of their configurations change, [onMetricsChanged] will be called.

To get the display for a [FlutterView], use [FlutterView.display].

Platforms may limit what information is available to the application with regard to secondary displays and/or displays that do not have an active application window.

Presently, on Android and Web this collection will only contain the display that the current window is on. On iOS, it will only contains the main display on the phone or tablet. On Desktops other than Linux, it will contain only a main display with a valid refresh rate but invalid size and device pixel ratio values.

### engineId
no setter
Opaque engine identifier for the engine running current isolate. Can be used in native code to retrieve the engine instance. The identifier is valid while the isolate is running.

### frameData
no setter
The [FrameData] object for the current frame.

### implicitView
no setter
The [FlutterView] provided by the engine if the platform is unable to create windows, or, for backwards compatibility.

If the platform provides an implicit view, it can be used to bootstrap the framework. This is common for platforms designed for single-view applications like mobile devices with a single display.

Applications and libraries must not rely on this property being set as it may be null depending on the engine's configuration. Instead, consider using [View.of] to lookup the [FlutterView] the current [BuildContext] is drawing into.

While the properties on the referenced [FlutterView] may change, the reference itself is guaranteed to never change over the lifetime of the application: if this property is null at startup, it will remain so throughout the entire lifetime of the application. If it points to a specific [FlutterView], it will continue to point to the same view until the application is shut down (although the engine may replace or remove the underlying backing surface of the view at its discretion).

See also:

- [View.of], for accessing the current view.
- [PlatformDispatcher.views] for a list of all [FlutterView]s provided by the platform.

### initialLifecycleState
no setter
The lifecycle state immediately after dart isolate initialization.

This property will not be updated as the lifecycle changes.

It is used to initialize [SchedulerBinding.lifecycleState] at startup with any buffered lifecycle state events.

### letterSpacingOverride
no setter
The system-suggested amount of additional space (in logical pixels) to add between each letter.

A negative value can be used to bring the letters closer.

This value takes precedence over any text letter spacing specified at the application level. For example, at framework level, in the [TextStyle] for [Text], [SelectableText], and [EditableText] widgets, this value overrides the existing value of [TextStyle.letterSpacing].

Returns null when no override has been set by the system.

If this value changes, [onMetricsChanged] will be called.

### lineHeightScaleFactorOverride
no setter
The system-suggested height of the text, as a multiple of the font size.

This value takes precedence over any text height specified at the application level. For example, at framework level, in the [TextStyle] for [Text], [SelectableText], and [EditableText] widgets, this value overrides the existing value of [TextStyle.height] and [StrutStyle.height].

Returns null when no override has been set by the system.

If this value changes, [onMetricsChanged] will be called.

### locale
no setter
The system-reported default locale of the device.

This establishes the language and formatting conventions that application should, if possible, use to render their user interface.

This is the first locale selected by the user and is the user's primary locale (the locale the device UI is displayed in)

This is equivalent to `locales.first`, except that it will provide an undefined (using the language tag "und") non-null locale if the [locales] list has not been set or is empty.

### locales
no setter
The full system-reported supported locales of the device.

This establishes the language and formatting conventions that application should, if possible, use to render their user interface.

The list is ordered in order of priority, with lower-indexed locales being preferred over higher-indexed ones. The first element is the primary [locale].

The [onLocaleChanged] callback is called whenever this value changes.

See also:

- [WidgetsBindingObserver], for a mechanism at the widgets layer to observe when this value changes.

### nativeSpellCheckServiceDefined
no setter
Whether the spell check service is supported on the current platform.

This option is used by [EditableTextState] to define its [SpellCheckConfiguration] when a default spell check service is requested.

### onAccessibilityFeaturesChanged
no setter
A callback that is invoked when the value of [accessibilityFeatures] changes.

The framework invokes this callback in the same zone in which the callback was set.

### onBeginFrame
no setter
A callback invoked when any view begins a frame.

A callback that is invoked to notify the application that it is an appropriate time to provide a scene using the [SceneBuilder] API and the [FlutterView.render] method.

When possible, this is driven by the hardware VSync signal of the attached screen with the highest VSync rate. This is only called if [PlatformDispatcher.scheduleFrame] has been called since the last time this callback was invoked.

### onDrawFrame
no setter
A callback that is invoked for each frame after [onBeginFrame] has completed and after the microtask queue has been drained.

This can be used to implement a second phase of frame rendering that happens after any deferred work queued by the [onBeginFrame] phase.

### onError
no setter
A callback that is invoked when an unhandled error occurs in the root isolate.

This callback must return `true` if it has handled the error. Otherwise, it must return `false` and a fallback mechanism such as printing to stderr will be used, as configured by the specific platform embedding via `Settings::unhandled_exception_callback`.

The VM or the process may exit or become unresponsive after calling this callback. The callback will not be called for exceptions that cause the VM or process to terminate or become unresponsive before the callback can be invoked.

This callback is not directly invoked by errors in child isolates of the root isolate. Programs that create new isolates must listen for errors on those isolates and forward the errors to the root isolate.

### onFrameDataChanged
no setter
A callback that is invoked when the window updates the [FrameData].

### onHitTest
no setter
A callback invoked when the platform wants to hit test a [FlutterView].

For example, this is used by iOS to determine if a gesture hits a [UIKitView].

### onKeyData
no setter
A callback that is invoked when key data is available.

The framework invokes this callback in the same zone in which the callback was set.

The callback should return true if the key event has been handled by the framework and should not be propagated further.

### onLocaleChanged
no setter
A callback that is invoked whenever [locale] changes value.

The framework invokes this callback in the same zone in which the callback was set.

See also:

- [WidgetsBindingObserver], for a mechanism at the widgets layer to observe when this callback is invoked.

### onMetricsChanged
no setter
A callback that is invoked whenever the [ViewConfiguration] of any of the [views] changes.

For example when the device is rotated or when the application is resized (e.g. when showing applications side-by-side on Android), `onMetricsChanged` is called.

The engine invokes this callback in the same zone in which the callback was set.

The framework registers with this callback and updates the layout appropriately.

See also:

- [WidgetsBindingObserver], for a mechanism at the widgets layer to register for notifications when this is called.
- [MediaQuery.of], a simpler mechanism for the same.

### onPlatformBrightnessChanged
no setter
A callback that is invoked whenever [platformBrightness] changes value.

The framework invokes this callback in the same zone in which the callback was set.

See also:

- [WidgetsBindingObserver], for a mechanism at the widgets layer to observe when this callback is invoked.

### onPlatformConfigurationChanged
no setter
Called when the platform configuration changes.

The engine invokes this callback in the same zone in which the callback was set.

### onPlatformMessage
no setter
Deprecated. Migrate to [ChannelBuffers.setListener] instead.

Called whenever this platform dispatcher receives a message from a platform-specific plugin.

The `name` parameter determines which plugin sent the message. The `data` parameter is the payload and is typically UTF-8 encoded JSON but can be arbitrary data.

Message handlers must call the function given in the `callback` parameter. If the handler does not need to respond, the handler should pass null to the callback.

The framework invokes this callback in the same zone in which the callback was set.

### onPointerDataPacket
no setter
A callback that is invoked when pointer data is available.

The framework invokes this callback in the same zone in which the callback was set.

See also:

- [GestureBinding], the Flutter framework class which manages pointer events.

### onReportTimings
no setter
A callback that is invoked to report the [FrameTiming] of recently rasterized frames.

It's preferred to use [SchedulerBinding.addTimingsCallback] than to use [onReportTimings] directly because [SchedulerBinding.addTimingsCallback] allows multiple callbacks.

This can be used to see if the application has missed frames (through [FrameTiming.buildDuration] and [FrameTiming.rasterDuration]), or high latencies (through [FrameTiming.totalSpan]).

Unlike [Timeline], the timing information here is available in the release mode (additional to the profile and the debug mode). Hence this can be used to monitor the application's performance in the wild.

{@macro dart.ui.TimingsCallback.list}

If this is null, no additional work will be done. If this is not null, Flutter spends less than 0.1ms every 1 second to report the timings (measured on iPhone6S). The 0.1ms is about 0.6% of 16ms (frame budget for 60fps), or 0.01% CPU usage per second.

### onSemanticsActionEvent
no setter
A callback that is invoked whenever the user requests an action to be performed on a semantics node.

This callback is used when the user expresses the action they wish to perform based on the semantics node supplied by updateSemantics.

The framework invokes this callback in the same zone in which the callback was set.

### onSemanticsEnabledChanged
no setter
A callback that is invoked when the value of [semanticsEnabled] changes.

The framework invokes this callback in the same zone in which the callback was set.

### onSystemFontFamilyChanged
no setter
A callback that is invoked whenever [systemFontFamily] changes value.

The framework invokes this callback in the same zone in which the callback was set.

See also:

- [WidgetsBindingObserver], for a mechanism at the widgets layer to observe when this callback is invoked.

### onTextScaleFactorChanged
no setter
A callback that is invoked whenever [textScaleFactor] changes value.

The framework invokes this callback in the same zone in which the callback was set.

See also:

- [WidgetsBindingObserver], for a mechanism at the widgets layer to observe when this callback is invoked.

### onViewFocusChange
no setter
A callback invoked immediately after the focus is transitioned across [FlutterView]s.

When the platform moves the focus from one [FlutterView] to another, this callback is invoked indicating the new view that has focus and the direction in which focus was received. For example, if focus is moved to the [FlutterView] with ID 2 in the forward direction (could be the result of pressing tab) the callback receives a [ViewFocusEvent] with [ViewFocusState.focused] and [ViewFocusDirection.forward].

Typically, receivers of this event respond by moving the focus to the first focusable widget inside the [FlutterView] with ID 2. If a view receives focus in the backward direction (could be the result of pressing shift + tab), typically the last focusable widget inside that view is focused.

The platform may remove focus from a [FlutterView]. For example, on the web, the browser can move focus to another element, or to the browser's built-in UI. On desktop, the operating system can switch to another window (e.g. using Alt + Tab on Windows). In scenarios like these, [onViewFocusChange] will be invoked with [ViewFocusState.unfocused] and [ViewFocusDirection.undefined].

Receivers typically respond to this event by removing all focus indications from the app.

Apps can also programmatically request to move the focus to a desired [FlutterView] by calling [requestViewFocusChange].

The callback is invoked in the same zone in which the callback was set.

See also:

- [requestViewFocusChange] to programmatically instruct the platform to move focus to a different [FlutterView].
- [ViewFocusState] for a list of allowed focus transitions.
- [ViewFocusDirection] for a list of allowed focus directions.
- [ViewFocusEvent], which is the event object provided to the callback.

### paragraphSpacingOverride
no setter
The system-suggested amount of additional space (in logical pixels) to add following each paragraph in text.

This value takes precedence over any text paragraph spacing specified at the application level.

Returns null when no override has been set by the system.

If this value changes, [onMetricsChanged] will be called.

### platformBrightness
no setter
The setting indicating the current brightness mode of the host platform. If the platform has no preference, [platformBrightness] defaults to [Brightness.light].

### semanticsEnabled
no setter
Whether the user has requested that updateSemantics be called when the semantic contents of a view changes.

The [onSemanticsEnabledChanged] callback is called whenever this value changes.

### supportsShowingSystemContextMenu
no setter
Whether showing system context menu is supported on the current platform.

This option is used by [AdaptiveTextSelectionToolbar] to decide whether to show system context menu, or to fallback to the default Flutter context menu.

### systemFontFamily
no setter
The setting indicating the current system font of the host platform.

### textScaleFactor
no setter
The system-reported text scale.

This establishes the text scaling factor to use when rendering text, according to the user's platform preferences.

The [onTextScaleFactorChanged] callback is called whenever this value changes.

See also:

- [WidgetsBindingObserver], for a mechanism at the widgets layer to observe when this value changes.

### views
no setter
The current list of views, including top level platform windows used by the application.

If any of their configurations change, [onMetricsChanged] will be called.

### wordSpacingOverride
no setter
The system-suggested amount of additional space (in logical pixels) to add between each sequence of white-space (i.e. between each word).

A negative value can be used to bring the words closer.

This value takes precedence over any text word spacing specified at the application level. For example, at framework level, in the [TextStyle] for [Text], [SelectableText], and [EditableText] widgets, this value overrides the existing value of [TextStyle.wordSpacing].

Returns null when no override has been set by the system.

If this value changes, [onMetricsChanged] will be called.

## 实例方法

### computePlatformResolvedLocale

```dart
Locale? computePlatformResolvedLocale(List<Locale> supportedLocales)
```

Performs the platform-native locale resolution.

Each platform may return different results.

If the platform fails to resolve a locale, then this will return null.

This method returns synchronously and is a direct call to platform specific APIs without invoking method channels.

### getPersistentIsolateData

```dart
ByteData? getPersistentIsolateData()
```

The embedder can specify data that the isolate can request synchronously on launch. This accessor fetches that data.

This data is persistent for the duration of the Flutter application and is available even after isolate restarts. Because of this lifecycle, the size of this data must be kept to a minimum.

For asynchronous communication between the embedder and isolate, a platform channel may be used.

### registerBackgroundIsolate

```dart
void registerBackgroundIsolate(RootIsolateToken token)
```

Registers the current isolate with the isolate identified with by the [token]. This is required if platform channels are to be used on a background isolate.

### requestDartPerformanceMode

```dart
void requestDartPerformanceMode(DartPerformanceMode mode)
```

Requests the Dart VM to adjusts the GC heuristics based on the requested `performance_mode`.

This operation is a no-op of web. The request to change a performance may be ignored by the engine or not resolve in a predictable way.

See [DartPerformanceMode] for more information on individual performance modes.

### requestViewFocusChange

```dart
void requestViewFocusChange({
  required int viewId,
  required ViewFocusState state,
  required ViewFocusDirection direction,
})
```

Requests a focus change of the [FlutterView] with ID [viewId].

If an app would like to request the engine to move focus, in forward direction, to the [FlutterView] with ID 1 it should call this method with [ViewFocusState.focused] and [ViewFocusDirection.forward].

There is no need to call this method if the view in question already has focus as it won't have any effect.

A call to this method will lead to the engine calling [onViewFocusChange] if the request is successfully fulfilled.

See also:

- [onViewFocusChange], a callback to subscribe to view focus change events.

### scaleFontSize

```dart
double scaleFontSize(double unscaledFontSize)
```

Computes the scaled font size from the given `unscaledFontSize`, according to the user's platform preferences.

Many platforms allow users to scale text globally for better readability. Given the font size the app developer specified in logical pixels, this method converts it to the preferred font size (also in logical pixels) that accounts for platform-wide text scaling. The return value is always non-negative.

The scaled value of the same font size input may change if the user changes the text scaling preference (in system settings for example). The [onTextScaleFactorChanged] callback can be used to monitor such changes.

Instead of directly calling this method, applications should typically use [MediaQuery.textScalerOf] to retrive the scaled font size in a widget tree, so text in the app resizes properly when the text scaling preference changes.

### scheduleFrame

```dart
void scheduleFrame()
```

Requests that, at the next appropriate opportunity, the [onBeginFrame] and [onDrawFrame] callbacks be invoked.

See also:

- [SchedulerBinding], the Flutter framework class which manages the scheduling of frames.
- [scheduleWarmUpFrame], which should only be used to schedule warm up frames.

### scheduleWarmUpFrame

```dart
void scheduleWarmUpFrame({
  required VoidCallback beginFrame,
  required VoidCallback drawFrame,
})
```

Schedule a frame to run as soon as possible, rather than waiting for the engine to request a frame in response to a system "Vsync" signal.

The application can call this method as soon as it starts up so that the first frame (which is likely to be quite expensive) can start a few extra milliseconds earlier. Using it in other situations might lead to unintended results, such as screen tearing. Depending on platforms and situations, the warm up frame might or might not be actually rendered onto the screen.

For more introduction to the warm up frame, see [SchedulerBinding.scheduleWarmUpFrame].

This method uses the provided callbacks as the begin frame callback and the draw frame callback instead of [onBeginFrame] and [onDrawFrame].

See also:

- [SchedulerBinding.scheduleWarmUpFrame], which uses this method, and introduces the warm up frame in more details.
- [scheduleFrame], which schedules the frame at the next appropriate opportunity and should be used to render regular frames.

### sendPlatformMessage

```dart
void sendPlatformMessage(
  String name,
  ByteData? data,
  PlatformMessageResponseCallback? callback,
)
```

Sends a message to a platform-specific plugin.

The `name` parameter determines which plugin receives the message. The `data` parameter contains the message payload and is typically UTF-8 encoded JSON but can be arbitrary data. If the plugin replies to the message, `callback` will be called with the response.

The framework invokes [callback] in the same zone in which this method was called.

### sendPortPlatformMessage

```dart
void sendPortPlatformMessage(
  String name,
  ByteData? data,
  int identifier,
  SendPort port,
)
```

Sends a message to a platform-specific plugin via a [SendPort].

This operates similarly to [sendPlatformMessage] but is used when sending messages from background isolates. The [port] parameter allows Flutter to know which isolate to send the result to. The [name] parameter is the name of the channel communication will happen on. The [data] parameter is the payload of the message. The [identifier] parameter is a unique integer assigned to the message.

### setApplicationLocale

```dart
void setApplicationLocale(Locale locale)
```

Sets the locale for the application in engine.

This is typically called by framework to set the locale based on which locale the Flutter app actually uses.

### setIsolateDebugName

```dart
void setIsolateDebugName(String name)
```

Set the debug name associated with this platform dispatcher's root isolate.

Normally debug names are automatically generated from the Dart port, entry point, and source file. For example: `main.dart$main-1234`.

This can be combined with flutter tools `--isolate-filter` flag to debug specific root isolates. For example: `flutter attach --isolate-filter=[name]`. Note that this does not rename any child isolates of the root.

### setSemanticsTreeEnabled

```dart
void setSemanticsTreeEnabled(bool enabled)
```

Informs the engine whether the framework is generating a semantics tree.

Only framework knows when semantics tree should be generated. It uses this method to notify the engine whether the framework will generate a semantics tree.

In the case where platforms want to enable semantics, e.g. when assistive technologies are enabled, it notifies framework through [onSemanticsEnabledChanged].

After this has been set to true, platforms are expected to prepare for accepting semantics update sent via [FlutterView.updateSemantics]. When this is set to false, platforms may dispose any resources associated with processing semantics as no further semantics updates will be sent via [FlutterView.updateSemantics].

One must call this method with true before sending update through [updateSemantics].

### updateSemantics

```dart
void updateSemantics(SemanticsUpdate update)
```

Change the retained semantics data about this platform dispatcher.

If [semanticsEnabled] is true, the user has requested that this function be called whenever the semantic content of this platform dispatcher changes.

In either case, this function disposes the given update, which means the semantics update cannot be used further.

### view

```dart
FlutterView? view({required int id})
```

Returns the [FlutterView] with the provided ID if one exists, or null otherwise.

