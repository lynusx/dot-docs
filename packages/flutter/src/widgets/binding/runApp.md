---
title: runApp
slug: runApp-function
---

```dart
void runApp(Widget app)
```

膨胀给定的组件并将其附加到 view 上。

[runApp] 方法会把给定的 `app` 组件包裹进一个 [View] 组件中，再渲染到 [PlatformDispatcher.implicitView] 上，这会为应用启动渲染树。想要自行控制渲染到哪个 [FlutterView] 中的应用，可以改用 [runWidget]。

布局期间会给该组件施加约束，强制其填满整个 view。如果希望将组件对齐到 view 的某一侧（例如顶部），可以考虑使用 [Align] 组件；如果希望让组件居中，也可以使用 [Center] 组件。

再次调用 [runApp] 会把之前的根组件从 view 上分离，并将给定的组件附加到原位置。新的组件树会与之前的组件树进行比较，任何差异都会被应用到底层渲染树上，这与 [StatefulWidget] 在调用 [State.setState] 后重建时的情形类似。

必要时会使用 [WidgetsFlutterBinding] 来初始化 binding。

{@template flutter.widgets.runApp.shutdown}

## 应用关闭

应用关闭时，这棵组件树并不会被拆除，因为无法预知关闭会在何时发生。例如，用户可能直接切断设备电源，应用可能意外崩溃，设备上的恶意软件也可能强行终止进程。

应用需要自行确保，即便面对这种没有预兆的快速终止，也能保持良好的行为。

要监听平台关闭消息（以及其他生命周期变化），可以考虑使用 [AppLifecycleListener] API。
{@endtemplate}

若要人为地让整棵组件树被销毁，可以考虑用类似 [SizedBox.shrink] 这样的组件来调用 [runApp]。

{@template flutter.widgets.runApp.dismissal}

## 通过平台原生方法关闭 Flutter UI

一个应用中可能同时存在 Flutter UI 和非 Flutter UI。如果应用调用非 Flutter 方法（例如用于操作平台原生导航栈的平台原生 API）来移除基于 Flutter 的 UI，框架并不知道开发者是否打算尽快释放资源。此时组件树仍会保持挂载状态，一旦再次显示便可随时渲染。
{@endtemplate}

要更积极地释放资源，可以建立一个[平台通道](https://flutter.dev/to/platform-channels)，并在框架应当释放当前活动组件树时，用它来调用 [runApp]，传入类似 [SizedBox.shrink] 这样的组件。

另请参阅：

- [runWidget]，它可以在不预设渲染目标 [FlutterView] 的情况下启动一棵组件树。
- [WidgetsBinding.attachRootWidget]，用于为组件层级创建根组件。
- [RenderObjectToWidgetAdapter.attachToRenderTree]，用于为元素层级创建根元素。
- [WidgetsBinding.handleBeginFrame]，用于推动组件管线，确保组件树、元素树和渲染树都已构建完成。
