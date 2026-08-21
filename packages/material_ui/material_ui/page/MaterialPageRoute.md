---
title: MaterialPageRoute
slug: MaterialPageRoute-class
---

一个模态路由，以与平台相适应的过渡方式替换整个屏幕。

{@macro material_ui.materialRouteTransitionMixin}

默认情况下，当模态路由被另一个路由替换时，先前的路由仍会保留在内存中。如果不需要保留，可以将 [maintainState] 设置为 false 以释放所有资源。

`fullscreenDialog` 属性指定进入的路由是否为全屏模态对话框。在 iOS 上，这类路由会从下往上进行动画过渡，而不是水平方向。

如果 `barrierDismissible` 为 true，则在键盘上按下 Esc 键会导致当前路由以 null 作为返回值被弹出。

类型 `T` 指定路由的返回类型；当路由通过 [Navigator.pop] 提供可选的 `result` 参数从栈中弹出时，可以提供该返回值。

另请参阅：

- [MaterialRouteTransitionMixin]，为此路由提供 Material 过渡效果。
- [MaterialPage]，此类对应的 [Page]。

## 构造函数

### new

```dart
MaterialPageRoute({
  required WidgetBuilder builder,
  super.settings,
  super.requestFocus,
  bool maintainState = true,
  super.fullscreenDialog,
  super.allowSnapshotting = true,
  super.barrierDismissible = false,
  super.traversalEdgeBehavior,
  super.directionalTraversalEdgeBehavior,
})
```

构造一个 MaterialPageRoute，其内容由 [builder] 定义。

## 实例属性

### builder

构建路由的主要内容。
