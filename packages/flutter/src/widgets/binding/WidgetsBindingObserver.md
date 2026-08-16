---
title: WidgetsBindingObserver
slug: WidgetsBindingObserver-class
---

用于向 Widgets 层的 binding 注册的类所应实现的接口。

该接口不仅可用于组件，任何类都可以使用。它为 [WidgetsBinding.addObserver] 和 [WidgetsBinding.removeObserver] 提供支持，使这些方法能够在环境发生变化时（例如设备度量指标或无障碍设置发生变化）通知相应对象。[MediaQuery] 等特性正是借助它来实现的。

该类可以被直接继承，也可以作为 mixin 混入，从而为所有处理程序获得默认行为；也可以配合 `implements` 关键字使用，此时必须实现所有处理程序（分析器会列出遗漏的部分）。

要开始接收通知，需持有实现了 [WidgetsBindingObserver] 接口的对象的引用，并调用 `WidgetsBinding.instance.addObserver`。为避免内存泄漏，应在该对象生命周期结束时调用 `WidgetsBinding.instance.removeObserver` 将其注销。

{@tool dartpad}
这个示例展示了如何实现 [State] 和 [WidgetsBindingObserver] 协议中响应应用生命周期消息所需的部分，参见 [didChangeAppLifecycleState]。

若要响应其他通知，可将示例中的 [didChangeAppLifecycleState] 方法替换为该类中的其他方法。

** See code in examples/api/lib/widgets/binding/widget_binding_observer.0.dart **
{@end-tool}

## 实例方法

### didChangeAccessibilityFeatures

```dart
void didChangeAccessibilityFeatures()
```

当系统改变当前生效的无障碍特性集合时调用。

该方法暴露了来自 [dart:ui.PlatformDispatcher.onAccessibilityFeaturesChanged] 的通知。

### didChangeAppLifecycleState

```dart
void didChangeAppLifecycleState(AppLifecycleState state)
```

在系统将应用切换到后台，或将应用带回前台时调用。

实现该方法的示例可在 [WidgetsBindingObserver] 类级别的文档中找到。

该方法暴露了来自 [SystemChannels.lifecycle] 的通知。

另请参阅：

- [AppLifecycleListener]，响应应用生命周期变化的另一种 API。

### didChangeLocales

```dart
void didChangeLocales(List<Locale>? locales)
```

当系统告知应用用户的语言区域已发生变化时调用，例如用户更改了系统语言设置。

该方法暴露了来自 [dart:ui.PlatformDispatcher.onLocaleChanged] 的通知。

### didChangeMetrics

```dart
void didChangeMetrics()
```

当应用的尺寸发生变化时调用，例如手机被旋转时。

该方法暴露了来自 [dart:ui.PlatformDispatcher.onMetricsChanged] 的通知。

{@tool snippet}

这个 [StatefulWidget] 实现了 [State] 和 [WidgetsBindingObserver] 协议中，在设备被旋转（或以其他方式改变尺寸）时做出响应所需的部分。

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

一般来说这并非必需，因为布局系统会在应用尺寸发生变化时自动重新计算应用的几何信息。

另请参阅：

- [MediaQuery.sizeOf]，以更少的样板代码提供类似的服务。

### didChangePlatformBrightness

```dart
void didChangePlatformBrightness()
```

当平台的明暗模式（brightness）发生变化时调用。

该方法暴露了来自 [dart:ui.PlatformDispatcher.onPlatformBrightnessChanged] 的通知。

另请参阅：

- [MediaQuery.platformBrightnessOf]，以更少的样板代码提供类似的服务。

### didChangeTextScaleFactor

```dart
void didChangeTextScaleFactor()
```

当平台的文本缩放系数（text scale factor）发生变化时调用。

这通常是用户更改系统偏好设置的结果，它应当影响应用中所有文本的大小。

该方法暴露了来自 [dart:ui.PlatformDispatcher.onTextScaleFactorChanged] 的通知。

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

另请参阅：

- [MediaQuery.textScaleFactorOf]，以更少的样板代码提供类似的服务。

### didChangeViewFocus

```dart
void didChangeViewFocus(ViewFocusEvent event)
```

每当 [PlatformDispatcher] 收到某个 view 焦点状态发生变化的通知时调用。

[event] 包含了焦点状态发生变化的那个 view 的 ID。

某个特定 [BuildContext] 所在 [FlutterView] 的 view ID 可以通过 `View.of(context).viewId` 获取，从而可以将其与 `event` 中的 view ID 进行比较，判断该事件是否与给定的 context 相关。

### didHaveMemoryPressure

```dart
void didHaveMemoryPressure()
```

当系统内存不足时调用。

该方法暴露了来自 [SystemChannels.system] 的 `memoryPressure` 通知。

### didPopRoute

```dart
Future<bool> didPopRoute()
```

当系统告知应用应弹出（pop）当前路由时调用，例如在系统返回按钮被按下或发生返回手势之后。

观察者会按注册顺序收到通知，直到有一个返回 true。如果没有观察者返回 true，应用会退出。

观察者若能够处理该通知（例如关闭一个正在显示的对话框），应返回 true，否则返回 false。[WidgetsApp] 组件借助这一机制通知 [Navigator] 组件，告知它应尽可能弹出当前路由。

该方法暴露了来自 [SystemChannels.navigation] 的 `popRoute` 通知。

{@macro flutter.widgets.AndroidPredictiveBack}

### didPushRoute

```dart
Future<bool> didPushRoute(String route)
```

当宿主告知应用应向导航器推入一个新路由时调用。

观察者若能够处理该通知应返回 true。观察者会按注册顺序收到通知，直到有一个返回 true。

该方法暴露了来自 [SystemChannels.navigation] 的 `pushRoute` 通知。

### didPushRouteInformation

```dart
Future<bool> didPushRouteInformation(
  RouteInformation routeInformation,
)
```

当宿主告知应用应向路由器（router）推入一个新的 [RouteInformation] 及一个还原状态（restoration state）时调用。

观察者若能够处理该通知应返回 true。观察者会按注册顺序收到通知，直到有一个返回 true。

该方法暴露了来自 [SystemChannels.navigation] 的 `pushRouteInformation` 通知。

默认实现是直接调用 [didPushRoute]，并传入根据 [RouteInformation.uri] 的路径和查询参数构造出的字符串。

### didRequestAppExit

```dart
Future<AppExitResponse> didRequestAppExit()
```

当收到系统要求退出应用的请求时调用。

如果任何观察者以 [AppExitResponse.cancel] 响应，就会取消这次退出。退出前会依次询问所有观察者。

{@macro flutter.services.binding.ServicesBinding.requestAppExit}

另请参阅：

- [ServicesBinding.exitApplication]，可调用该函数请求应用退出。

### handleCancelBackGesture

```dart
void handleCancelBackGesture()
```

当一次预测性返回手势被取消（表示不应发生导航）时调用。

被通知该手势 [handleStartBackGesture] 的那个观察者，同样会收到本方法的通知。

目前该方法仅在支持预测性返回功能的 Android 设备上使用。

### handleCommitBackGesture

```dart
void handleCommitBackGesture()
```

当一次预测性返回手势成功完成（表示应弹出当前路由）时调用。

被通知该手势 [handleStartBackGesture] 的那个观察者，同样会收到本方法的通知。如果不存在这样的观察者，就会像非预测性系统返回手势一样触发一次导航弹出（pop）。

目前该方法仅在支持预测性返回功能的 Android 设备上使用。

### handleStartBackGesture

```dart
bool handleStartBackGesture(PredictiveBackEvent backEvent)
```

在一次预测性返回手势开始时调用。

观察者会按注册顺序收到通知，直到有一个返回 true，或所有观察者都已收到通知。如果某个观察者返回 true，那么只有这个观察者会收到该手势后续事件（例如 [handleUpdateBackGestureProgress] 等）的通知。

观察者若能够处理该通知（例如启动一个预测性返回动画）应返回 true，否则返回 false。[PredictiveBackPageTransitionsBuilder] 借助这一机制监听预测性返回手势。

如果所有观察者都通过返回 false 表示自己不处理这次返回手势，那么当 [handleCommitBackGesture] 被调用时，就会像非预测性系统返回手势一样触发一次导航弹出。

目前该方法仅在支持预测性返回功能的 Android 设备上使用。

### handleStatusBarTap

```dart
void handleStatusBarTap()
```

当用户在 iOS 上点击状态栏、以将某个滚动视图滚动到顶部时调用。

该事件通常最多应由一个滚动视图处理，因此该回调的实现方需要相互协调，确定由哪个滚动视图来处理这个事件最为合适。

该回调仅在 iOS 上被调用。[WidgetsBindingObserver] 提供的默认实现不执行任何操作。

另请参阅：

- [Scaffold] 和 [CupertinoPageScaffold]，它们借助该回调实现 iOS 上的滚动到顶部功能。

### handleUpdateBackGestureProgress

```dart
void handleUpdateBackGestureProgress(PredictiveBackEvent backEvent)
```

当一次预测性返回手势发生移动时调用。

被通知该手势 [handleStartBackGesture] 的那个观察者，同样会收到本方法的通知。

目前该方法仅在支持预测性返回功能的 Android 设备上使用。
