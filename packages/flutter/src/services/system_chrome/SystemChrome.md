---
title: SystemChrome
slug: SystemChrome-class
---

Controls specific aspects of the operating system's graphical interface and how it interacts with the application.

## 静态属性

### latestStyle
no setter
The last style that was set using [SystemChrome.setSystemUIOverlayStyle].

## 静态方法

### handleAppLifecycleStateChanged

```dart
void handleAppLifecycleStateChanged(AppLifecycleState state)
```

Called by the binding during a transition to a new app lifecycle state.

### restoreSystemUIOverlays

```dart
Future<void> restoreSystemUIOverlays()
```

Restores the system overlays to the last settings provided via [setEnabledSystemUIMode]. May be used when the platform force enables/disables UI elements.

For example, when the Android keyboard disables hidden status and navigation bars, this can be called to re-disable the bars when the keyboard is closed.

On Android, the system UI cannot be changed until 1 second after the previous change. This is to prevent malware from permanently hiding navigation buttons.

### setApplicationSwitcherDescription

```dart
Future<void> setApplicationSwitcherDescription(
  ApplicationSwitcherDescription description,
)
```

Specifies the description of the current state of the application as it pertains to the application switcher (also known as "recent tasks").

Any part of the description that is unsupported on the current platform will be ignored.

### setEnabledSystemUIMode

```dart
Future<void> setEnabledSystemUIMode(
  SystemUiMode mode, {
  List<SystemUiOverlay>? overlays,
})
```

Specifies the [SystemUiMode] to have visible when the application is running.

The `overlays` argument is a list of [SystemUiOverlay] enum values denoting the overlays to show when configured with [SystemUiMode.manual].

If a particular mode is unsupported on the platform, enabling or disabling that mode will be ignored.

The settings here can be overridden by the platform when System UI becomes necessary for functionality.

For example, on Android, when the keyboard becomes visible, it will enable the navigation bar and status bar system UI overlays. When the keyboard is closed, Android will not restore the previous UI visibility settings, and the UI visibility cannot be changed until 1 second after the keyboard is closed to prevent malware locking users from navigation buttons.

To regain "fullscreen" after text entry, the UI overlays can be set again after a delay of at least 1 second through [restoreSystemUIOverlays] or calling this again. Otherwise, the original UI overlay settings will be automatically restored only when the application loses and regains focus.

Alternatively, a [SystemUiChangeCallback] can be provided to respond to changes in the System UI. This will be called, for example, when in [SystemUiMode.leanBack] and the user taps the screen to bring up the system overlays. The callback provides a boolean to represent if the application is currently in a fullscreen mode or not, so that the application can respond to these changes. When `systemOverlaysAreVisible` is true, the application is not fullscreen. See [SystemChrome.setSystemUIChangeCallback] to respond to these changes in a fullscreen application.

If your app targets Android SDK 15 (API 35), then your Flutter app uses [SystemUiMode.edgeToEdge] by default on Android and setting any of the other [SystemUiMode]s will NOT work unless you perform the migration detailed in https://docs.flutter.dev/release/breaking-changes/default-systemuimode-edge-to-edge.

If your app targets Android SDK 16 (API 36) or later, then your Flutter app uses [SystemUiMode.edgeToEdge] by default on Android and setting any of the other [SystemUiMode]s will NOT work. There is no way to opt out of [SystemUiMode.edgeToEdge].

### setPreferredOrientations

```dart
Future<void> setPreferredOrientations(
  List<DeviceOrientation> orientations,
)
```

Specifies the set of orientations the application interface can be displayed in.

The `orientation` argument is a list of [DeviceOrientation] enum values. The empty list causes the application to defer to the operating system default.

## Limitations

### Android

If your Flutter app is targeting Android 16 (API 36) or later and you are using a device with a display width >= 600 dp, then you cannot set the device orientation via [SystemChrome.setPreferredOrientations]. For more details see Android 16 docs [here](https://developer.android.com/about/versions/16/behavior-changes-16#ignore-orientation).

Android limits the [orientations](https://developer.android.com/reference/android/R.attr#screenOrientation) to the following combinations:

- None (empty) - Corresponds to unspecified
- portraitUp - Corresponds to portrait
- landscapeLeft - Corresponds to landscape
- portraitDown - Corresponds to reversePortrait
- portraitUp, portraitDown - Corresponds to userPortrait
- landscapeRight - Corresponds to reverseLandscape
- landscapeLeft, landscapeRight - Corresponds to userLandscape
- portraitUp, landscapeLeft, landscapeRight - Corresponds to user
- portraitUp, portraitDown, landscapeLeft, landscapeRight - Corresponds to fullUser

Android screens may choose to [letterbox](https://developer.android.com/guide/practices/enhanced-letterboxing) applications that lock orientation, particularly on larger screens. When letterboxing occurs on Android, the [MediaQueryData.size] reports the letterboxed size, not the full screen size. Applications that make decisions about whether to lock orientation based on the screen size must use the `display` property of the current [FlutterView].

```dart
// A widget that locks the screen to portrait if it is less than 600
// logical pixels wide.
class MyApp extends StatefulWidget {
  const MyApp({ super.key });

  @override
  State<MyApp> createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> with WidgetsBindingObserver {
  ui.FlutterView? _view;
  static const double kOrientationLockBreakpoint = 600;

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
  }

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    _view = View.maybeOf(context);
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this);
    _view = null;
    super.dispose();
  }

  @override
  void didChangeMetrics() {
    final ui.Display? display = _view?.display;
    if (display == null) {
      return;
    }
    if (display.size.width / display.devicePixelRatio < kOrientationLockBreakpoint) {
      SystemChrome.setPreferredOrientations(<DeviceOrientation>[
        DeviceOrientation.portraitUp,
      ]);
    } else {
      SystemChrome.setPreferredOrientations(<DeviceOrientation>[]);
    }
  }

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: Placeholder(),
    );
  }
}
```

### iOS

This setting will only be respected on iPad if multitasking is disabled.

You can decide to opt out of multitasking on iPad, then setPreferredOrientations will work but your app will not support Slide Over and Split View multitasking anymore.

Should you decide to opt out of multitasking you can do this by setting "Requires full screen" to true in the Xcode Deployment Info.

### setSystemUIChangeCallback

```dart
Future<void> setSystemUIChangeCallback(
  SystemUiChangeCallback? callback,
)
```

Sets the callback method for responding to changes in the system UI.

This is relevant when using [SystemUiMode.leanBack] and [SystemUiMode.immersive] and [SystemUiMode.immersiveSticky] on Android platforms, where the [SystemUiOverlay]s can appear and disappear based on user interaction.

This will be called, for example, when in [SystemUiMode.leanBack] and the user taps the screen to bring up the system overlays. The callback provides a boolean to represent if the application is currently in a fullscreen mode or not, so that the application can respond to these changes. When `systemOverlaysAreVisible` is true, the application is not fullscreen.

When using [SystemUiMode.edgeToEdge], system overlays are always visible and do not change. When manually configuring [SystemUiOverlay]s with [SystemUiMode.manual], this callback will only be triggered when all overlays have been disabled. This results in the same behavior as [SystemUiMode.leanBack].

### setSystemUIOverlayStyle

```dart
void setSystemUIOverlayStyle(SystemUiOverlayStyle style)
```

Specifies the style to use for the system overlays (e.g. the status bar on Android or iOS, the system navigation bar on Android) that are visible (if any).

This method will schedule the embedder update to be run in a microtask. Any subsequent calls to this method during the current event loop will overwrite the pending value, such that only the last specified value takes effect.

Call this API in code whose lifecycle matches that of the desired system UI styles. For instance, to change the system UI style on a new page, consider calling when pushing/popping a new [PageRoute].

The [AppBar] widget automatically sets the system overlay style based on its [AppBar.systemOverlayStyle], so configure that instead of calling this method directly. Likewise, do the same for [CupertinoNavigationBar] via [CupertinoNavigationBar.backgroundColor].

If a particular style is not supported on the platform, selecting it will have no effect.

{@tool sample}
The following example uses an `AppBar` to set the system status bar color and the system navigation bar color.

** See code in examples/api/lib/services/system_chrome/system_chrome.set_system_u_i_overlay_style.0.dart **
{@end-tool}

For more complex control of the system overlay styles, consider using an [AnnotatedRegion] widget instead of calling [setSystemUIOverlayStyle] directly. This widget places a value directly into the layer tree where it can be hit-tested by the framework. On every frame, the framework will hit-test and select the annotated region it finds under the status and navigation bar and synthesize them into a single style. This can be used to configure the system styles when an app bar is not used. When an app bar is used, apps should not enclose the app bar in an annotated region because one is automatically created. If an app bar is used and the app bar is enclosed in an annotated region, the app bar overlay style supersedes the status bar properties defined in the enclosing annotated region overlay style and the enclosing annotated region overlay style supersedes the app bar overlay style navigation bar properties.

{@tool sample}
The following example uses an `AnnotatedRegion<SystemUiOverlayStyle>` to set the system status bar color and the system navigation bar color.

** See code in examples/api/lib/services/system_chrome/system_chrome.set_system_u_i_overlay_style.1.dart **
{@end-tool}

If your app targets Android SDK 15 (API 35), then your Flutter app uses [SystemUiMode.edgeToEdge] by default on Android. When in [SystemUiMode.edgeToEdge], [SystemUiOverlayStyle.statusBarColor] and [SystemUiOverlayStyle.systemNavigationBarColor] will not work unless the app opts out instructions found in https://docs.flutter.dev/release/breaking-changes/default-systemuimode-edge-to-edge.

If your app targets Android SDK 16 (API 36) or later, then your Flutter app uses [SystemUiMode.edgeToEdge] by default on Android, and there is no way to opt out. This means [SystemUiOverlayStyle.statusBarColor] and [SystemUiOverlayStyle.systemNavigationBarColor] will not work.

To imperatively set the style of the system overlays, use [SystemChrome.setSystemUIOverlayStyle].

{@tool snippet}
The following example uses SystemChrome to set the status bar icon brightness based on system brightness.
```dart
  final Brightness brightness = MediaQuery.platformBrightnessOf(context);
  SystemChrome.setSystemUIOverlayStyle(
    SystemUiOverlayStyle(
      statusBarIconBrightness: brightness == Brightness.dark ? Brightness.light : Brightness.dark,
      ),
    );
```
{@end-tool}

See also:

- [AppBar.systemOverlayStyle], a convenient property for declaratively setting the style of the system overlays.
- [AnnotatedRegion], the widget used to place a `SystemUiOverlayStyle` into the layer tree.

