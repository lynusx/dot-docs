---
title: SystemChrome
slug: SystemChrome-class
---

控制操作系统图形界面的特定方面，以及它与应用之间的交互方式。

## 静态属性

### latestStyle

无设置器
上一次通过 [SystemChrome.setSystemUIOverlayStyle] 设置的样式。

## 静态方法

### handleAppLifecycleStateChanged

```dart
void handleAppLifecycleStateChanged(AppLifecycleState state)
```

在过渡到新的应用生命周期状态期间，由 binding 调用。

### restoreSystemUIOverlays

```dart
Future<void> restoreSystemUIOverlays()
```

将系统覆盖层恢复为通过 [setEnabledSystemUIMode] 提供的最后一次设置。当平台强制启用/禁用某些 UI 元素时可以使用此方法。

例如，当 Android 键盘导致隐藏的状态栏和导航栏被禁用时，可以在键盘关闭时调用此方法来重新禁用这些栏。

在 Android 上，系统 UI 在上一次更改后的 1 秒内无法再次更改，这是为了防止恶意软件永久隐藏导航按钮。

### setApplicationSwitcherDescription

```dart
Future<void> setApplicationSwitcherDescription(
  ApplicationSwitcherDescription description,
)
```

指定应用当前状态的描述信息，用于应用切换器（也称为“最近任务”）。

描述中在当前平台上不受支持的部分会被忽略。

### setEnabledSystemUIMode

```dart
Future<void> setEnabledSystemUIMode(
  SystemUiMode mode, {
  List<SystemUiOverlay>? overlays,
})
```

指定应用运行期间应可见的 [SystemUiMode]。

`overlays` 参数是一个 [SystemUiOverlay] 枚举值列表，表示配置为 [SystemUiMode.manual] 时要显示的覆盖层。

如果某个特定模式在该平台上不受支持，启用或禁用该模式的操作将被忽略。

当系统 UI 对功能而言变得必要时，平台可以覆盖此处的设置。

例如，在 Android 上，当键盘变为可见时，会启用导航栏和状态栏这两个系统 UI 覆盖层。键盘关闭时，Android 不会恢复之前的 UI 可见性设置，且键盘关闭后的 1 秒内无法更改 UI 可见性，以防止恶意软件将导航按钮锁定不可用。

要在文本输入之后重新获得“全屏”效果，可以在至少延迟 1 秒后，通过 [restoreSystemUIOverlays] 或再次调用此方法来重新设置 UI 覆盖层。否则，只有当应用失去焦点又重新获得焦点时，才会自动恢复原来的 UI 覆盖层设置。

另外，也可以提供一个 [SystemUiChangeCallback] 来响应系统 UI 的变化。例如，在 [SystemUiMode.leanBack] 模式下，用户点击屏幕唤出系统覆盖层时会调用此回调。该回调提供一个布尔值，表示应用当前是否处于全屏模式，以便应用能够响应这些变化。当 `systemOverlaysAreVisible` 为 true 时，表示应用不处于全屏状态。参见 [SystemChrome.setSystemUIChangeCallback]，了解如何在全屏应用中响应这些变化。

如果你的应用目标 SDK 为 Android SDK 15（API 35），那么你的 Flutter 应用在 Android 上默认使用 [SystemUiMode.edgeToEdge]，除非按照 https://docs.flutter.dev/release/breaking-changes/default-systemuimode-edge-to-edge 中的说明完成迁移，否则设置其他任何 [SystemUiMode] 都不会生效。

如果你的应用目标 SDK 为 Android SDK 16（API 36）或更高版本，那么你的 Flutter 应用在 Android 上默认使用 [SystemUiMode.edgeToEdge]，设置其他任何 [SystemUiMode] 都不会生效，且没有办法退出 [SystemUiMode.edgeToEdge]。

### setPreferredOrientations

```dart
Future<void> setPreferredOrientations(
  List<DeviceOrientation> orientations,
)
```

指定应用界面可以显示的方向集合。

`orientation` 参数是一个 [DeviceOrientation] 枚举值列表。空列表会使应用回退使用操作系统的默认设置。

## 限制

### Android

如果你的 Flutter 应用目标 SDK 为 Android 16（API 36）或更高版本，且使用的设备显示宽度 ≥ 600 dp，那么无法通过 [SystemChrome.setPreferredOrientations] 设置设备方向。更多详情参见 Android 16 官方文档[此处](https://developer.android.com/about/versions/16/behavior-changes-16#ignore-orientation)。

Android 将[方向](https://developer.android.com/reference/android/R.attr#screenOrientation)限制为以下几种组合：

- 无（空）——对应 unspecified
- portraitUp——对应 portrait
- landscapeLeft——对应 landscape
- portraitDown——对应 reversePortrait
- portraitUp、portraitDown——对应 userPortrait
- landscapeRight——对应 reverseLandscape
- landscapeLeft、landscapeRight——对应 userLandscape
- portraitUp、landscapeLeft、landscapeRight——对应 user
- portraitUp、portraitDown、landscapeLeft、landscapeRight——对应 fullUser

Android 屏幕可能会选择对锁定方向的应用进行[黑边显示（letterbox）](https://developer.android.com/guide/practices/enhanced-letterboxing)，在较大的屏幕上尤其如此。在 Android 上发生黑边显示时，[MediaQueryData.size] 报告的是黑边显示后的尺寸，而不是全屏尺寸。需要根据屏幕尺寸决定是否锁定方向的应用，必须使用当前 [FlutterView] 的 `display` 属性。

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

此设置只有在 iPad 上禁用了多任务处理（multitasking）时才会生效。

你可以选择在 iPad 上关闭多任务处理，这样 setPreferredOrientations 就会生效，但你的应用将不再支持“分屏浮窗（Slide Over）”和“分屏视图（Split View）”多任务处理。

如果你决定关闭多任务处理，可以在 Xcode 的 Deployment Info 中将“Requires full screen”设置为 true。

### setSystemUIChangeCallback

```dart
Future<void> setSystemUIChangeCallback(
  SystemUiChangeCallback? callback,
)
```

设置用于响应系统 UI 变化的回调方法。

这在 Android 平台上使用 [SystemUiMode.leanBack]、[SystemUiMode.immersive] 和 [SystemUiMode.immersiveSticky] 时是相关的，在这些模式下 [SystemUiOverlay] 可能会根据用户交互出现或消失。

例如，在 [SystemUiMode.leanBack] 模式下，用户点击屏幕唤出系统覆盖层时会调用此回调。该回调提供一个布尔值，表示应用当前是否处于全屏模式，以便应用能够响应这些变化。当 `systemOverlaysAreVisible` 为 true 时，表示应用不处于全屏状态。

使用 [SystemUiMode.edgeToEdge] 时，系统覆盖层始终可见且不会改变。使用 [SystemUiMode.manual] 手动配置 [SystemUiOverlay] 时，只有当所有覆盖层都已禁用时才会触发此回调，此时的行为与 [SystemUiMode.leanBack] 相同。

### setSystemUIOverlayStyle

```dart
void setSystemUIOverlayStyle(SystemUiOverlayStyle style)
```

指定用于（如果存在的话）可见系统覆盖层（例如 Android 或 iOS 上的状态栏、Android 上的系统导航栏）的样式。

此方法会将嵌入层更新调度到一个微任务（microtask）中执行。在当前事件循环期间对此方法的任何后续调用，都会覆盖待处理的值，因此只有最后一次指定的值会生效。

应在生命周期与目标系统 UI 样式相匹配的代码中调用此 API。例如，要在新页面上更改系统 UI 样式，可以考虑在推入/弹出新的 [PageRoute] 时调用。

[AppBar] 组件会根据其 [AppBar.systemOverlayStyle] 自动设置系统覆盖层样式，因此应配置该属性，而不是直接调用此方法。对于 [CupertinoNavigationBar]，同样应通过 [CupertinoNavigationBar.backgroundColor] 来配置，而不是直接调用此方法。

如果某个平台不支持特定样式，选择该样式将不会产生任何效果。

{@tool sample}
以下示例使用 `AppBar` 来设置系统状态栏颜色和系统导航栏颜色。

** See code in examples/api/lib/services/system_chrome/system_chrome.set_system_u_i_overlay_style.0.dart **
{@end-tool}

如需对系统覆盖层样式进行更复杂的控制，可以考虑使用 [AnnotatedRegion] 组件，而不是直接调用 [setSystemUIOverlayStyle]。此组件会将一个值直接放入图层树（layer tree）中，框架可以对其进行命中测试（hit-test）。在每一帧，框架都会进行命中测试，选出在状态栏和导航栏下方找到的带注解区域，并将它们合成为单一样式。当未使用 app bar 时，可以用它来配置系统样式。当使用 app bar 时，应用不应将 app bar 包裹在带注解区域内，因为系统会自动创建一个。如果使用了 app bar 且该 app bar 被包裹在带注解区域内，app bar 的覆盖层样式会覆盖外层带注解区域样式中定义的状态栏属性，而外层带注解区域样式会覆盖 app bar 覆盖层样式中的导航栏属性。

{@tool sample}
以下示例使用 `AnnotatedRegion<SystemUiOverlayStyle>` 来设置系统状态栏颜色和系统导航栏颜色。

** See code in examples/api/lib/services/system_chrome/system_chrome.set_system_u_i_overlay_style.1.dart **
{@end-tool}

如果你的应用目标 SDK 为 Android SDK 15（API 35），那么你的 Flutter 应用在 Android 上默认使用 [SystemUiMode.edgeToEdge]。在 [SystemUiMode.edgeToEdge] 模式下，除非应用按照 https://docs.flutter.dev/release/breaking-changes/default-systemuimode-edge-to-edge 中的说明选择退出，否则 [SystemUiOverlayStyle.statusBarColor] 和 [SystemUiOverlayStyle.systemNavigationBarColor] 都不会生效。

如果你的应用目标 SDK 为 Android SDK 16（API 36）或更高版本，那么你的 Flutter 应用在 Android 上默认使用 [SystemUiMode.edgeToEdge]，且没有办法退出。这意味着 [SystemUiOverlayStyle.statusBarColor] 和 [SystemUiOverlayStyle.systemNavigationBarColor] 都不会生效。

要以命令式方式设置系统覆盖层的样式，使用 [SystemChrome.setSystemUIOverlayStyle]。

{@tool snippet}
以下示例使用 SystemChrome，根据系统亮度设置状态栏图标的亮度。

```dart
  final Brightness brightness = MediaQuery.platformBrightnessOf(context);
  SystemChrome.setSystemUIOverlayStyle(
    SystemUiOverlayStyle(
      statusBarIconBrightness: brightness == Brightness.dark ? Brightness.light : Brightness.dark,
      ),
    );
```

{@end-tool}

另请参阅：

- [AppBar.systemOverlayStyle]，一个便捷属性，用于以声明式方式设置系统覆盖层的样式。
- [AnnotatedRegion]，用于将 `SystemUiOverlayStyle` 放入图层树的组件。
