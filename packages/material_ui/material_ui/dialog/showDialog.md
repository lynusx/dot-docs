---
title: showDialog
slug: showDialog-function
---

```dart
Future<T?> showDialog({
  required BuildContext context,
  required WidgetBuilder builder,
  bool barrierDismissible = true,
  Color? barrierColor,
  String? barrierLabel,
  bool useSafeArea = true,
  bool useRootNavigator = true,
  RouteSettings? routeSettings,
  Offset? anchorPoint,
  TraversalEdgeBehavior? traversalEdgeBehavior,
  bool fullscreenDialog = false,
  bool? requestFocus,
  AnimationStyle? animationStyle,
})
```

在应用当前内容之上显示一个 Material 对话框，带有 Material 进入和退出动画、模态遮罩颜色以及模态遮罩行为（点击遮罩可关闭对话框）。

{@macro flutter.widgets.showRawDialog.windowing}

此函数接受一个 `builder`，通常用它来构建 [Dialog] 组件。对话框下方的内容会通过 [ModalBarrier] 进行遮罩变暗。`builder` 返回的组件与最初调用 [showDialog] 的位置不共享同一个 context。如果对话框需要动态更新，请使用 [StatefulBuilder] 或自定义的 [StatefulWidget]。

{@macro flutter.widgets.showRawDialog.context}

`barrierDismissible` 参数用于指示点击遮罩是否会关闭对话框。默认值为 `true`，且不能为 `null`。如果通过 `flutter config --enable-windowing` 启用了窗口化，则此参数会被忽略，因为此时对话框会在各自独立的窗口中显示，没有模态遮罩。

`barrierColor` 参数用于指定使对话框下方内容变暗的模态遮罩颜色。如果为 `null`，则使用 `DialogThemeData` 中的 `barrierColor` 字段。如果该值也为 `null`，则使用默认颜色 `Colors.black54`。如果通过 `flutter config --enable-windowing` 启用了窗口化，则此参数会被忽略，因为此时对话框会在各自独立的窗口中显示，没有模态遮罩。

`useSafeArea` 参数用于指示对话框是否只在屏幕上未被操作系统占用的“安全”区域内显示（详见 [SafeArea]）。默认值为 `true`，表示对话框不会与操作系统占用的区域重叠。如果设置为 `false`，对话框将只受屏幕尺寸约束。此参数不能为 `null`。

{@macro flutter.widgets.showRawDialog.navigator}

{@macro flutter.widgets.showRawDialog.routeSettings}

如果非 null，`traversalEdgeBehavior` 参数指定焦点越过对话框路由的第一个和最后一个项目时如何转移。默认使用 [TraversalEdgeBehavior.closedLoop]，因为对话框通常允许用户在不离开对话框的情况下循环切换其中的各个组件。如果通过 `flutter config --enable-windowing` 启用了窗口化，则此参数会被忽略，因为此时对话框会在各自独立的窗口中显示，由窗口自行管理焦点转移。

{@macro cupertino_ui.dialog.requestFocus}
{@macro flutter.widgets.navigator.Route.requestFocus}
如果通过 `flutter config --enable-windowing` 启用了窗口化，则此参数会被忽略，因为此时对话框会在各自独立的窗口中显示，并由窗口系统负责聚焦。

{@macro flutter.widgets.RawDialogRoute}

如果应用存在多个 [Navigator] 对象，可能需要调用 `Navigator.of(context, rootNavigator: true).pop(result)` 来关闭对话框，而不是直接调用 `Navigator.pop(context, result)`。

返回一个 [Future]，当对话框关闭时，其结果为传给 [Navigator.pop] 的值（如果有的话）。

<callout-box>

此示例演示了如何使用 [showDialog] 显示一个对话框。

{@macro material_ui.dartpad_guide}

{@example /example/lib/dialog/show_dialog.0.dart#body}

</callout-box>

<callout-box>

此示例展示了如何创建 [showDialog]，具体说明参见：https://m3.material.io/components/dialogs/overview

{@macro material_ui.dartpad_guide}

{@example /example/lib/dialog/show_dialog.1.dart#body}

</callout-box>

### 对话框中的状态恢复

使用此方法不会为对话框启用状态恢复。要为对话框启用状态恢复，请将 [Navigator.restorablePush] 或 [Navigator.restorablePushNamed] 与 [DialogRoute] 搭配使用。

有关状态恢复的更多信息，参见 [RestorationManager]。

<callout-box>

此示例演示了如何创建一个可恢复的 Material 对话框。具体做法是：通过指定 [MaterialApp.restorationScopeId] 启用状态恢复，并在按钮被点击时使用 [Navigator.restorablePush] 推入 [DialogRoute]。

{@macro flutter.widgets.RestorationManager}

{@macro material_ui.dartpad_guide}

{@example /example/lib/dialog/show_dialog.2.dart#body}

</callout-box>

另请参阅：

- [AlertDialog]，用于主体下方带有一排按钮的对话框。
- [SimpleDialog]，处理内容的滚动，且不在主体下方显示按钮。
- [Dialog]，[SimpleDialog] 和 [AlertDialog] 均基于此类。
- [showCupertinoDialog]，显示 iOS 风格的对话框。
- [showGeneralDialog]，允许自定义对话框弹出方式。
- [DisplayFeatureSubScreen]，记录了 [DisplayFeature] 如何将屏幕拆分为多个子屏幕的具体细节。
- <https://material.io/design/components/dialogs.html>
- <https://m3.material.io/components/dialogs>
