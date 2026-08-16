---
title: showRawDialog
slug: showRawDialog-function
---

```dart
Future<T?> showRawDialog({
  required BuildContext context,
  required WidgetBuilder builder,
  RawDialogRouteBuilder<T>? routeBuilder,
  bool useRootNavigator = true,
  RouteSettings? routeSettings,
  bool fullscreenDialog = false,
})
```

在应用内容之上显示一个对话框。

{@template flutter.widgets.showRawDialog.windowing}
若通过 `flutter config --enable-windowing` 启用了窗口化功能，则该对话框会使用窗口系统在其自己的窗口中显示，而不是作为当前窗口内的模态浮层显示。这只在支持对话框窗口类型的平台上生效。真正的对话框窗口不会带有屏障（barrier）。
{@endtemplate}

`builder` 参数用于构建对话框的内容。

{@template flutter.widgets.showRawDialog.context}
`context` 参数用于查找该对话框所需的 [Navigator] 和 [Theme]。它仅在方法被调用时使用，其对应的组件可以在对话框关闭前安全地从组件树中移除。
{@endtemplate}

`routeBuilder` 参数用于构建将被压入 [Navigator] 的 [Route]，默认构建一个 [RawDialogRoute]。当窗口化功能可用时，此参数会被静默忽略。

{@template flutter.widgets.showRawDialog.navigator}
`useRootNavigator` 参数用于确定应将对话框压入距给定 `context` 最远还是最近的 [Navigator]。默认情况下 `useRootNavigator` 为 `true`，此方法创建的对话框路由会被压入根导航器。该参数不能为 `null`。
{@endtemplate}

{@template flutter.widgets.showRawDialog.routeSettings}
`routeSettings` 参数会被传给 [showGeneralDialog]，详见 [RouteSettings]。
{@endtemplate}

返回一个 [Future]，当对话框关闭时，它会解析为传给 [Navigator.pop] 的值（如果有的话）。

另请参阅：

- `WindowManager`，了解如何配置窗口化的更多信息。
