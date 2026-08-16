---
title: runWidget
slug: runWidget-function
---

```dart
void runWidget(Widget app)
```

膨胀给定的组件并启动组件树。

与 [runApp] 不同，该方法不会为给定的 `app` 组件预设一个用于渲染的 [FlutterView]。调用方需要自行在给定的 `app` 组件中至少包含一个 [View] 组件，用来启动渲染树并确定内容要渲染到哪个 [FlutterView] 中。没有祖先 [View] 组件的 [RenderObjectWidget] 会导致抛出异常。想要渲染到默认 view、而不想处理 view 管理的应用，应当改用 [runApp]。

{@tool snippet}
该示例展示了如何利用 [runWidget] 来指定 `MyApp` 组件将被绘制到哪个 [FlutterView] 中：

```dart
runWidget(
  View(
    view: myFlutterView,
    child: const MyApp(),
  ),
);
```

{@end-tool}

再次调用 [runWidget] 会分离之前的根组件，并将给定的组件附加到原位置。新的组件树会与之前的组件树进行比较，任何差异都会被应用到底层渲染树上，这与 [StatefulWidget] 在调用 [State.setState] 后重建时的情形类似。

必要时会使用 [WidgetsFlutterBinding] 来初始化 binding。

{@macro flutter.widgets.runApp.shutdown}

若要人为地让整棵组件树被销毁，可以考虑用一个未指定任何 [ViewCollection.views] 的 [ViewCollection] 来调用 [runWidget]。

{@macro flutter.widgets.runApp.dismissal}

要更积极地释放资源，可以建立一个[平台通道](https://flutter.dev/to/platform-channels)，并用它从传给 [runWidget] 的 `app` 组件树中移除应当释放其组件资源的那个 [View]。

另请参阅：

- [runApp]，它会启动一棵组件树并将其渲染到一个默认的 [FlutterView] 中。
- [WidgetsBinding.attachRootWidget]，用于为组件层级创建根组件。
- [RenderObjectToWidgetAdapter.attachToRenderTree]，用于为元素层级创建根元素。
- [WidgetsBinding.handleBeginFrame]，用于推动组件管线，确保组件树、元素树和渲染树都已构建完成。
