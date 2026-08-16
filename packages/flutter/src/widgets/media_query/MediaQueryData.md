---
title: MediaQueryData
slug: MediaQueryData-class
---

关于一块媒体（例如一个窗口）的信息。

例如，[MediaQueryData.size] 属性包含当前窗口的宽度和高度。

要获取 [MediaQueryData] 中的单个属性，建议优先使用 [MediaQuery] 中针对特定属性的函数，而不是获取整个 [MediaQueryData] 再访问其成员。
{@macro flutter.widgets.media_query.MediaQuery.useSpecific}

要获取给定 [BuildContext] 对应的完整当前 [MediaQueryData]，请使用 [MediaQuery.of] 函数。如果你打算使用 [copyWith] 来生成一份更新了某个属性的 [MediaQueryData] 副本，这会很有用。

## Insets and Padding

![A diagram of padding, viewInsets, and viewPadding in correlation with each other](https://flutter.github.io/assets-for-api-docs/assets/widgets/media_query.png)

这张图展示了 [padding] 与 [viewPadding]、[viewInsets] 之间的关系，图中展示的是最简单的配置——即两者之间的差值。当 viewInsets 超过 viewPadding 时（例如软键盘弹出时），padding 会变为零，而不是负值。因此，padding 的计算方式为 `max(0.0, viewPadding - viewInsets)`。

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/widgets/window_padding.mp4}

在这张图中，黑色区域代表应用无法在其上绘制的系统 UI。红色区域代表视图内边距（view padding），应用可能无法在该区域内检测手势，也可能不希望在其中绘制内容。灰色区域代表系统键盘，当键盘可见时会覆盖底部的视图内边距。

MediaQueryData 包含三个 [EdgeInsets] 值：[padding]、[viewPadding] 和 [viewInsets]。这些值反映了设备的配置情况，供组件使用，组件也可以选择性地消费这些内边距来定位内容。padding 值定义的是那些可能不完全可见的区域，例如 iPhone X 上的显示"刘海"。viewInsets 值定义的是那些完全不可见的区域，通常是因为被设备的键盘遮挡。与 viewInsets 类似，viewPadding 不区分可能被遮挡的区域。例如，通过使用 viewPadding 属性，无论键盘是否正在显示，padding 都会遵从 iPhone 的"安全区域"。

{@youtube 560 315 https://www.youtube.com/watch?v=ceCo8U0XHqw}

viewInsets 和 viewPadding 是相互独立的值，它们都是从 MediaQuery 组件边界的边缘开始测量的。这两者共同决定了 [padding] 属性。由 [WidgetsApp] 创建的顶层 MediaQuery 的边界，与包含应用的窗口边界相同。

如果组件的布局会消费 [viewInsets]、[viewPadding] 或 [padding] 所定义的空间，就应该用一个二级 MediaQuery 组件包裹其子组件，并将这些属性按相同的量减小。[removePadding]、[removeViewPadding] 和 [removeViewInsets] 这几个方法对此很有用。

另请参阅：

- [Scaffold]、[SafeArea]、[CupertinoTabScaffold] 和 [CupertinoPageScaffold]，它们都会参考 [padding]、[viewPadding] 和 [viewInsets]。

## 构造函数

### new

```dart
const MediaQueryData({
  Size size = Size.zero,
  double devicePixelRatio = 1.0,
  @Deprecated(
    'Use textScaler instead. '
    'Use of textScaleFactor was deprecated in preparation for the upcoming nonlinear text scaling support. '
    'This feature was deprecated after v3.12.0-2.0.pre.',
  )
  double textScaleFactor = 1.0,
  TextScaler textScaler = _kUnspecifiedTextScaler,
  Brightness platformBrightness = Brightness.light,
  EdgeInsets padding = EdgeInsets.zero,
  EdgeInsets viewInsets = EdgeInsets.zero,
  EdgeInsets systemGestureInsets = EdgeInsets.zero,
  EdgeInsets viewPadding = EdgeInsets.zero,
  bool alwaysUse24HourFormat = false,
  bool accessibleNavigation = false,
  bool invertColors = false,
  bool highContrast = false,
  bool onOffSwitchLabels = false,
  bool disableAnimations = false,
  bool boldText = false,
  bool supportsAnnounce = false,
  NavigationMode navigationMode = NavigationMode.traditional,
  DeviceGestureSettings gestureSettings = const DeviceGestureSettings(
    touchSlop: kTouchSlop,
  ),
  List<ui.DisplayFeature> displayFeatures = const <ui.DisplayFeature>[],
  bool supportsShowingSystemContextMenu = false,
  double? lineHeightScaleFactorOverride,
  double? letterSpacingOverride,
  double? wordSpacingOverride,
  double? paragraphSpacingOverride,
  BorderRadius? displayCornerRadii,
})
```

使用显式指定的值创建媒体查询数据。

在典型的应用中，很少需要直接调用这个构造函数。可以考虑使用 [MediaQueryData.fromView] 基于 [dart:ui.FlutterView] 创建数据，或使用 [MediaQueryData.copyWith] 基于某个基础的 [MediaQueryData] 创建一份更新了属性的新副本。

### fromView

```dart
MediaQueryData.fromView(ui.FlutterView view, {MediaQueryData? platformData})
```

基于给定的 `view` 为 [MediaQuery] 创建数据。

如果提供了 `platformData`，它会用于填充新创建的 [MediaQueryData] 中与平台相关的部分。如果 `platformData` 为 null，则会参考 `view` 的 [PlatformDispatcher] 来构造平台相关的数据。

直接暴露在 [FlutterView] 上的数据被视为与视图相关。仅通过 [FlutterView.platformDispatcher] 属性暴露的数据被视为与平台相关。

调用此方法的调用方应确保同时注册相应的通知，以便在用于构造 [MediaQueryData] 的任何数据发生变化时能够更新它。需要留意的通知包括：

- [WidgetsBindingObserver.didChangeMetrics] 或 [dart:ui.PlatformDispatcher.onMetricsChanged]，
- [WidgetsBindingObserver.didChangeAccessibilityFeatures] 或 [dart:ui.PlatformDispatcher.onAccessibilityFeaturesChanged]，
- [WidgetsBindingObserver.didChangeTextScaleFactor] 或 [dart:ui.PlatformDispatcher.onTextScaleFactorChanged]，
- [WidgetsBindingObserver.didChangePlatformBrightness] 或 [dart:ui.PlatformDispatcher.onPlatformBrightnessChanged]。

最后三个通知仅在未提供 `platformData` 时才相关。如果提供了 `platformData`，调用方应确保在其发生变化时再次调用此方法，以保持构造出的 [MediaQueryData] 是最新的。

一般来说，从组件中获取 [MediaQueryData] 的恰当方式是使用 [MediaQuery.of] 及其相关的"...Of"方法。这个 `fromView` 构造函数主要用于框架自身的实现中。

另请参阅：

- [MediaQuery.fromView]，它会根据提供的 [FlutterView] 构造 [MediaQueryData]，将其提供给后代组件，并设置好相应的通知监听器以保持数据更新。

### fromWindow

```dart
MediaQueryData.fromWindow(ui.FlutterView window)
```

已弃用。请改用 [MediaQueryData.fromView]。

这个构造函数是基于单一窗口的假设运作的。为了准备迎接 Flutter 即将推出的多窗口支持，它已被弃用。

## 实例属性

### accessibleNavigation

用户是否正在使用 TalkBack 或 VoiceOver 等无障碍服务与应用交互。

当此设置为 true 时，超时之类的功能应被禁用，或将最短持续时间调大。

另请参阅：

- [dart:ui.PlatformDispatcher.accessibilityFeatures]，该设置的来源。

### alwaysUse24HourFormat

格式化时间时是否使用 24 小时制。

此标志的行为在各平台上有所不同：

- 在 Android 上，此标志直接来自名为"使用 24 小时格式"的用户设置。它适用于应用所使用的任何区域设置，无论是系统级区域设置，还是应用设置的自定义区域设置。
- 在 iOS 上，当用户设置中的"24 小时制"被启用，或者系统级区域设置默认使用 24 小时格式时，此标志会被设为 true。
- 在 macOS 上，此标志反映当前系统区域设置的时间格式，其中包含"系统设置"中"24 小时制"这一偏好设置。与 iOS 一样，这仅对系统区域设置生效；传递给应用的自定义区域设置会忽略这个 24 小时制偏好。
- 在 Windows 上，此标志派生自"区域"设置中用户的"短时间"格式；当配置的格式使用 24 小时制模式时，该标志为 true。
- 在 Linux 上，此标志反映桌面环境的时钟格式设置（如果可用），例如 GNOME 上的 `org.gnome.desktop.interface.clock-format`。在没有此类设置的桌面环境中，默认为 true（24 小时制）。
- 在 Web 上，此标志始终为 false。Flutter Web 引擎目前不会根据浏览器的区域设置来填充此值，尽管浏览器通过 `Intl.DateTimeFormat.resolvedOptions().hourCycle` 暴露了首选的小时制。

### boldText

平台是否要求以粗体字重绘制文本。

另请参阅：

- [dart:ui.PlatformDispatcher.accessibilityFeatures]，该设置的来源。

### devicePixelRatio

所在 [FlutterView] 中，每个逻辑像素对应的设备像素数。这个数字可能不是 2 的幂，甚至可能不是整数。例如，Nexus 6 的设备像素比为 3.5。

这个属性通常只是信息性的。覆盖此属性并不会重新缩放应用，因为 Flutter 框架及其渲染管线通常不会读取这个值。

### disableAnimations

平台是否要求尽可能禁用或减少动画。

这对应于 Android 的"移除动画"无障碍设置。

在 iOS 上，减弱动态效果是通过 [dart:ui.AccessibilityFeatures.reduceMotion] 单独暴露的，不会设置此标志。

这个值直接通过 [SemanticsBinding.disableAnimations] 从引擎读取。因此，它会被诸如 [AnimationController] 之类的框架级动画 API 使用，无法通过 [MediaQuery] 覆盖。

在 [MediaQuery] 组件中手动覆盖此值不会影响框架动画（例如由 [AnimationController] 驱动的动画）。不过，这对测试，或者对显式读取 [MediaQueryData.disableAnimations] 的自定义组件仍然有用。

在实现自定义的显式动画时，应检查此属性并相应调整行为（例如，当其为 true 时缩短时长或跳过非必要的动画）。

另请参阅：

- [AnimationController]，它会根据此设置调整播放行为。
- [AnimationBehavior]，它定义了此设置生效时动画的行为方式。
- [dart:ui.AccessibilityFeatures.disableAnimations]，平台提供的底层原始标志。
- [dart:ui.PlatformDispatcher.accessibilityFeatures]，该设置的来源。

### displayCornerRadii

以逻辑像素表示的显示屏圆角半径。

目前只在 Android API 31 及以上版本上会被填充。在更早的 Android 版本、iOS 及其他平台上，此值为 `null`。

另请参阅：

- [FlutterView.displayCornerRadii]，以物理像素返回显示屏圆角半径。

### displayFeatures

{@macro dart.ui.ViewConfiguration.displayFeatures}

另请参阅：

- [dart:ui.DisplayFeatureType]，列出了不同类型的显示特性，并说明了它们之间的区别。
- [dart:ui.DisplayFeatureState]，列出了折叠特性（[dart:ui.DisplayFeatureType.fold] 和 [dart:ui.DisplayFeatureType.hinge]）可能的状态。

### gestureSettings

此媒体查询所派生自的视图的手势设置。

其中包含针对手势行为的平台特定配置，例如触摸容差（touch slop）。在配置手势行为时，应优先使用这些设置，而不是框架常量。

### highContrast

平台是否要求前景内容与背景内容之间保持高对比度。

在 iOS 上，这对应于"设置 -> 辅助功能"中的"增强对比度"设置。在 Android 上，这对应于"高对比度文本"或类似的无障碍设置。

此标志表明操作系统已经在执行高对比度调整，或期望应用调整其调色板以满足更高的无障碍标准。

在 [MediaQuery] 覆盖中手动修改此值不会自动触发 [MaterialApp] 中的主题切换。相反，[MaterialApp] 会使用这个值来决定是使用 [MaterialApp.highContrastTheme] 还是 [MaterialApp.highContrastDarkTheme]。

目前此标志只会在运行 iOS 13 及以上版本的 iOS 设备，以及运行 API 34 及以上版本的 Android 设备上更新。

### invertColors

操作系统当前是否正在对平台颜色进行反转。

此标志表明底层操作系统已经在屏幕级别执行全局颜色反转。这并不意味着 Flutter 框架会自动反转自身的布局绘制。

相反，此标志让应用能够对这种反转作出响应。例如，可以有选择地对图片、地图或视频播放内容再次反转，使其呈现自然的颜色，而不是像底片一样的效果。

目前此标志只会在 iOS 设备上更新。

另请参阅：

- [dart:ui.PlatformDispatcher.accessibilityFeatures]，该设置的来源。

### letterSpacingOverride

覆盖文本中每个字母之间要添加的间距（以逻辑像素为单位）。

可以使用负值让字母之间更靠近。

当平台没有为文本字母间距设置覆盖值时，返回 `null`。

另请参阅：

- [Text]、[SelectableText] 和 [EditableText]，它们的 [TextStyle.letterSpacing] 都会被 [letterSpacingOverride] 覆盖。

### lineHeightScaleFactorOverride

覆盖文本的行高，以字体大小的倍数表示。

当平台没有为文本行高设置覆盖值时，返回 `null`。

另请参阅：

- [Text]、[SelectableText] 和 [EditableText]，它们的 [TextStyle.height] 和 [StrutStyle.height] 都会被 [lineHeightScaleFactorOverride] 覆盖。

### navigationMode

描述平台所要求的导航模式。

有些用户界面更适合使用方向键（DPAD）或箭头键进行导航，对于这些界面，某些组件需要以不同方式处理这些方向性事件。为了知道何时该这样做，这些组件会查找其上下文中生效的导航模式。

例如，在电视界面中，应设置 [NavigationMode.directional]，这样就可以使用方向键上的 DPAD 从文本输入框移开焦点，进行方向导航。相比之下，在 [navigationMode] 设为 [NavigationMode.traditional] 的常规桌面应用中，箭头键用于移动光标，而不是移开焦点。

[NavigationMode] 的取值表明了组件子树中，那些对此敏感的组件应使用的导航类型。

### onOffSwitchLabels

用户是否通过"设置 -> 辅助功能 -> 显示与文字大小 -> 开/关标签"要求在 iOS 的开关控件内部显示开/关标签。

另请参阅：

- [dart:ui.PlatformDispatcher.accessibilityFeatures]，该设置的来源。

### orientation

无 setter
媒体的方向（例如设备处于横屏模式还是竖屏模式）。

### padding

显示屏中被系统 UI 部分遮挡的区域，通常是硬件显示屏的"刘海"或系统状态栏。

如果你消费了这个内边距（例如构建了一个组件，在其布局中包裹或考虑了这个内边距，使得子组件不再暴露于这个内边距之下），就应该通过使用 [MediaQuery.removePadding] 工厂方法插入一个新的 [MediaQuery] 组件，为组件树中后续的后代组件移除这个内边距。

Padding 是根据 [viewInsets] 和 [viewPadding] 的值推算出来的。

{@youtube 560 315 https://www.youtube.com/watch?v=ceCo8U0XHqw}

另请参阅：

- [FlutterView]，其中提供了关于此属性的一些额外细节，以及它与 [viewInsets] 和 [viewPadding] 的关系。
- [SafeArea]，一个通过 [Padding] 组件消费此内边距，并自动从其子组件的 [MediaQuery] 中移除该内边距的组件。

### paragraphSpacingOverride

覆盖文本中每个段落之后要添加的间距（以逻辑像素为单位）。

当平台没有为文本段落间距设置覆盖值时，返回 `null`。

### platformBrightness

宿主平台当前的亮度模式。

例如，从 Android Pie 开始，省电模式会要求所有应用以"深色模式"进行渲染。

并非所有平台都支持亮度模式这个概念。不支持的平台会在此属性中报告 [Brightness.light]。

另请参阅：

- [MediaQuery.platformBrightnessOf]，一个用于查找并依赖某个 [BuildContext] 所定义的 platformBrightness 的方法。

### size

以逻辑像素表示的媒体尺寸（例如屏幕的尺寸）。

逻辑像素在不同设备上的视觉大小大致相同。物理像素是设备上实际硬件像素的大小。每个逻辑像素对应的物理像素数由 [devicePixelRatio] 描述。

建议使用 [MediaQuery.sizeOf] 而不是 [MediaQuery.of]`.size` 来获取尺寸，因为前者只会在 [size] 变化时发出通知，而后者会在任何 [MediaQueryData] 变化时都发出通知。

对于绘制在 [Overlay] 中的组件，不要假定 [Overlay] 的尺寸就是 [MediaQuery] 的尺寸。嵌套的 overlay 可以有不同的尺寸。

## Troubleshooting

缓存 `MediaQuery.sizeOf(context)` 返回的尺寸并在之后使用，被认为是一种不良实践。这会使应用无法正常响应，并可能导致意外行为。

例如，在启动过程中，尤其是在发布模式下，第一次返回的尺寸可能是 [Size.zero]。当原生平台报告实际分辨率后，这个尺寸会被更新。使用 [MediaQuery.sizeOf] 能确保尺寸变化时，任何依赖该尺寸的组件都会自动重建。

参见[创建响应式和自适应应用](https://docs.flutter.dev/ui/adaptive-responsive)一文，了解相关介绍。

另请参阅：

- [FlutterView.physicalSize]，以物理像素返回视图的尺寸。
- [FlutterView.display]，返回诸如尺寸、刷新率等显示信息。
- [MediaQuery.sizeOf]，一个用于查找并依赖某个 [BuildContext] 所定义的尺寸的方法。

### supportsAnnounce

当前平台是否支持无障碍朗读（announcement，例如 [SemanticsService.sendAnnouncement]）。

在底层平台已弃用或不支持朗读功能的平台上，返回 `false`。

在通常支持此类朗读、且不被视为不建议使用的平台上（如 iOS、Web 等），返回 `true`。

另请参阅：

- [dart:ui.PlatformDispatcher.accessibilityFeatures]，该设置的来源。

### supportsShowingSystemContextMenu

是否支持显示系统上下文菜单。

例如，在 iOS 16.0 及以上版本中，为了避免在按下"粘贴"按钮时出现 iOS 剪贴板访问提示，可能会显示系统文本选择上下文菜单，而不是 Flutter 绘制的上下文菜单。

另请参阅：

- [SystemContextMenuController] 和 [SystemContextMenu]，在此标志表明支持系统上下文菜单时，可用于显示它。

### systemGestureInsets

显示屏边缘处，系统会消费某些输入事件并阻止这些事件传递给应用的区域。

从 Android Q 开始，在 [systemGestureInsets] 区域内开始的简单滑动手势会被系统用于页面导航，可能不会被传递给应用。以长按开始的点按和滑动手势会被传递给应用，但在 [systemGestureInsets] 所定义的区域内开始的简单按下-拖动-释放滑动手势可能不会。

应用应避免在系统手势内边距区域内放置手势检测器。应用可以随意在这个区域内放置视觉元素。

目前，只有在版本 Q 及以上的 Android 上，才会将此属性设置为非默认值。

{@tool dartpad}
对于可能会部署在启用了完整手势导航功能的 Android Q 设备上的应用，可以将 [systemGestureInsets] 与 [Padding] 配合使用，避免 [Slider] 的左右边缘出现在系统手势导航所保留的区域内。

默认情况下，[Slider] 会扩展以填满可用宽度。因此，我们对左右两侧进行内边距填充。

** See code in examples/api/lib/widgets/media_query/media_query_data.system_gesture_insets.0.dart **
{@end-tool}

### textScaleFactor

无 setter
已弃用。将在未来的 Flutter 版本中移除。请改用 [textScaler]。

每个逻辑像素对应的字体像素数。

例如，如果文本缩放比例为 1.5，文本将比指定的字体大小大 50%。

另请参阅：

- [MediaQuery.textScaleFactorOf]，一个用于查找并依赖某个 [BuildContext] 所定义的 textScaleFactor 的方法。

### textScaler

无 setter
用于对文本内容进行布局的字体缩放策略。

如果这个 [MediaQueryData] 是通过 [MediaQueryData.fromView] 构造函数创建的，此属性反映的是平台首选的文本缩放策略，并且会随用户在操作系统无障碍设置中更改缩放比例而变化。

另请参阅：

- [MediaQuery.textScalerOf]，一个用于查找并依赖某个 [BuildContext] 所定义的 [textScaler] 的方法。
- [TextPainter]，一个用于对文本进行布局和绘制的类。

### viewInsets

显示屏中被系统 UI 完全遮挡的区域，通常是被设备的键盘遮挡。

当移动设备的键盘可见时，`viewInsets.bottom` 对应键盘的顶部。

这个值与 [padding] 和 [viewPadding] 相互独立。viewPadding 是从 [MediaQuery] 组件边界的边缘开始测量的。Padding 是根据 viewPadding 和 viewInsets 计算得出的。由 [WidgetsApp] 创建的顶层 MediaQuery 的边界，与包含应用的窗口（通常是移动设备屏幕）边界相同。

{@youtube 560 315 https://www.youtube.com/watch?v=ceCo8U0XHqw}

另请参阅：

- [FlutterView]，其中提供了关于此属性的一些额外细节，以及它与 [padding] 和 [viewPadding] 的关系。

### viewPadding

显示屏中被系统 UI 部分遮挡的区域，通常是硬件显示屏的"刘海"或系统状态栏。

无论系统是否在屏幕的同一物理区域报告了其他遮挡，此值都保持不变。例如，屏幕底部的软键盘可能会覆盖并消费与底部内边距相同的区域，但不会影响这个值。

这个值与 [padding] 和 [viewInsets] 相互独立：它们的值都是从 [MediaQuery] 组件边界的边缘开始测量的。由 [WidgetsApp] 创建的顶层 MediaQuery 的边界，与包含应用的窗口边界相同。在移动设备上，这通常就是整个屏幕。

{@youtube 560 315 https://www.youtube.com/watch?v=ceCo8U0XHqw}

另请参阅：

- [FlutterView]，其中提供了关于此属性的一些额外细节，以及它与 [padding] 和 [viewInsets] 的关系。

### wordSpacingOverride

覆盖文本中每处空白序列（即每个词之间）要添加的间距（以逻辑像素为单位）。

可以使用负值让词与词之间更靠近。

当平台没有为文本词间距设置覆盖值时，返回 `null`。

另请参阅：

- [Text]、[SelectableText] 和 [EditableText]，它们的 [TextStyle.wordSpacing] 都会被 [wordSpacingOverride] 覆盖。

## 实例方法

### applyDisplayCornerRadii

```dart
MediaQueryData applyDisplayCornerRadii(
  BorderRadius? displayCornerRadii,
)
```

创建这份媒体查询数据的副本，并用给定的值替换 `displayCornerRadii`。

如果参数为 null（默认值），则返回的 [MediaQueryData] 会将 `displayCornerRadii` 设为 null。

### applyTextStyleOverrides

```dart
MediaQueryData applyTextStyleOverrides({
  required double? lineHeightScaleFactorOverride,
  required double? letterSpacingOverride,
  required double? wordSpacingOverride,
  required double? paragraphSpacingOverride,
})
```

创建这份媒体查询数据的副本，并用给定的值替换 `lineHeightScaleFactorOverride`、`letterSpacingOverride`、`wordSpacingOverride` 和 `paragraphSpacingOverride`。

如果某个参数为 null（默认值），则返回的 [MediaQueryData] 会将对应的覆盖值设为 null。

另请参阅：

- [MediaQuery.applyTextStyleOverrides]，它使用此方法将文本样式覆盖应用到周围环境的 [MediaQuery] 上。

### copyWith

```dart
MediaQueryData copyWith({
  Size? size,
  double? devicePixelRatio,
  @Deprecated(
    'Use textScaler instead. '
    'Use of textScaleFactor was deprecated in preparation for the upcoming nonlinear text scaling support. '
    'This feature was deprecated after v3.12.0-2.0.pre.',
  )
  double? textScaleFactor,
  TextScaler? textScaler,
  Brightness? platformBrightness,
  EdgeInsets? padding,
  EdgeInsets? viewPadding,
  EdgeInsets? viewInsets,
  EdgeInsets? systemGestureInsets,
  bool? alwaysUse24HourFormat,
  bool? highContrast,
  bool? onOffSwitchLabels,
  bool? disableAnimations,
  bool? invertColors,
  bool? accessibleNavigation,
  bool? boldText,
  bool? supportsAnnounce,
  NavigationMode? navigationMode,
  DeviceGestureSettings? gestureSettings,
  List<ui.DisplayFeature>? displayFeatures,
  bool? supportsShowingSystemContextMenu,
})
```

创建这份媒体查询数据的副本，并用给定的值替换指定的字段。

不能同时指定 `textScaler` 参数和 `textScaleFactor` 参数。

### removeDisplayFeatures

```dart
MediaQueryData removeDisplayFeatures(Rect subScreen)
```

创建这份媒体查询数据的副本，移除完全在给定子屏幕之外的 [displayFeatures]，并将不包含在子屏幕内的那几侧的 [padding]、[viewInsets] 和 [viewPadding] 调整为零。

如果子屏幕与可用屏幕空间重合，则返回未经修改的 [MediaQueryData]。

在调试模式下，如果给定的子屏幕超出了可用屏幕空间，则会触发断言。

另请参阅：

- [DisplayFeatureSubScreen]，它会从 [MediaQuery] 中移除分割屏幕的显示特性，并添加一个 [Padding] 组件，使子组件的位置与所选的子屏幕匹配。

### removePadding

```dart
MediaQueryData removePadding({
  bool removeLeft = false,
  bool removeTop = false,
  bool removeRight = false,
  bool removeBottom = false,
})
```

创建这份媒体查询数据的副本，并将给定的 [padding] 替换为零。

如果 `removeLeft`、`removeTop`、`removeRight` 和 `removeBottom` 这四个参数都为 false（默认值），则返回未经修改的 [MediaQueryData]。

另请参阅：

- [MediaQuery.removePadding]，它使用此方法从周围环境的 [MediaQuery] 中移除 [padding]。
- [SafeArea]，它既会从 [MediaQuery] 中移除内边距，也会添加一个 [Padding] 组件。
- [removeViewInsets]，作用相同，但针对的是 [viewInsets]。
- [removeViewPadding]，作用相同，但针对的是 [viewPadding]。

### removeViewInsets

```dart
MediaQueryData removeViewInsets({
  bool removeLeft = false,
  bool removeTop = false,
  bool removeRight = false,
  bool removeBottom = false,
})
```

创建这份媒体查询数据的副本，并将给定的 [viewInsets] 替换为零。

如果 `removeLeft`、`removeTop`、`removeRight` 和 `removeBottom` 这四个参数都为 false（默认值），则返回未经修改的 [MediaQueryData]。

另请参阅：

- [MediaQuery.removeViewInsets]，它使用此方法从周围环境的 [MediaQuery] 中移除 [viewInsets]。
- [removePadding]，作用相同，但针对的是 [padding]。
- [removeViewPadding]，作用相同，但针对的是 [viewPadding]。

### removeViewPadding

```dart
MediaQueryData removeViewPadding({
  bool removeLeft = false,
  bool removeTop = false,
  bool removeRight = false,
  bool removeBottom = false,
})
```

创建这份媒体查询数据的副本，并将给定的 [viewPadding] 替换为零。

如果 `removeLeft`、`removeTop`、`removeRight` 和 `removeBottom` 这四个参数都为 false（默认值），则返回未经修改的 [MediaQueryData]。

另请参阅：

- [MediaQuery.removeViewPadding]，它使用此方法从周围环境的 [MediaQuery] 中移除 [viewPadding]。
- [removePadding]，作用相同，但针对的是 [padding]。
- [removeViewInsets]，作用相同，但针对的是 [viewInsets]。
