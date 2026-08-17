---
title: SingletonFlutterWindow
slug: SingletonFlutterWindow-class
---

已弃用，将在未来版本的 Flutter 中移除。

弃用此类，是为了给 Flutter 即将支持的多视图、乃至最终多窗口功能做准备。

此类已被拆分为两个类：[FlutterView] 和 [PlatformDispatcher]。[FlutterView] 使应用能够访问特定 view 的功能，而 [PlatformDispatcher] 包含适用于所有 view 的特定平台功能。

此类支撑着全局 [window] 单例，该单例同样已被弃用。关于迁移方案，参阅 [window] 的文档。

另请参阅：

- [FlutterView]，使应用能够访问特定 view 的功能。
- [PlatformDispatcher]，使应用能够访问特定平台的功能。

## 实例属性

### accessibilityFeatures

无设置器（no setter）
平台可能启用的其他无障碍功能。

### alwaysUse24HourFormat

无设置器（no setter）
指示时间是否应始终以 24 小时制显示的设置。

{@macro dart.ui.window.accessorForwardWarning}

此选项由 [showTimePicker] 使用。

### brieflyShowPassword

无设置器（no setter）
系统设置中是否启用了在遮蔽文本框中输入时短暂显示字符的功能。

另请参阅：

- [EditableText.obscureText]，设为 `true` 时会隐藏文本框中的文字。

### defaultRouteName

无设置器（no setter）
应用启动时嵌入层请求的路由或路径。

{@macro dart.ui.window.accessorForwardWarning}

如果没有请求特定路由，此值将为字符串 "`/`"。

## Android

在 Android 上，可以通过 [FlutterActivity](/javadoc/io/flutter/embedding/android/FlutterActivity.html) intent builder 的 [initialRoute](/javadoc/io/flutter/embedding/android/FlutterActivity.NewEngineIntentBuilder.html#initialRoute-java.lang.String-) 方法设置初始路由。

对于独立引擎，参阅 https://docs.flutter.dev/development/add-to-app/android/add-flutter-screen#initial-route-with-a-cached-engine。

## iOS

在 iOS 上，可以使用 [`FlutterViewController.setInitialRoute`](/ios-embedder/interface_flutter_view_controller.html#a7f269c2da73312f856d42611cc12a33f) 初始化方法设置初始路由。

对于独立引擎，参阅 https://docs.flutter.dev/development/add-to-app/ios/add-flutter-screen#route。

另请参阅：

- [Navigator]，一个处理路由的组件。
- [SystemChannels.navigation]，处理来自嵌入层的后续导航请求。

### frameData

无设置器（no setter）
当前帧对应的 [FrameData] 对象。

### initialLifecycleState

无设置器（no setter）
Dart isolate 初始化后立即处于的生命周期状态。

{@macro dart.ui.window.accessorForwardWarning}

此属性不会随生命周期变化而更新。

它用于在启动时，根据任何已缓冲的生命周期状态事件来初始化 [SchedulerBinding.lifecycleState]。

### locale

无设置器（no setter）
系统报告的设备默认 locale。

{@template dart.ui.window.accessorForwardWarning}
访问此值返回的是 [PlatformDispatcher] 单例中包含的值，因此不应从这里获取它，而应考虑改从 `WidgetsBinding.instance.platformDispatcher` 获取（如果 `WidgetsBinding` 不可用，则从 [PlatformDispatcher.instance] 获取）。此值之所以转发到 [PlatformDispatcher]，是为了给只使用单个主窗口的应用提供便利。
{@endtemplate}

它确立了 window 在渲染用户界面时应尽可能遵循的语言和格式约定。

这是用户选择的第一个 locale，也是用户的主 locale（即设备 UI 显示所使用的 locale）。

这等价于 `locales.first`；如果 [locales] 列表未被设置或为空，会提供一个非空的空 locale。

### locales

无设置器（no setter）
系统报告的设备完整支持 locale 列表。

{@macro dart.ui.window.accessorForwardWarning}

它确立了 window 在渲染用户界面时应尽可能遵循的语言和格式约定。

该列表按优先级排序，索引较小的 locale 优先于索引较大的。第一个元素是主 [locale]。

每当此值发生变化时，都会调用 [onLocaleChanged] 回调。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此值变化的一种机制。

### nativeSpellCheckServiceDefined

无设置器（no setter）
当前平台是否支持拼写检查服务。

{@macro dart.ui.window.accessorForwardWarning}

当启用拼写检查、但未指定拼写检查服务时，[EditableTextState] 会用此选项来定义其 [SpellCheckConfiguration]。

### onAccessibilityFeaturesChanged

无设置器（no setter）
[accessibilityFeatures] 的值发生变化时调用的回调。

{@macro dart.ui.window.accessorForwardWarning}

框架会在设置此回调时所处的同一个 zone 中调用它。

### onBeginFrame

无设置器（no setter）
用于通知 window：现在是使用 [SceneBuilder] API 和 [render] 方法提供场景的合适时机的回调。

{@macro dart.ui.window.accessorForwardWarning}

在可能的情况下，此回调由硬件 VSync 信号驱动。只有在自上次调用此回调以来，[scheduleFrame] 已被调用过的情况下，才会调用此回调。

[onDrawFrame] 回调会在 [onBeginFrame] 之后、在排空 [onBeginFrame] 处理程序排队的任何微任务（例如任何 [Future] 的完成）之后立即被调用。

框架会在设置此回调时所处的同一个 zone 中调用它。

另请参阅：

- [SchedulerBinding]，管理帧调度的 Flutter 框架类。
- [RendererBinding]，管理布局和绘制的 Flutter 框架类。

### onDrawFrame

无设置器（no setter）
在 [onBeginFrame] 完成、且微任务队列排空之后，为每一帧调用的回调。

{@macro dart.ui.window.accessorForwardWarning}

可用它来实现帧渲染的第二阶段，在 [onBeginFrame] 阶段排队的任何延迟工作之后执行。

框架会在设置此回调时所处的同一个 zone 中调用它。

另请参阅：

- [SchedulerBinding]，管理帧调度的 Flutter 框架类。
- [RendererBinding]，管理布局和绘制的 Flutter 框架类。

### onFrameDataChanged

无设置器（no setter）
window 更新 [FrameData] 时调用的回调。

### onKeyData

无设置器（no setter）
按键数据可用时调用的回调。

框架会在设置此回调时所处的同一个 zone 中调用它。

### onLocaleChanged

无设置器（no setter）
每当 [locale] 值发生变化时调用的回调。

{@macro dart.ui.window.accessorForwardWarning}

框架会在设置此回调时所处的同一个 zone 中调用它。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此回调何时被调用的一种机制。

### onMetricsChanged

无设置器（no setter）
每当 [devicePixelRatio]、[physicalSize]、[padding]、[viewInsets]、[PlatformDispatcher.views] 或 [systemGestureInsets] 的值发生变化时调用的回调。

{@macro dart.ui.window.accessorForwardWarning}

使用 Flutter 框架时，[MediaQuery] 组件暴露了这些度量信息的大部分内容。通过 [MediaQuery.of] 获取它们，可以让框架自动重建依赖它们的组件，而不必自行管理 [onMetricsChanged] 回调。

更多信息参阅 [PlatformDispatcher.onMetricsChanged]。

### onPlatformBrightnessChanged

无设置器（no setter）
每当 [platformBrightness] 值发生变化时调用的回调。

{@macro dart.ui.window.accessorForwardWarning}

框架会在设置此回调时所处的同一个 zone 中调用它。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此回调何时被调用的一种机制。

### onPlatformMessage

无设置器（no setter）
已弃用。请改用 [ChannelBuffers.setListener]。

每当此 window 收到来自特定平台插件的消息时调用。

{@macro dart.ui.window.accessorForwardWarning}

`name` 参数决定了消息的发送方是哪个插件。`data` 参数是消息负载，通常是 UTF-8 编码的 JSON，但也可以是任意数据。

消息处理程序必须调用 `callback` 参数给出的函数。如果处理程序不需要响应，应向该回调传入 `null`。

框架会在设置此回调时所处的同一个 zone 中调用它。

### onPointerDataPacket

无设置器（no setter）
指针数据可用时调用的回调。

{@macro dart.ui.window.accessorForwardWarning}

框架会在设置此回调时所处的同一个 zone 中调用它。

另请参阅：

- [GestureBinding]，管理指针事件的 Flutter 框架类。

### onReportTimings

无设置器（no setter）
用于报告最近栅格化帧的 [FrameTiming] 而调用的回调。

{@macro dart.ui.window.accessorForwardWarning}

相比直接使用 [PlatformDispatcher.onReportTimings]，更推荐使用 [SchedulerBinding.addTimingsCallback]，因为 [SchedulerBinding.addTimingsCallback] 支持注册多个回调。

可以用它来查看 window 是否丢帧（通过 [FrameTiming.buildDuration] 和 [FrameTiming.rasterDuration]），或是否存在高延迟（通过 [FrameTiming.totalSpan]）。

与 [Timeline] 不同，这里的计时信息在 release 模式下也可用（此外 profile 和 debug 模式下同样可用）。因此可以用它来监控应用在实际环境中的性能表现。

{@macro dart.ui.TimingsCallback.list}

如果此值为空，不会做任何额外工作。如果此值非空，Flutter 每秒钟花费在报告计时上的时间不到 0.1ms（在 iPhone 6S 上测得）。这 0.1ms 大约是 16ms（60fps 的帧预算）的 0.6%，即每秒约 0.01% 的 CPU 占用。

### onSemanticsEnabledChanged

无设置器（no setter）
[semanticsEnabled] 的值发生变化时调用的回调。

{@macro dart.ui.window.accessorForwardWarning}

框架会在设置此回调时所处的同一个 zone 中调用它。

### onSystemFontFamilyChanged

无设置器（no setter）
每当 [systemFontFamily] 值发生变化时调用的回调。

{@macro dart.ui.window.accessorForwardWarning}

框架会在设置此回调时所处的同一个 zone 中调用它。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此回调何时被调用的一种机制。

### onTextScaleFactorChanged

无设置器（no setter）
每当 [textScaleFactor] 值发生变化时调用的回调。

{@macro dart.ui.window.accessorForwardWarning}

框架会在设置此回调时所处的同一个 zone 中调用它。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此回调何时被调用的一种机制。

### platformBrightness

无设置器（no setter）
指示宿主平台当前亮度模式的设置。

{@macro dart.ui.window.accessorForwardWarning}

如果平台没有偏好设置，[platformBrightness] 默认为 [Brightness.light]。

### semanticsEnabled

无设置器（no setter）
用户是否已请求：当 window 的语义内容发生变化时调用 [updateSemantics]。

{@macro dart.ui.window.accessorForwardWarning}

每当此值发生变化时，都会调用 [onSemanticsEnabledChanged] 回调。

### supportsShowingSystemContextMenu

无设置器（no setter）
当前平台是否支持显示系统上下文菜单。

[AdaptiveTextSelectionToolbar] 用此选项来决定是显示系统上下文菜单，还是回退使用 Flutter 默认的上下文菜单。

### systemFontFamily

无设置器（no setter）
指示宿主平台系统字体的设置。

{@macro dart.ui.window.accessorForwardWarning}

### textScaleFactor

无设置器（no setter）
系统报告的文本缩放比例。

{@macro dart.ui.window.accessorForwardWarning}

它确立了根据用户平台偏好，渲染文本时应使用的文本缩放系数。

每当此值发生变化时，都会调用 [onTextScaleFactorChanged] 回调。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此值变化的一种机制。

## 实例方法

### computePlatformResolvedLocale

```dart
Locale? computePlatformResolvedLocale(List<Locale> supportedLocales)
```

执行平台原生的 locale 解析。

不同平台可能返回不同的结果。

如果平台未能解析出 locale，此方法将返回空。

此方法同步返回，是对特定平台 API 的直接调用，不涉及方法通道（method channel）。

### scheduleFrame

```dart
void scheduleFrame()
```

请求在下一个合适的时机调用 [onBeginFrame] 和 [onDrawFrame] 回调。

{@template dart.ui.window.functionForwardWarning}
调用此函数会将调用转发给 [PlatformDispatcher] 单例上的同名函数，因此不应在这里调用它，而应考虑改在 `WidgetsBinding.instance.platformDispatcher` 上调用（如果 `WidgetsBinding` 不可用，则在 [PlatformDispatcher.instance] 上调用）。此函数之所以转发到 [PlatformDispatcher]，是为了给只使用单个主窗口的应用提供便利。
{@endtemplate}

另请参阅：

- [SchedulerBinding]，管理帧调度的 Flutter 框架类。

### sendPlatformMessage

```dart
void sendPlatformMessage(
  String name,
  ByteData? data,
  PlatformMessageResponseCallback? callback,
)
```

向特定平台插件发送一条消息。

{@macro dart.ui.window.functionForwardWarning}

`name` 参数决定了哪个插件接收该消息。`data` 参数包含消息负载，通常是 UTF-8 编码的 JSON，但也可以是任意数据。如果插件对该消息做出回复，会调用 `callback` 并传入响应。

框架会在调用此方法时所处的同一个 zone 中调用 [callback]。

### setIsolateDebugName

```dart
void setIsolateDebugName(String name)
```

设置与此平台分发器的根 isolate 关联的调试名称。

{@macro dart.ui.window.accessorForwardWarning}

通常调试名称是根据 Dart 端口、入口点和源文件自动生成的，例如：`main.dart$main-1234`。

此方法可与 flutter 工具的 `--isolate-filter` 标志结合使用，以调试特定的根 isolate。例如：`flutter attach --isolate-filter=[name]`。注意，这不会重命名根的任何子 isolate。
