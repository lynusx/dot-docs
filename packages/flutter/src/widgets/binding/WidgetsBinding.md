---
title: WidgetsBinding
slug: WidgetsBinding-mixin
---

连接组件层与 Flutter 引擎的桥梁。

[WidgetsBinding] 管理着一棵以 [rootElement] 为根的单一 [Element] 树。调用 [runApp]（它会间接调用 [attachRootWidget]）会启动这棵元素树。

## 与渲染树的关系

元素树可以关联多棵渲染树，这些渲染树由底层的 [RendererBinding] 管理。

元素树被划分为两类区域：渲染区域（rendering zone）和非渲染区域（non-rendering zone）。

渲染区域是元素树中由渲染树支撑的部分，它描述了屏幕上绘制的像素。该区域内的元素，其 [Element.renderObject] 永远不会返回 null，因为这些元素都关联着一个 [RenderObject]。几乎所有组件都可以放置在渲染区域中；值得注意的例外是 [View] 组件、[ViewCollection] 组件和 [RootWidget]。

非渲染区域是元素树中不由渲染树支撑的部分。该区域内的元素，其 [Element.renderObject] 会返回 null，因为这些元素没有关联任何 [RenderObject]。只有不产生 [RenderObject] 的组件才能用在这个区域，换句话说，[RenderObjectWidget] 不能用在这个区域。通常在这个区域中会看到 [InheritedWidget]、[View] 和 [ViewCollection]，它们用于跨渲染区域向树中注入数据，并把各个渲染区域（及其关联的渲染树）组织进一个统一的元素树中。

位于 [rootElement] 的元素树根节点开启了一个非渲染区域。在非渲染区域内，[View] 组件通过启动一棵渲染树来开启一个渲染区域。在渲染区域内，可以使用 [ViewAnchor] 来开启一个新的非渲染区域。

要判断某个元素是否处于渲染区域，可以沿着树向上遍历，对其各级祖先调用 [Element.debugExpectsRenderObjectForSlot]：如果到达某个返回 false 的元素，说明它处于非渲染区域；如果到达一个 [RenderObjectElement] 祖先，说明它处于渲染区域。

## 静态属性

### instance

无 setter
当前的 [WidgetsBinding]（如果已创建）。

提供对该 mixin 所暴露特性的访问。在使用这个 getter 之前必须先初始化 binding，通常通过调用 [runApp] 或 [WidgetsFlutterBinding.ensureInitialized] 来完成。

## 实例属性

### buildOwner

无 setter
负责执行以该 binding 为根的组件树的构建管线（build pipeline）的 [BuildOwner]。

### debugBuildingDirtyElements

当前是否处于一帧之中。用于验证帧没有被重复调度。

该属性是公开的，以便测试框架可以修改它。

该标志位不会在 release 构建中使用。

### debugDidSendFirstFrameEvent

无 setter
第一帧是否已经完成构建。

该值也可以通过 VM service 协议以 `ext.flutter.didSendFirstFrameEvent` 的形式获取。

另请参阅：

- [firstFrameRasterized]，第一帧是否已完成渲染。

### debugExcludeRootWidgetInspector

无 setter
若为 true，[WidgetInspector] 将不会被自动注入到组件树中。

这会覆盖默认行为：当 [WidgetsApp] 中设置了 `debugShowWidgetInspector` 值，或 [debugShowWidgetInspectorOverride] 被设为 true 时，[WidgetInspector] 通常会被添加到 [WidgetsApp] 所创建的组件树中。

供希望更精细地控制哪些组件可以被组件检查器（widget inspector）选中并高亮的工具使用，这些工具会手动注入 [WidgetInspector] 的实例。

### debugShowWidgetInspectorOverride

无 setter
若为 true，将强制显示组件检查器。

会覆盖 [WidgetsApp] 中设置的 `debugShowWidgetInspector` 值。

供 `debugShowWidgetInspector` 调试扩展使用。

该检查器允许在设备或模拟器上选择某个位置，并查看与之关联的组件和渲染对象。设备上会显示所选组件的轮廓及一些概要信息，IDE 或 DevTools 中则会显示更详细的信息。

### debugShowWidgetInspectorOverrideNotifier

无 setter
[debugShowWidgetInspectorOverride] 对应的通知器。

### debugWidgetInspectorSelectionOnTapEnabled

无 setter
当组件检查器启用时，设备上的点击是否被视为组件选择操作的通知器。

- 若为 true，应用内的点击会被组件检查器拦截。
- 若为 false，应用内的点击不会被组件检查器拦截。

### firstFrameRasterized

无 setter
Flutter 引擎是否已经栅格化（rasterize）第一帧。

通常，一帧被栅格化的时间与其呈现到显示屏上的时间非常接近。具体而言，栅格化是仍处于 Flutter 控制范围内的、一帧当中最后一个开销较大的阶段。

另请参阅：

- [waitUntilFirstFrameRasterized]，当 [firstFrameRasterized] 变为 true 时完成的 future。

### focusManager

无 setter
负责焦点树（focus tree）的对象。

很少直接使用。建议改用 [FocusScope.of] 来获取给定 [BuildContext] 对应的 [FocusScopeNode]。

更多细节参见 [FocusManager]。

### isRootWidgetAttached

无 setter
[rootElement] 是否已经初始化。

在调用 [runApp] 之前（或在 [TestWidgetsFlutterBinding] 环境下调用 [WidgetTester.pumpWidget] 之前），该值都会是 false。

### platformMenuDelegate

用于与平台插件通信、序列化并管理由 [PlatformMenuBar] 创建的平台原生渲染菜单栏的委托。

在 [initInstances] 中，该属性默认被设为一个 [DefaultPlatformMenuDelegate] 实例。

### renderViewElement

无 setter
已弃用，将在 Flutter 未来版本中移除。

请改用 [rootElement]。

### rootElement

无 setter
位于元素树层级根部的 [Element]。

该值在首次调用 [runApp] 时被初始化。

### waitUntilFirstFrameRasterized

无 setter
在 Flutter 引擎栅格化第一帧后完成的 future。

通常，一帧被栅格化的时间与其呈现到显示屏上的时间非常接近。具体而言，栅格化是仍处于 Flutter 控制范围内的、一帧当中最后一个开销较大的阶段。

另请参阅：

- [firstFrameRasterized]，该 future 是否已经完成。

### windowingOwner

无 setter
[WindowingOwner] 负责创建和管理各个 [BaseWindowController]。

默认的 [WindowingOwner] 支持 macOS、Linux 和 Windows。

可以通过对应的 setter 提供自定义的 [WindowingOwner]。

{@template flutter.widgets.binding.window.experimental}
请勿在生产应用或发布到 pub.dev 的包中使用此 API。即便是补丁版本，Flutter 也可能对该 API 进行破坏性变更。

除非通过 [isWindowingEnabled] 启用了 Flutter 的窗口化（windowing）功能，否则该 API 会抛出 [UnsupportedError] 错误。

参见：https://github.com/flutter/flutter/issues/30701。
{@endtemplate}

### windowingOwner

设置 [WindowingOwner]。

默认的 [WindowingOwner] 支持 macOS、Linux 和 Windows。

这个 setter 可用于提供自定义的 [WindowingOwner]。

{@macro flutter.widgets.binding.window.experimental}

## 实例方法

### addObserver

```dart
void addObserver(WidgetsBindingObserver observer)
```

将给定对象注册为一个 binding observer（绑定观察者）。当各类应用事件发生时（例如系统语言区域发生变化），binding observer 会收到通知。一般来说，组件树中会有一个组件将自身注册为 binding observer，并把系统状态转换为 inherited widget。

例如，[WidgetsApp] 组件会将自身注册为 binding observer，并在每次构建时把屏幕尺寸传给一个 [MediaQuery] 组件，这样其他组件就可以使用 [MediaQuery.sizeOf] 静态方法（并借助 [InheritedWidget] 机制）在屏幕尺寸发生变化时（例如屏幕旋转时）收到通知。

另请参阅：

- [removeObserver]，用于释放该方法所占用的资源。
- [WidgetsBindingObserver]，其中给出了使用该方法的示例。

### attachRootWidget

```dart
void attachRootWidget(Widget rootWidget)
```

接收一个组件并将其附加到 [rootElement] 上，必要时会先创建该元素。

由 [runApp] 调用，用于配置组件树。

另请参阅：

- [RenderObjectToWidgetAdapter.attachToRenderTree]，用于膨胀一个组件并将其附加到渲染树上。

### attachToBuildOwner

```dart
void attachToBuildOwner(RootWidget widget)
```

由 [attachRootWidget] 调用，用于将给定的 [RootWidget] 附加到 [buildOwner] 上。

该方法会在必要时创建 [rootElement]，若已存在则复用现有的实例。

该方法很少被直接调用，但在测试中，通过提供某个先前版本的 [RootWidget]，可以借助它将元素树还原到之前的版本（示例用法参见 [WidgetTester.restartAndRestore]）。

### computePlatformResolvedLocale

```dart
Locale? computePlatformResolvedLocale(List<Locale> supportedLocales)
```

计算当前平台会解析出的语言区域（locale）。

该方法旨在作为 [WidgetsApp.localeListResolutionCallback] 的一部分使用。由于该方法可能返回 null，因此仍应提供一个 Flutter/Dart 算法作为兜底方案，以应对无法确定原生解析出的语言区域、或该结果不理想的情况。

如果平台不支持原生语言区域解析，或解析失败，该方法可能返回一个空的 [Locale]。

第一个 `supportedLocale` 会被当作默认语言区域，在找不到更好的匹配时会返回它。

目前支持 Android 和 iOS。

在 Android 上，会使用 https://developer.android.com/guide/topics/resources/multilingual-support 中描述的算法来确定解析出的语言区域。根据设备的 Android 版本，会使用现代算法（API >= 24）或旧版算法（API < 24）。

在 iOS 上，会返回 `NSBundle` 的 `preferredLocalizationsFromArray` 方法的结果。所用方法的细节参见：https://developer.apple.com/documentation/foundation/nsbundle/1417249-preferredlocalizationsfromarray?language=objc 。

iOS 将文字系统代码（script code）视为匹配的必要条件，因此用户偏好的语言区域 `zh_Hans_CN` 不会解析为受支持的语言区域 `zh_CN`。

由于具体实现可能因平台而异，且开销可能较大，如果该值会被多次使用，建议缓存该方法的结果。

若要获取次优（乃至第 n 优）的匹配语言区域，应再次调用该方法，并在 `supportedLocales` 中去掉首次调用匹配到的语言区域。

### dispatchAccessibilityFeaturesChanged

```dart
void dispatchAccessibilityFeaturesChanged()
```

通知所有观察者，当前生效的 [AccessibilityFeatures] 集合已发生变化（通过 [WidgetsBindingObserver.didChangeAccessibilityFeatures]），并把 `features` 参数传给它们。

当收到 [PlatformDispatcher.onAccessibilityFeaturesChanged] 通知时，[handleAccessibilityFeaturesChanged] 会调用该方法。

### dispatchLocalesChanged

```dart
void dispatchLocalesChanged(List<Locale>? locales)
```

通知所有观察者，语言区域已发生变化（通过 [WidgetsBindingObserver.didChangeLocales]），并把 `locales` 参数传给它们。

当收到 [PlatformDispatcher.onLocaleChanged] 通知时，[handleLocaleChanged] 会调用该方法。

### drawFrame

```dart
void drawFrame()
```

override
推动构建与渲染管线以生成一帧。

该方法由 [handleDrawFrame] 调用，而后者会在引擎需要布局和绘制一帧时被自动调用。

每一帧由以下几个阶段构成：

1. 动画阶段：注册在 [PlatformDispatcher.onBeginFrame] 上的 [handleBeginFrame] 方法，会按注册顺序调用所有通过 [scheduleFrameCallback] 注册的瞬时帧回调（transient frame callback）。这包括所有驱动 [AnimationController] 对象的 [Ticker] 实例，也就是说所有处于活动状态的 [Animation] 对象都会在这一步 tick。

2. 微任务（microtask）：[handleBeginFrame] 返回后，由瞬时帧回调调度的任何微任务都会得以运行。这通常包括本帧内已完成的 [Ticker] 和 [AnimationController] 所对应 future 的回调。

在 [handleBeginFrame] 之后，注册在 [PlatformDispatcher.onDrawFrame] 上的 [handleDrawFrame] 会被调用，它会调用所有持久帧回调（persistent frame callback），其中最重要的便是本方法 [drawFrame]，其处理流程如下：

3. 构建阶段：组件树中所有脏（dirty）的 [Element] 都会被重建（参见 [State.build]）。关于如何将一个组件标记为需要重建，参见 [State.setState]；关于该步骤的更多信息，参见 [BuildOwner]。

4. 布局阶段：系统中所有脏的 [RenderObject] 都会被布局（参见 [RenderObject.performLayout]）。关于如何将一个对象标记为需要重新布局，参见 [RenderObject.markNeedsLayout]。

5. 合成位（compositing bits）阶段：更新任何脏 [RenderObject] 对象上的合成位。参见 [RenderObject.markNeedsCompositingBitsUpdate]。

6. 绘制阶段：系统中所有脏的 [RenderObject] 都会被重新绘制（参见 [RenderObject.paint]），生成 [Layer] 树。关于如何将一个对象标记为需要重新绘制，参见 [RenderObject.markNeedsPaint]。

7. 合成阶段：图层树被转换为一个 [Scene] 并发送到 GPU。

8. 语义阶段：系统中所有脏的 [RenderObject] 的语义信息都会被更新（参见 [RenderObject.assembleSemanticsNode]），生成 [SemanticsNode] 树。关于如何将一个对象标记为需要更新语义信息，参见 [RenderObject.markNeedsSemanticsUpdate]。

关于第 4 至第 8 步的更多细节，参见 [PipelineOwner]。

9. 组件层的收尾阶段：组件树被收尾（finalize）。这会导致本帧从组件树中移除的对象上的 [State.dispose] 被调用。更多细节参见 [BuildOwner.finalizeTree]。

10. 调度器层的收尾阶段：[drawFrame] 返回后，[handleDrawFrame] 接着会调用帧后回调（post-frame callback，通过 [addPostFrameCallback] 注册）。

### handleLocaleChanged

```dart
void handleLocaleChanged()
```

在系统语言区域发生变化时调用。

调用 [dispatchLocalesChanged] 来通知各个 binding observer。

参见 [dart:ui.PlatformDispatcher.onLocaleChanged]。

### handlePopRoute

```dart
Future<bool> handlePopRoute()
```

在系统弹出（pop）当前路由时调用。

该方法首先按注册顺序通知各个 binding observer（通过 [WidgetsBindingObserver.didPopRoute]），直到有一个返回 true，表示它已经能够处理该请求（例如关闭一个对话框）。如果没有任何观察者返回 true，则会通过调用 [SystemNavigator.pop] 关闭应用。

[WidgetsApp] 会结合 [Navigator] 使用该方法，使返回按钮能够关闭对话框、退出模态页面等等。

该方法暴露了来自 [SystemChannels.navigation] 的 `popRoute` 通知。

{@template flutter.widgets.AndroidPredictiveBack}

## 提前处理返回操作

并非所有系统返回操作都会触发对该方法的调用，其中一些会完全由系统处理，不会通知 Flutter 框架。

Android API 33+ 引入了一项名为预测性返回（predictive back）的功能，允许用户在返回手势过程中预览当前应用或路由之后的内容，再决定取消还是提交这次返回操作。Flutter 会提前（在返回手势发生之前）启用或禁用该功能，触发预测性返回的返回手势会完全由系统处理，不会触发框架中的这个方法。

默认情况下，框架会通过 [WidgetsApp] 中的 [SystemNavigator.setFrameworkHandlesBack] 来告知系统它是否希望处理系统返回手势。这一过程会根据 [Navigator] 堆栈的状态以及任何存在的 [PopScope] 组件的状态自动完成。开发者也可以通过直接调用该方法或使用 [NavigationNotification] 来手动设置。
{@endtemplate}

### handlePushRoute

```dart
Future<bool> handlePushRoute(String route)
```

在宿主要求应用向导航器（navigator）推入一个新路由时调用。

该方法会按注册顺序通知各个 binding observer（通过 [WidgetsBindingObserver.didPushRoute]），直到有一个返回 true，表示它已经能够处理该请求（例如打开一个对话框）。如果没有任何观察者返回 true，则不会发生任何事。

该方法暴露了来自 [SystemChannels.navigation] 的 `pushRoute` 通知。

### removeObserver

```dart
bool removeObserver(WidgetsBindingObserver observer)
```

注销给定的观察者。该方法开销相对较大（与已注册观察者数量成 O(N) 关系），应谨慎使用。

另请参阅：

- [addObserver]，用于最初添加观察者的方法。
- [WidgetsBindingObserver]，其中给出了使用该方法的示例。

### scheduleAttachRootWidget

```dart
void scheduleAttachRootWidget(Widget rootWidget)
```

安排一个用于附加根组件的 [Timer]。

由 [runApp] 调用，用于配置组件树。如果希望以同步方式构建组件树，可以考虑使用 [attachRootWidget]。

### wrapWithDefaultView

```dart
Widget wrapWithDefaultView(Widget rootWidget)
```

由 [runApp] 使用，用于将给定的 `rootWidget` 包裹进默认的 [View] 中。

[View] 决定了应用会被渲染到哪个 [FlutterView] 中，目前这是 [platformDispatcher] 的 [PlatformDispatcher.implicitView]。如果 [PlatformDispatcher.implicitView] 为 null，该方法会抛出 [StateError]。

传给该方法的 `rootWidget` 组件不能已经被包裹在某个 [View] 中。
