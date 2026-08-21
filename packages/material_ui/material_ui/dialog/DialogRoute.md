---
title: DialogRoute
slug: DialogRoute-class
---

一个带有 Material 进入和退出动画、模态遮罩颜色以及模态遮罩行为（点击遮罩可关闭对话框）的对话框路由。

它由 [showDialog] 在内部使用，也可以直接推入 [Navigator] 栈以启用状态恢复。有关状态恢复的应用示例，参见 [showDialog]。

此函数接受一个 `builder`，通常用它来构建 [Dialog] 组件。对话框下方的内容会通过 [ModalBarrier] 进行遮罩变暗。`builder` 返回的组件与最初调用 `showDialog` 的位置不共享同一个 context。如果对话框需要动态更新，请使用 [StatefulBuilder] 或自定义的 [StatefulWidget]。

`context` 参数用于查找 [MaterialLocalizations.modalBarrierDismissLabel]，为模态框的遮罩提供一个本地化的无障碍标签。不过也可以传入自定义的 `barrierLabel`。

`barrierDismissible` 参数用于指示点击遮罩是否会关闭对话框。默认值为 `true`，且不能为 `null`。

`barrierColor` 参数用于指定使对话框下方内容变暗的模态遮罩颜色。如果为 `null`，则使用默认颜色 `Colors.black54`。

`useSafeArea` 参数用于指示对话框是否只在屏幕上未被操作系统占用的“安全”区域内显示（详见 [SafeArea]）。默认值为 `true`，表示对话框不会与操作系统占用的区域重叠。如果设置为 `false`，对话框将只受屏幕尺寸约束。此参数不能为 `null`。

`settings` 参数定义此路由的设置。详见 [RouteSettings]。

{@macro flutter.widgets.RawDialogRoute}

另请参阅：

- [showDialog]，用于显示 DialogRoute 的一种方式。
- [showGeneralDialog]，允许自定义对话框弹出方式。
- [showCupertinoDialog]，显示 iOS 风格的对话框。
- [DisplayFeatureSubScreen]，记录了 [DisplayFeature] 如何将屏幕拆分为多个子屏幕的具体细节。

## 构造函数

### new

```dart
DialogRoute({
  required BuildContext context,
  required WidgetBuilder builder,
  CapturedThemes? themes,
  super.barrierColor = Colors.black54,
  super.barrierDismissible,
  String? barrierLabel,
  bool useSafeArea = true,
  super.settings,
  super.requestFocus,
  super.anchorPoint,
  super.traversalEdgeBehavior,
  super.fullscreenDialog,
  AnimationStyle? animationStyle,
})
```

一个带有 Material 进入和退出动画、模态遮罩颜色以及模态遮罩行为（点击遮罩可关闭对话框）的对话框路由。
