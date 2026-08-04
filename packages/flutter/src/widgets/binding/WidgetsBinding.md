---
title: WidgetsBinding
slug: WidgetsBinding-mixin
---

The glue between the widgets layer and the Flutter engine.

The [WidgetsBinding] manages a single [Element] tree rooted at [rootElement]. Calling [runApp] (which indirectly calls [attachRootWidget]) bootstraps that element tree.

## Relationship to render trees

Multiple render trees may be associated with the element tree. Those are managed by the underlying [RendererBinding].

The element tree is segmented into two types of zones: rendering zones and non-rendering zones.

A rendering zone is a part of the element tree that is backed by a render tree and it describes the pixels that are drawn on screen. For elements in this zone, [Element.renderObject] never returns null because the elements are all associated with [RenderObject]s. Almost all widgets can be placed in a rendering zone; notable exceptions are the [View] widget, [ViewCollection] widget, and [RootWidget].

A non-rendering zone is a part of the element tree that is not backed by a render tree. For elements in this zone, [Element.renderObject] returns null because the elements are not associated with any [RenderObject]s. Only widgets that do not produce a [RenderObject] can be used in this zone because there is no render tree to attach the render object to. In other words, [RenderObjectWidget]s cannot be used in this zone. Typically, one would find [InheritedWidget]s, [View]s, and [ViewCollection]s in this zone to inject data across rendering zones into the tree and to organize the rendering zones (and by extension their associated render trees) into a unified element tree.

The root of the element tree at [rootElement] starts a non-rendering zone. Within a non-rendering zone, the [View] widget is used to start a rendering zone by bootstrapping a render tree. Within a rendering zone, the [ViewAnchor] can be used to start a new non-rendering zone.


To figure out if an element is in a rendering zone it may walk up the tree calling [Element.debugExpectsRenderObjectForSlot] on its ancestors. If it reaches an element that returns false, it is in a non-rendering zone. If it reaches a [RenderObjectElement] ancestor it is in a rendering zone.

## 静态属性

### instance
no setter
The current [WidgetsBinding], if one has been created.

Provides access to the features exposed by this mixin. The binding must be initialized before using this getter; this is typically done by calling [runApp] or [WidgetsFlutterBinding.ensureInitialized].

## 实例属性

### buildOwner
no setter
The [BuildOwner] in charge of executing the build pipeline for the widget tree rooted at this binding.

### debugBuildingDirtyElements
Whether we are currently in a frame. This is used to verify that frames are not scheduled redundantly.

This is public so that test frameworks can change it.

This flag is not used in release builds.

### debugDidSendFirstFrameEvent
no setter
Whether the first frame has finished building.

This value can also be obtained over the VM service protocol as `ext.flutter.didSendFirstFrameEvent`.

See also:

- [firstFrameRasterized], whether the first frame has finished rendering.

### debugExcludeRootWidgetInspector
no setter
If true, [WidgetInspector] will not be automatically injected into the widget tree.

This overrides the behavior where [WidgetInspector] is added to the widget tree created by [WidgetsApp] when the `debugShowWidgetInspector` value is set in [WidgetsApp] or [debugShowWidgetInspectorOverride] is set to true.

Used by tools that want more control over which widgets can be selected and highlighted by the widget inspector by manually injecting instances of [WidgetInspector].

### debugShowWidgetInspectorOverride
no setter
If true, forces the widget inspector to be visible.

Overrides the `debugShowWidgetInspector` value set in [WidgetsApp].

Used by the `debugShowWidgetInspector` debugging extension.

The inspector allows the selection of a location on your device or emulator and view what widgets and render objects associated with it. An outline of the selected widget and some summary information is shown on device and more detailed information is shown in the IDE or DevTools.

### debugShowWidgetInspectorOverrideNotifier
no setter
Notifier for [debugShowWidgetInspectorOverride].

### debugWidgetInspectorSelectionOnTapEnabled
no setter
The notifier for whether or not taps on the device are treated as widget selections when the widget inspector is enabled.

- If true, taps in the app are intercepted by the widget inspector.
- If false, taps in the app are not intercepted by the widget inspector.

### firstFrameRasterized
no setter
Whether the Flutter engine has rasterized the first frame.

Usually, the time that a frame is rasterized is very close to the time that it gets presented on the display. Specifically, rasterization is the last expensive phase of a frame that's still in Flutter's control.

See also:

- [waitUntilFirstFrameRasterized], the future when [firstFrameRasterized] becomes true.

### focusManager
no setter
The object in charge of the focus tree.

Rarely used directly. Instead, consider using [FocusScope.of] to obtain the [FocusScopeNode] for a given [BuildContext].

See [FocusManager] for more details.

### isRootWidgetAttached
no setter
Whether the [rootElement] has been initialized.

This will be false until [runApp] is called (or [WidgetTester.pumpWidget] is called in the context of a [TestWidgetsFlutterBinding]).

### platformMenuDelegate
A delegate that communicates with a platform plugin for serializing and managing platform-rendered menu bars created by [PlatformMenuBar].

This is set by default to a [DefaultPlatformMenuDelegate] instance in [initInstances].

### renderViewElement
no setter
Deprecated. Will be removed in a future version of Flutter.

Use [rootElement] instead.

### rootElement
no setter
The [Element] that is at the root of the element tree hierarchy.

This is initialized the first time [runApp] is called.

### waitUntilFirstFrameRasterized
no setter
A future that completes when the Flutter engine has rasterized the first frame.

Usually, the time that a frame is rasterized is very close to the time that it gets presented on the display. Specifically, rasterization is the last expensive phase of a frame that's still in Flutter's control.

See also:

- [firstFrameRasterized], whether this future has completed or not.

### windowingOwner
no setter
The [WindowingOwner] is responsible for creating and managing [BaseWindowController]s.

The default [WindowingOwner] supports macOS, Linux, and Windows.

A custom [WindowingOwner] can be provided by the setter.

{@template flutter.widgets.binding.window.experimental}
Do not use this API in production applications or packages published to pub.dev. Flutter will make breaking changes to this API, even in patch versions.

This API throws an [UnsupportedError] error unless Flutter’s windowing feature is enabled by [isWindowingEnabled].

See: https://github.com/flutter/flutter/issues/30701.
{@endtemplate}

### windowingOwner
Sets the [WindowingOwner].

The default [WindowingOwner] supports macOS, Linux, and Windows.

This setter can be used to provide a custom [WindowingOwner].

{@macro flutter.widgets.binding.window.experimental}

## 实例方法

### addObserver

```dart
void addObserver(WidgetsBindingObserver observer)
```

Registers the given object as a binding observer. Binding observers are notified when various application events occur, for example when the system locale changes. Generally, one widget in the widget tree registers itself as a binding observer, and converts the system state into inherited widgets.

For example, the [WidgetsApp] widget registers as a binding observer and passes the screen size to a [MediaQuery] widget each time it is built, which enables other widgets to use the [MediaQuery.sizeOf] static method and (implicitly) the [InheritedWidget] mechanism to be notified whenever the screen size changes (e.g. whenever the screen rotates).

See also:

- [removeObserver], to release the resources reserved by this method.
- [WidgetsBindingObserver], which has an example of using this method.

### attachRootWidget

```dart
void attachRootWidget(Widget rootWidget)
```

Takes a widget and attaches it to the [rootElement], creating it if necessary.

This is called by [runApp] to configure the widget tree.

See also:

- [RenderObjectToWidgetAdapter.attachToRenderTree], which inflates a widget and attaches it to the render tree.

### attachToBuildOwner

```dart
void attachToBuildOwner(RootWidget widget)
```

Called by [attachRootWidget] to attach the provided [RootWidget] to the [buildOwner].

This creates the [rootElement], if necessary, or re-uses an existing one.

This method is rarely called directly, but it can be useful in tests to restore the element tree to a previous version by providing the [RootWidget] of that version (see [WidgetTester.restartAndRestore] for an exemplary use case).

### computePlatformResolvedLocale

```dart
Locale? computePlatformResolvedLocale(List<Locale> supportedLocales)
```

Computes the locale the current platform would resolve to.

This method is meant to be used as part of a [WidgetsApp.localeListResolutionCallback]. Since this method may return null, a Flutter/dart algorithm should still be provided as a fallback in case a native resolved locale cannot be determined or if the native resolved locale is undesirable.

This method may return a null [Locale] if the platform does not support native locale resolution, or if the resolution failed.

The first `supportedLocale` is treated as the default locale and will be returned if no better match is found.

Android and iOS are currently supported.

On Android, the algorithm described in https://developer.android.com/guide/topics/resources/multilingual-support is used to determine the resolved locale. Depending on the android version of the device, either the modern (>= API 24) or legacy (< API 24) algorithm will be used.

On iOS, the result of `preferredLocalizationsFromArray` method of `NSBundle` is returned. See: https://developer.apple.com/documentation/foundation/nsbundle/1417249-preferredlocalizationsfromarray?language=objc for details on the used method.

iOS treats script code as necessary for a match, so a user preferred locale of `zh_Hans_CN` will not resolve to a supported locale of `zh_CN`.

Since implementation may vary by platform and has potential to be heavy, it is recommended to cache the results of this method if the value is used multiple times.

Second-best (and n-best) matching locales should be obtained by calling this method again with the matched locale of the first call omitted from `supportedLocales`.

### dispatchAccessibilityFeaturesChanged

```dart
void dispatchAccessibilityFeaturesChanged()
```

Notify all the observers that the active set of [AccessibilityFeatures] has changed (using [WidgetsBindingObserver.didChangeAccessibilityFeatures]), giving them the `features` argument.

This is called by [handleAccessibilityFeaturesChanged] when the [PlatformDispatcher.onAccessibilityFeaturesChanged] notification is received.

### dispatchLocalesChanged

```dart
void dispatchLocalesChanged(List<Locale>? locales)
```

Notify all the observers that the locale has changed (using [WidgetsBindingObserver.didChangeLocales]), giving them the `locales` argument.

This is called by [handleLocaleChanged] when the [PlatformDispatcher.onLocaleChanged] notification is received.

### drawFrame

```dart
void drawFrame()
```

override
Pump the build and rendering pipeline to generate a frame.

This method is called by [handleDrawFrame], which itself is called automatically by the engine when it is time to lay out and paint a frame.

Each frame consists of the following phases:

1. The animation phase: The [handleBeginFrame] method, which is registered with [PlatformDispatcher.onBeginFrame], invokes all the transient frame callbacks registered with [scheduleFrameCallback], in registration order. This includes all the [Ticker] instances that are driving [AnimationController] objects, which means all of the active [Animation] objects tick at this point.

2. Microtasks: After [handleBeginFrame] returns, any microtasks that got scheduled by transient frame callbacks get to run. This typically includes callbacks for futures from [Ticker]s and [AnimationController]s that completed this frame.

After [handleBeginFrame], [handleDrawFrame], which is registered with [PlatformDispatcher.onDrawFrame], is called, which invokes all the persistent frame callbacks, of which the most notable is this method, [drawFrame], which proceeds as follows:

3. The build phase: All the dirty [Element]s in the widget tree are rebuilt (see [State.build]). See [State.setState] for further details on marking a widget dirty for building. See [BuildOwner] for more information on this step.

4. The layout phase: All the dirty [RenderObject]s in the system are laid out (see [RenderObject.performLayout]). See [RenderObject.markNeedsLayout] for further details on marking an object dirty for layout.

5. The compositing bits phase: The compositing bits on any dirty [RenderObject] objects are updated. See [RenderObject.markNeedsCompositingBitsUpdate].

6. The paint phase: All the dirty [RenderObject]s in the system are repainted (see [RenderObject.paint]). This generates the [Layer] tree. See [RenderObject.markNeedsPaint] for further details on marking an object dirty for paint.

7. The compositing phase: The layer tree is turned into a [Scene] and sent to the GPU.

8. The semantics phase: All the dirty [RenderObject]s in the system have their semantics updated (see [RenderObject.assembleSemanticsNode]). This generates the [SemanticsNode] tree. See [RenderObject.markNeedsSemanticsUpdate] for further details on marking an object dirty for semantics.

For more details on steps 4-8, see [PipelineOwner].

9. The finalization phase in the widgets layer: The widgets tree is finalized. This causes [State.dispose] to be invoked on any objects that were removed from the widgets tree this frame. See [BuildOwner.finalizeTree] for more details.

10. The finalization phase in the scheduler layer: After [drawFrame] returns, [handleDrawFrame] then invokes post-frame callbacks (registered with [addPostFrameCallback]).

### handleLocaleChanged

```dart
void handleLocaleChanged()
```

Called when the system locale changes.

Calls [dispatchLocalesChanged] to notify the binding observers.

See [dart:ui.PlatformDispatcher.onLocaleChanged].

### handlePopRoute

```dart
Future<bool> handlePopRoute()
```

Called when the system pops the current route.

This first notifies the binding observers (using [WidgetsBindingObserver.didPopRoute]), in registration order, until one returns true, meaning that it was able to handle the request (e.g. by closing a dialog box). If none return true, then the application is shut down by calling [SystemNavigator.pop].

[WidgetsApp] uses this in conjunction with a [Navigator] to cause the back button to close dialog boxes, return from modal pages, and so forth.

This method exposes the `popRoute` notification from [SystemChannels.navigation].

{@template flutter.widgets.AndroidPredictiveBack}
## Handling backs ahead of time

Not all system backs will result in a call to this method. Some are handled entirely by the system without informing the Flutter framework.

Android API 33+ introduced a feature called predictive back, which allows the user to peek behind the current app or route during a back gesture and then decide to cancel or commit the back. Flutter enables or disables this feature ahead of time, before a back gesture occurs, and back gestures that trigger predictive back are handled entirely by the system and do not trigger this method here in the framework.

By default, the framework communicates when it would like to handle system back gestures using [SystemNavigator.setFrameworkHandlesBack] in [WidgetsApp]. This is done automatically based on the status of the [Navigator] stack and the state of any [PopScope] widgets present. Developers can manually set this by calling the method directly or by using [NavigationNotification].
{@endtemplate}

### handlePushRoute

```dart
Future<bool> handlePushRoute(String route)
```

Called when the host tells the app to push a new route onto the navigator.

This notifies the binding observers (using [WidgetsBindingObserver.didPushRoute]), in registration order, until one returns true, meaning that it was able to handle the request (e.g. by opening a dialog box). If none return true, then nothing happens.

This method exposes the `pushRoute` notification from [SystemChannels.navigation].

### removeObserver

```dart
bool removeObserver(WidgetsBindingObserver observer)
```

Unregisters the given observer. This should be used sparingly as it is relatively expensive (O(N) in the number of registered observers).

See also:

- [addObserver], for the method that adds observers in the first place.
- [WidgetsBindingObserver], which has an example of using this method.

### scheduleAttachRootWidget

```dart
void scheduleAttachRootWidget(Widget rootWidget)
```

Schedules a [Timer] for attaching the root widget.

This is called by [runApp] to configure the widget tree. Consider using [attachRootWidget] if you want to build the widget tree synchronously.

### wrapWithDefaultView

```dart
Widget wrapWithDefaultView(Widget rootWidget)
```

Used by [runApp] to wrap the provided `rootWidget` in the default [View].

The [View] determines into what [FlutterView] the app is rendered into. This is currently [PlatformDispatcher.implicitView] from [platformDispatcher]. This method will throw a [StateError] if the [PlatformDispatcher.implicitView] is null.

The `rootWidget` widget provided to this method must not already be wrapped in a [View].

