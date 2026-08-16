---
title: showGeneralDialog
slug: showGeneralDialog-function
---

```dart
Future<T?> showGeneralDialog({
  required BuildContext context,
  required RoutePageBuilder pageBuilder,
  bool barrierDismissible = false,
  String? barrierLabel,
  Color barrierColor = const Color(0x80000000),
  Duration transitionDuration = const Duration(milliseconds: 200),
  RouteTransitionsBuilder? transitionBuilder,
  bool useRootNavigator = true,
  bool fullscreenDialog = false,
  RouteSettings? routeSettings,
  Offset? anchorPoint,
  bool? requestFocus,
})
```

在应用当前内容之上显示一个对话框。

该函数允许自定义对话框弹出的相关内容。

该函数接受一个用于构建路由主要内容（通常是一个对话框 widget）的 `pageBuilder`。对话框下方的内容会被 [ModalBarrier] 变暗。`pageBuilder` 返回的 widget 与最初调用 [showGeneralDialog] 的位置不共享同一个 context。如果对话框需要动态更新,请使用 [StatefulBuilder] 或自定义的 [StatefulWidget]。

`context` 参数用于查找该对话框所使用的 [Navigator]。它仅在方法被调用时使用。其对应的 widget 可以在对话框关闭之前安全地从组件树中移除。

`useRootNavigator` 参数用于确定该对话框是压入距给定 `context` 最远还是最近的 [Navigator]。默认情况下,`useRootNavigator` 为 `true`,该方法创建的对话框路由会被压入根导航器。

如果应用有多个 [Navigator] 对象,可能需要调用 `Navigator.of(context, rootNavigator: true).pop(result)` 来关闭对话框,而不能只调用 `Navigator.pop(context, result)`。

`barrierDismissible` 参数用于确定是否可以通过点击模态遮罩层来关闭该路由。该参数默认为 false。如果 `barrierDismissible` 为 true,则必须提供一个非空的 `barrierLabel`。

`barrierLabel` 参数是用于可关闭遮罩层的语义标签。该参数默认为 `null`。

`barrierColor` 参数是用于模态遮罩层的颜色。该参数默认为 `Color(0x80000000)`。

`transitionDuration` 参数用于确定该路由进入或离开屏幕所需的时间。该参数默认为 200 毫秒。

`transitionBuilder` 参数用于定义该路由如何进入和离开屏幕。默认情况下,过渡效果是页面内容的线性淡入淡出。

`routeSettings` 会在构建该对话框的路由时使用。详见 [RouteSettings]。

{@macro flutter.material.dialog.requestFocus}
{@macro flutter.widgets.navigator.Route.requestFocus}

{@macro flutter.widgets.RawDialogRoute}

返回一个 [Future],它会解析（resolve）为对话框关闭时传给 [Navigator.pop] 的值（如果有的话）。

### 对话框中的状态恢复

使用该方法不会为对话框启用状态恢复。要为对话框启用状态恢复,请将 [Navigator.restorablePush] 或 [Navigator.restorablePushNamed] 与 [RawDialogRoute] 搭配使用。

有关状态恢复的更多信息,参见 [RestorationManager]。

{@tool sample}
该示例演示了如何创建一个可恢复的对话框。具体做法是通过指定 [WidgetsApp.restorationScopeId] 来启用状态恢复,并在按钮被点击时使用 [Navigator.restorablePush] 压入 [RawDialogRoute]。

{@macro flutter.widgets.RestorationManager}

** See code in examples/api/lib/widgets/routes/show_general_dialog.0.dart **
{@end-tool}

另请参阅：

- [DisplayFeatureSubScreen],其中记录了 [DisplayFeature] 如何将屏幕拆分为多个子屏幕的具体细节。
- [showDialog],用于显示 Material 风格的对话框。
- [showCupertinoDialog],用于显示 iOS 风格的对话框。
