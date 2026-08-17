---
title: PlatformDispatcher
slug: PlatformDispatcher-class
---

平台事件分发器单例。

访问宿主操作系统接口的最基础接口。

这是来自平台的平台消息和配置事件的中央入口点。

它暴露了核心调度器 API、输入事件回调、图形绘制 API，以及其他此类核心服务。

它管理应用 [views] 的列表，以及各种平台属性的 [configuration]。

应尽量避免通过 [PlatformDispatcher.instance] 静态引用此单例，而应优先使用绑定来解析依赖，例如 `WidgetsBinding.instance.platformDispatcher`。关于为何推荐这种做法，参阅 [PlatformDispatcher.instance]。

## 构造函数

### _

```dart
PlatformDispatcher._()
```

私有构造函数，因为只有 dart:ui 才应该创建此类的实例。使用 [instance] 访问该单例。

## 静态属性

### instance

无设置器（no setter）
[PlatformDispatcher] 单例。

应尽量避免通过 [PlatformDispatcher.instance] 静态引用此单例，而应优先使用绑定来解析依赖，例如 `WidgetsBinding.instance.platformDispatcher`。

静态访问此对象意味着 Flutter 几乎没有办法在测试中伪造（fake）或模拟（mock）该对象。即便 Dart 提供了一些特殊语言结构来强制遮蔽此类属性，这些机制也只适合在测试中使用，并不适合 Flutter 未来在运行时按需选择合适实现的场景。

唯一不适合使用 `WidgetsBinding.instance.platformDispatcher` 的场景，是在调用 `runApp()` 或 `WidgetsFlutterBinding.instance.ensureInitialized()` 完成绑定初始化之前就需要访问这些 API。在这种情况下，虽然不太理想，但仍有必要静态使用 [PlatformDispatcher.instance] 对象。

## 实例属性

### accessibilityFeatures

无设置器（no setter）
平台可能启用的其他无障碍功能。

### alwaysUse24HourFormat

无设置器（no setter）
指示时间是否应始终以 24 小时制显示的设置。

此选项由 [showTimePicker] 使用。

### brieflyShowPassword

无设置器（no setter）
系统设置中是否启用了在遮蔽文本框中输入时短暂显示字符的功能。

另请参阅：

- [EditableText.obscureText]，设为 `true` 时会隐藏文本框中的文字。

### defaultRouteName

无设置器（no setter）
应用启动时嵌入层请求的路由或路径。

如果没有请求特定路由，此值将为字符串 "`/`"。

## Android

在 Android 上，调用 [`FlutterView.setInitialRoute`](/javadoc/io/flutter/view/FlutterView.html#setInitialRoute-java.lang.String-) 会设置此值。该值必须足够早地设置——即在 Dart 中执行 [runApp] 调用之前——才能对框架产生任何影响。在 `FlutterActivity` 子类的 `createFlutterView` 方法中设置此值是合适的时机。应用的 `AndroidManifest.xml` 文件也必须相应更新，添加合适的 [`<intent-filter>`](https://developer.android.com/guide/topics/manifest/intent-filter-element.html)。

## iOS

在 iOS 上，调用 [`FlutterViewController.setInitialRoute`](/ios-embedder/interface_flutter_view_controller.html#a7f269c2da73312f856d42611cc12a33f) 会设置此值。该值必须足够早地设置——即在 Dart 中执行 [runApp] 调用之前——才能对框架产生任何影响。`application:didFinishLaunchingWithOptions:` 方法是设置此值的合适时机。

另请参阅：

- [Navigator]，一个处理路由的组件。
- [SystemChannels.navigation]，处理来自嵌入层的后续导航请求。

### displays

无设置器（no setter）
当前的显示器列表。

如果它们的配置发生变化，会调用 [onMetricsChanged]。

要获取某个 [FlutterView] 所在的显示器，使用 [FlutterView.display]。

对于副屏和/或没有活动应用窗口的显示器，平台可能会限制应用能获取到的信息。

目前，在 Android 和 Web 上，此集合只会包含当前窗口所在的那个显示器。在 iOS 上，它只会包含手机或平板上的主屏幕。在除 Linux 之外的其他桌面平台上，它只会包含一个具有有效刷新率、但尺寸和设备像素比无效的主显示器。

### engineId

无设置器（no setter）
运行当前 isolate 的引擎的不透明标识符，可在原生代码中用于获取该引擎实例。此标识符在 isolate 运行期间有效。

### frameData

无设置器（no setter）
当前帧对应的 [FrameData] 对象。

### implicitView

无设置器（no setter）
如果平台无法创建窗口，或出于向后兼容的目的，由引擎提供的 [FlutterView]。

如果平台提供了一个隐式 view，可用它来引导框架启动。这在为单视图应用（如带单个显示屏的移动设备）设计的平台上很常见。

应用和库不应依赖此属性一定被设置，因为根据引擎的配置，它可能为空。应改为使用 [View.of] 来查找当前 [BuildContext] 正在绘制到的那个 [FlutterView]。

虽然所引用 [FlutterView] 上的属性可能会变化，但该引用本身保证在应用的整个生命周期内不会改变：如果此属性在启动时为空，它会在应用的整个生命周期内一直保持为空；如果它指向某个特定的 [FlutterView]，它会一直指向同一个 view，直到应用关闭为止（尽管引擎可能会自行决定替换或移除该 view 底层的承载 surface）。

另请参阅：

- [View.of]，用于访问当前的 view。
- [PlatformDispatcher.views]，平台提供的所有 [FlutterView] 的列表。

### initialLifecycleState

无设置器（no setter）
Dart isolate 初始化后立即处于的生命周期状态。

此属性不会随生命周期变化而更新。

它用于在启动时，根据任何已缓冲的生命周期状态事件来初始化 [SchedulerBinding.lifecycleState]。

### letterSpacingOverride

无设置器（no setter）
系统建议在每个字母之间添加的额外间距（以逻辑像素表示）。

可以使用负值使字母之间更靠近。

此值优先于应用层级指定的任何文本字母间距。例如在框架层级，对于 [Text]、[SelectableText] 和 [EditableText] 组件所用的 [TextStyle]，此值会覆盖 [TextStyle.letterSpacing] 的既有值。

如果系统未设置覆盖值，返回空。

如果此值发生变化，会调用 [onMetricsChanged]。

### lineHeightScaleFactorOverride

无设置器（no setter）
系统建议的文本高度，以字号的倍数表示。

此值优先于应用层级指定的任何文本高度。例如在框架层级，对于 [Text]、[SelectableText] 和 [EditableText] 组件所用的 [TextStyle]，此值会覆盖 [TextStyle.height] 和 [StrutStyle.height] 的既有值。

如果系统未设置覆盖值，返回空。

如果此值发生变化，会调用 [onMetricsChanged]。

### locale

无设置器（no setter）
系统报告的设备默认 locale。

它确立了应用在渲染用户界面时，应尽可能遵循的语言和格式约定。

这是用户选择的第一个 locale，也是用户的主 locale（即设备 UI 显示所使用的 locale）。

这等价于 `locales.first`，不同之处在于：如果 [locales] 列表未被设置或为空，此属性会提供一个非空的、未定义的 locale（使用语言标签 "und"）。

### locales

无设置器（no setter）
系统报告的设备完整支持 locale 列表。

它确立了应用在渲染用户界面时，应尽可能遵循的语言和格式约定。

该列表按优先级排序，索引较小的 locale 优先于索引较大的。第一个元素是主 [locale]。

每当此值发生变化时，都会调用 [onLocaleChanged] 回调。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此值变化的一种机制。

### nativeSpellCheckServiceDefined

无设置器（no setter）
当前平台是否支持拼写检查服务。

当请求使用默认拼写检查服务时，[EditableTextState] 会用此选项来定义其 [SpellCheckConfiguration]。

### onAccessibilityFeaturesChanged

无设置器（no setter）
[accessibilityFeatures] 的值发生变化时调用的回调。

框架会在设置此回调时所处的同一个 zone 中调用它。

### onBeginFrame

无设置器（no setter）
任意 view 开始一帧时调用的回调。

此回调用于通知应用：现在是使用 [SceneBuilder] API 和 [FlutterView.render] 方法提供场景的合适时机。

在可能的情况下，此回调由所连接屏幕中 VSync 刷新率最高的硬件 VSync 信号驱动。只有在自上次调用此回调以来，[PlatformDispatcher.scheduleFrame] 已被调用过的情况下，才会调用此回调。

### onDrawFrame

无设置器（no setter）
在 [onBeginFrame] 完成、且微任务队列排空之后，为每一帧调用的回调。

可用它来实现帧渲染的第二阶段，在 [onBeginFrame] 阶段排队的任何延迟工作之后执行。

### onError

无设置器（no setter）
根 isolate 中发生未处理错误时调用的回调。

如果此回调已经处理了该错误，必须返回 `true`；否则必须返回 `false`，此时会按具体平台嵌入层通过 `Settings::unhandled_exception_callback` 配置的方式，使用诸如打印到 stderr 之类的后备机制。

调用此回调之后，VM 或进程可能会退出或变得无响应。对于那些在此回调被调用之前就导致 VM 或进程终止或无响应的异常，此回调不会被调用。

此回调不会因根 isolate 子 isolate 中的错误而被直接调用。创建新 isolate 的程序，必须自行监听这些 isolate 上的错误，并将错误转发给根 isolate。

### onFrameDataChanged

无设置器（no setter）
窗口更新 [FrameData] 时调用的回调。

### onHitTest

无设置器（no setter）
平台想要对某个 [FlutterView] 进行命中测试时调用的回调。

例如，iOS 用它来判断某个手势是否命中了一个 [UIKitView]。

### onKeyData

无设置器（no setter）
按键数据可用时调用的回调。

框架会在设置此回调时所处的同一个 zone 中调用它。

如果该按键事件已被框架处理、不应再继续传播，此回调应返回 `true`。

### onLocaleChanged

无设置器（no setter）
每当 [locale] 值发生变化时调用的回调。

框架会在设置此回调时所处的同一个 zone 中调用它。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此回调何时被调用的一种机制。

### onMetricsChanged

无设置器（no setter）
每当任意 [views] 的 [ViewConfiguration] 发生变化时调用的回调。

例如，当设备旋转，或应用被调整大小（如在 Android 上并排显示多个应用）时，会调用 `onMetricsChanged`。

引擎会在设置此回调时所处的同一个 zone 中调用它。

框架会注册此回调，并相应地更新布局。

另请参阅：

- [WidgetsBindingObserver]，组件层用于注册此调用发生时通知的一种机制。
- [MediaQuery.of]，实现同样目的的更简单机制。

### onPlatformBrightnessChanged

无设置器（no setter）
每当 [platformBrightness] 值发生变化时调用的回调。

框架会在设置此回调时所处的同一个 zone 中调用它。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此回调何时被调用的一种机制。

### onPlatformConfigurationChanged

无设置器（no setter）
平台配置发生变化时调用。

引擎会在设置此回调时所处的同一个 zone 中调用它。

### onPlatformMessage

无设置器（no setter）
已弃用。请改用 [ChannelBuffers.setListener]。

每当此平台分发器收到来自特定平台插件的消息时调用。

`name` 参数决定了消息的发送方是哪个插件。`data` 参数是消息负载，通常是 UTF-8 编码的 JSON，但也可以是任意数据。

消息处理程序必须调用 `callback` 参数给出的函数。如果处理程序不需要响应，应向该回调传入 `null`。

框架会在设置此回调时所处的同一个 zone 中调用它。

### onPointerDataPacket

无设置器（no setter）
指针数据可用时调用的回调。

框架会在设置此回调时所处的同一个 zone 中调用它。

另请参阅：

- [GestureBinding]，管理指针事件的 Flutter 框架类。

### onReportTimings

无设置器（no setter）
用于报告最近栅格化帧的 [FrameTiming] 而调用的回调。

相比直接使用 [onReportTimings]，更推荐使用 [SchedulerBinding.addTimingsCallback]，因为 [SchedulerBinding.addTimingsCallback] 支持注册多个回调。

可以用它来查看应用是否丢帧（通过 [FrameTiming.buildDuration] 和 [FrameTiming.rasterDuration]），或是否存在高延迟（通过 [FrameTiming.totalSpan]）。

与 [Timeline] 不同，这里的计时信息在 release 模式下也可用（此外 profile 和 debug 模式下同样可用）。因此可以用它来监控应用在实际环境中的性能表现。

{@macro dart.ui.TimingsCallback.list}

如果此值为空，不会做任何额外工作。如果此值非空，Flutter 每秒钟花费在报告计时上的时间不到 0.1ms（在 iPhone 6S 上测得）。这 0.1ms 大约是 16ms（60fps 的帧预算）的 0.6%，即每秒约 0.01% 的 CPU 占用。

### onSemanticsActionEvent

无设置器（no setter）
每当用户请求在某个语义节点上执行某个操作时调用的回调。

当用户根据 updateSemantics 提供的语义节点表达出想要执行的操作时，会使用此回调。

框架会在设置此回调时所处的同一个 zone 中调用它。

### onSemanticsEnabledChanged

无设置器（no setter）
[semanticsEnabled] 的值发生变化时调用的回调。

框架会在设置此回调时所处的同一个 zone 中调用它。

### onSystemFontFamilyChanged

无设置器（no setter）
每当 [systemFontFamily] 值发生变化时调用的回调。

框架会在设置此回调时所处的同一个 zone 中调用它。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此回调何时被调用的一种机制。

### onTextScaleFactorChanged

无设置器（no setter）
每当 [textScaleFactor] 值发生变化时调用的回调。

框架会在设置此回调时所处的同一个 zone 中调用它。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此回调何时被调用的一种机制。

### onViewFocusChange

无设置器（no setter）
焦点在各个 [FlutterView] 之间转移后立即调用的回调。

当平台将焦点从一个 [FlutterView] 移动到另一个时，会调用此回调，指明获得焦点的新 view 以及接收焦点的方向。例如，如果焦点沿正向（可能是按下 Tab 键的结果）移动到 ID 为 2 的 [FlutterView]，该回调会收到一个带有 [ViewFocusState.focused] 和 [ViewFocusDirection.forward] 的 [ViewFocusEvent]。

此事件的接收方通常会将焦点移动到 ID 为 2 的 [FlutterView] 内第一个可获得焦点的组件来响应。如果某个 view 沿反向（可能是按下 Shift + Tab 键的结果）接收到焦点，通常会让该 view 内最后一个可获得焦点的组件获得焦点。

平台可能会移除某个 [FlutterView] 的焦点。例如，在 Web 上，浏览器可以将焦点移动到另一个元素，或移动到浏览器内置的 UI 上；在桌面平台上，操作系统可以切换到另一个窗口（例如在 Windows 上使用 Alt + Tab）。在这类场景中，[onViewFocusChange] 会以 [ViewFocusState.unfocused] 和 [ViewFocusDirection.undefined] 被调用。

接收方通常会通过移除应用中所有的焦点指示来响应此事件。

应用也可以调用 [requestViewFocusChange]，以编程方式请求将焦点移动到目标 [FlutterView]。

此回调会在设置它时所处的同一个 zone 中被调用。

另请参阅：

- [requestViewFocusChange]，以编程方式指示平台将焦点移动到另一个 [FlutterView]。
- [ViewFocusState]，查看允许的焦点转换列表。
- [ViewFocusDirection]，查看允许的焦点方向列表。
- [ViewFocusEvent]，提供给此回调的事件对象。

### paragraphSpacingOverride

无设置器（no setter）
系统建议在文本中每个段落之后添加的额外间距（以逻辑像素表示）。

此值优先于应用层级指定的任何文本段落间距。

如果系统未设置覆盖值，返回空。

如果此值发生变化，会调用 [onMetricsChanged]。

### platformBrightness

无设置器（no setter）
指示宿主平台当前亮度模式的设置。如果平台没有偏好设置，[platformBrightness] 默认为 [Brightness.light]。

### semanticsEnabled

无设置器（no setter）
用户是否已请求：当某个 view 的语义内容发生变化时调用 updateSemantics。

每当此值发生变化时，都会调用 [onSemanticsEnabledChanged] 回调。

### supportsShowingSystemContextMenu

无设置器（no setter）
当前平台是否支持显示系统上下文菜单。

[AdaptiveTextSelectionToolbar] 用此选项来决定是显示系统上下文菜单，还是回退使用 Flutter 默认的上下文菜单。

### systemFontFamily

无设置器（no setter）
指示宿主平台当前系统字体的设置。

### textScaleFactor

无设置器（no setter）
系统报告的文本缩放比例。

它确立了根据用户平台偏好，渲染文本时应使用的文本缩放系数。

每当此值发生变化时，都会调用 [onTextScaleFactorChanged] 回调。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此值变化的一种机制。

### views

无设置器（no setter）
当前的 view 列表，包括应用使用的顶层平台窗口。

如果它们的配置发生变化，会调用 [onMetricsChanged]。

### wordSpacingOverride

无设置器（no setter）
系统建议在每段连续空白（即每个单词）之间添加的额外间距（以逻辑像素表示）。

可以使用负值使单词之间更靠近。

此值优先于应用层级指定的任何文本单词间距。例如在框架层级，对于 [Text]、[SelectableText] 和 [EditableText] 组件所用的 [TextStyle]，此值会覆盖 [TextStyle.wordSpacing] 的既有值。

如果系统未设置覆盖值，返回空。

如果此值发生变化，会调用 [onMetricsChanged]。

## 实例方法

### computePlatformResolvedLocale

```dart
Locale? computePlatformResolvedLocale(List<Locale> supportedLocales)
```

执行平台原生的 locale 解析。

不同平台可能返回不同的结果。

如果平台未能解析出 locale，此方法将返回空。

此方法同步返回，是对特定平台 API 的直接调用，不涉及方法通道（method channel）。

### getPersistentIsolateData

```dart
ByteData? getPersistentIsolateData()
```

嵌入层可以指定一份数据，供 isolate 在启动时同步请求。此访问器用于获取该数据。

此数据在整个 Flutter 应用运行期间持久存在，即使 isolate 重启后仍然可用。由于这种生命周期特点，此数据的大小必须保持在最小限度。

如需在嵌入层与 isolate 之间进行异步通信，可以使用平台通道。

### registerBackgroundIsolate

```dart
void registerBackgroundIsolate(RootIsolateToken token)
```

将当前 isolate 注册到 [token] 所标识的 isolate。如果要在后台 isolate 上使用平台通道，此步骤是必需的。

### requestDartPerformanceMode

```dart
void requestDartPerformanceMode(DartPerformanceMode mode)
```

请求 Dart VM 根据所请求的 `performance_mode` 调整垃圾回收的启发式策略。

此操作在 Web 上是空操作。更改性能模式的请求可能会被引擎忽略，也可能不会以可预测的方式生效。

关于各个性能模式的更多信息，参阅 [DartPerformanceMode]。

### requestViewFocusChange

```dart
void requestViewFocusChange({
  required int viewId,
  required ViewFocusState state,
  required ViewFocusDirection direction,
})
```

请求改变 ID 为 [viewId] 的 [FlutterView] 的焦点状态。

如果某个应用想要请求引擎沿正向将焦点移动到 ID 为 1 的 [FlutterView]，应以 [ViewFocusState.focused] 和 [ViewFocusDirection.forward] 调用此方法。

如果目标 view 已经拥有焦点，则无需调用此方法，因为调用不会产生任何效果。

如果请求成功完成，调用此方法会促使引擎调用 [onViewFocusChange]。

另请参阅：

- [onViewFocusChange]，用于订阅 view 焦点变化事件的回调。

### scaleFontSize

```dart
double scaleFontSize(double unscaledFontSize)
```

根据用户的平台偏好，从给定的 `unscaledFontSize` 计算出缩放后的字号。

许多平台允许用户全局缩放文本以提升可读性。给定应用开发者以逻辑像素指定的字号，此方法会将其转换为顾及平台级文本缩放后、用户偏好的字号（同样以逻辑像素表示）。返回值始终为非负数。

如果用户更改了文本缩放偏好（例如在系统设置中），同一个字号输入所对应的缩放值也可能随之改变。可以使用 [onTextScaleFactorChanged] 回调来监控此类变化。

应用通常应使用 [MediaQuery.textScalerOf] 在组件树中获取缩放后的字号，而不是直接调用此方法，这样当文本缩放偏好变化时，应用中的文本才能正确调整大小。

### scheduleFrame

```dart
void scheduleFrame()
```

请求在下一个合适的时机调用 [onBeginFrame] 和 [onDrawFrame] 回调。

另请参阅：

- [SchedulerBinding]，管理帧调度的 Flutter 框架类。
- [scheduleWarmUpFrame]，仅应用于调度预热帧。

### scheduleWarmUpFrame

```dart
void scheduleWarmUpFrame({
  required VoidCallback beginFrame,
  required VoidCallback drawFrame,
})
```

调度一帧尽快运行，而不是等待引擎响应系统的 "Vsync" 信号来请求一帧。

应用可以在启动后立即调用此方法，使第一帧（通常开销较大）能提前几毫秒开始。在其他场景下使用它可能导致意料之外的结果，例如画面撕裂。根据平台和场景的不同，预热帧实际上可能被渲染到屏幕上，也可能不会。

关于预热帧的更多介绍，参阅 [SchedulerBinding.scheduleWarmUpFrame]。

此方法使用提供的回调作为开始帧回调和绘制帧回调，而不是 [onBeginFrame] 和 [onDrawFrame]。

另请参阅：

- [SchedulerBinding.scheduleWarmUpFrame]，使用此方法，并更详细地介绍了预热帧。
- [scheduleFrame]，在下一个合适的时机调度帧，应用于渲染常规帧。

### sendPlatformMessage

```dart
void sendPlatformMessage(
  String name,
  ByteData? data,
  PlatformMessageResponseCallback? callback,
)
```

向特定平台插件发送一条消息。

`name` 参数决定了哪个插件接收该消息。`data` 参数包含消息负载，通常是 UTF-8 编码的 JSON，但也可以是任意数据。如果插件对该消息做出回复，会调用 `callback` 并传入响应。

框架会在调用此方法时所处的同一个 zone 中调用 [callback]。

### sendPortPlatformMessage

```dart
void sendPortPlatformMessage(
  String name,
  ByteData? data,
  int identifier,
  SendPort port,
)
```

通过一个 [SendPort]，向特定平台插件发送一条消息。

此方法与 [sendPlatformMessage] 操作类似，但用于从后台 isolate 发送消息的场景。[port] 参数让 Flutter 知道应将结果发送给哪个 isolate。[name] 参数是通信所在通道的名称。[data] 参数是消息的负载。[identifier] 参数是分配给该消息的一个唯一整数。

### setApplicationLocale

```dart
void setApplicationLocale(Locale locale)
```

在引擎中为应用设置 locale。

框架通常会调用此方法，根据 Flutter 应用实际使用的 locale 来设置它。

### setIsolateDebugName

```dart
void setIsolateDebugName(String name)
```

设置与此平台分发器的根 isolate 关联的调试名称。

通常调试名称是根据 Dart 端口、入口点和源文件自动生成的，例如：`main.dart$main-1234`。

此方法可与 flutter 工具的 `--isolate-filter` 标志结合使用，以调试特定的根 isolate。例如：`flutter attach --isolate-filter=[name]`。注意，这不会重命名根的任何子 isolate。

### setSemanticsTreeEnabled

```dart
void setSemanticsTreeEnabled(bool enabled)
```

通知引擎框架是否正在生成语义树。

只有框架知道何时应该生成语义树，它使用此方法来通知引擎框架是否会生成语义树。

在平台希望启用语义功能的场景中（例如启用了辅助技术时），会通过 [onSemanticsEnabledChanged] 通知框架。

将此值设为 `true` 后，平台应准备好接受通过 [FlutterView.updateSemantics] 发送的语义更新。将此值设为 `false` 后，由于不会再通过 [FlutterView.updateSemantics] 发送任何语义更新，平台可以释放与处理语义相关的任何资源。

在通过 [updateSemantics] 发送更新之前，必须先以 `true` 调用此方法。

### updateSemantics

```dart
void updateSemantics(SemanticsUpdate update)
```

更改此平台分发器保留的语义数据。

如果 [semanticsEnabled] 为 `true`，表示用户已请求每当此平台分发器的语义内容发生变化时都调用此函数。

无论哪种情况，此函数都会释放给定的 update，这意味着该语义更新之后将无法继续使用。

### view

```dart
FlutterView? view({required int id})
```

如果存在给定 ID 对应的 [FlutterView]，则返回它，否则返回空。
