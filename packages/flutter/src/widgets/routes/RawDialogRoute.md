---
title: RawDialogRoute
slug: RawDialogRoute-class
---

一个通用的对话框路由,允许自定义对话框弹出的相关内容。

它在内部被 [showGeneralDialog] 使用,也可以直接被压入 [Navigator] 堆栈,以启用状态恢复。有关状态恢复的应用示例,参见 [showGeneralDialog]。

该函数接受一个 `pageBuilder`,通常用于构建一个对话框。对话框下方的内容会被 [ModalBarrier] 变暗。`builder` 返回的 widget 与最初调用 `showDialog` 的位置不共享同一个 context。如果对话框需要动态更新,请使用 [StatefulBuilder] 或自定义的 [StatefulWidget]。

`barrierDismissible` 参数用于指示点击遮罩层是否会关闭该对话框。默认为 `true`,且不能为 `null`。

`barrierColor` 参数用于指定使对话框下方内容变暗的模态遮罩层的颜色。如果为 `null`,则使用默认颜色 `Colors.black54`。

`settings` 参数定义了该路由的设置。详见 [RouteSettings]。

{@template flutter.widgets.RawDialogRoute}
[DisplayFeature] 可以将屏幕拆分为多个子屏幕。系统会使用距离 [anchorPoint] 最近的那个子屏幕来渲染内容。

如果未提供 [anchorPoint],则会使用 [Directionality]：

- 对于 [TextDirection.ltr],[anchorPoint] 为 `Offset.zero`,这会使内容出现在左上方的子屏幕中。
- 对于 [TextDirection.rtl],[anchorPoint] 为 `Offset(double.maxFinite, 0)`,这会使内容出现在右上方的子屏幕中。

如果未提供 [anchorPoint],且组件树中不存在 [Directionality] 祖先 widget,该 widget 会在调试模式下构建时触发断言。
{@endtemplate}

另请参阅：

- [DisplayFeatureSubScreen],其中记录了 [DisplayFeature] 如何将屏幕拆分为多个子屏幕的具体细节。
- [showGeneralDialog],一种显示 RawDialogRoute 的方式。
- [showDialog],一种显示 DialogRoute 的方式。
- [showCupertinoDialog],用于显示 iOS 风格的对话框。

## 构造函数

### new

```dart
RawDialogRoute({
  required RoutePageBuilder pageBuilder,
  bool barrierDismissible = true,
  Color? barrierColor = const Color(0x80000000),
  String? barrierLabel,
  Duration transitionDuration = const Duration(milliseconds: 200),
  RouteTransitionsBuilder? transitionBuilder,
  RouteSettings? settings,
  bool? requestFocus,
  Offset? anchorPoint,
  TraversalEdgeBehavior? traversalEdgeBehavior,
  TraversalEdgeBehavior? directionalTraversalEdgeBehavior,
  bool fullscreenDialog = false,
})
```

一个通用的对话框路由,允许自定义对话框弹出的相关内容。

## 实例属性

### anchorPoint

{@macro flutter.widgets.DisplayFeatureSubScreen.anchorPoint}

### fullscreenDialog

override
{@template flutter.widgets.RawDialogRoute.fullscreenDialog}
该路由是否为全屏对话框。

在 Material 和 Cupertino 中,全屏会使应用栏（app bar）显示关闭按钮而不是返回按钮。在 iOS 上,对话框的过渡动画有所不同,并且也无法通过返回滑动手势关闭。
{@endtemplate}
