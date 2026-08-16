---
title: PageRoute
slug: PageRoute-class
---

替换整个屏幕的模态路由。

[PageRouteBuilder] 子类提供了一种通过回调创建 [PageRoute] 的方式，而不需要通过子类化来定义新的类。

如果 `barrierDismissible` 为 true，按下键盘上的 Esc 键会使当前路由以 null 作为返回值被弹出（pop）。

另请参阅：

- [Route]，其中记录了泛型类型参数 `T` 的含义。

## 构造函数

### new

```dart
PageRoute({
  RouteSettings? settings,
  bool? requestFocus,
  TraversalEdgeBehavior? traversalEdgeBehavior,
  TraversalEdgeBehavior? directionalTraversalEdgeBehavior,
  bool fullscreenDialog = false,
  bool allowSnapshotting = true,
  bool barrierDismissible = false,
})
```

创建一个替换整个屏幕的模态路由。

## 实例属性

### fullscreenDialog

override
{@template flutter.widgets.PageRoute.fullscreenDialog}
此页面路由是否为全屏对话框。

在 Material 和 Cupertino 中，全屏会使应用栏（app bar）显示关闭按钮而不是返回按钮。在 iOS 上，对话框的过渡动画方式不同，也无法通过返回滑动手势来关闭。
{@endtemplate}
