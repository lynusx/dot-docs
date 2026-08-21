---
title: MaterialPage
slug: MaterialPage-class
---

一个创建 Material 风格 [PageRoute] 的页面。

{@macro material_ui.materialRouteTransitionMixin}

默认情况下，当所创建的路由被另一个路由替换时，先前的路由仍会保留在内存中。如果不需要保留，可以将 [maintainState] 设置为 false 以释放所有资源。

`fullscreenDialog` 属性指定所创建的路由是否为全屏模态对话框。在 iOS 上，这类路由会从下往上进行动画过渡，而不是水平方向。

类型 `T` 指定路由的返回类型；当路由通过 [Navigator.transitionDelegate]，在 [TransitionDelegate.resolve] 中向 [RouteTransitionRecord.markForPop] 提供可选的 `result` 参数弹出时，可以提供该返回值。

另请参阅：

- [MaterialPageRoute]，此类对应的 [PageRoute] 版本

## 构造函数

### new

```dart
const MaterialPage({
  required Widget child,
  bool maintainState = true,
  bool fullscreenDialog = false,
  bool allowSnapshotting = true,
  super.key,
  super.canPop,
  super.onPopInvoked,
  super.name,
  super.arguments,
  super.restorationId,
})
```

创建一个 Material 页面。

## 实例属性

### allowSnapshotting

{@macro flutter.widgets.TransitionRoute.allowSnapshotting}

### child

由此页面创建的 [Route] 中要显示的内容。

### fullscreenDialog

{@macro flutter.widgets.PageRoute.fullscreenDialog}

### maintainState

{@macro flutter.widgets.ModalRoute.maintainState}
