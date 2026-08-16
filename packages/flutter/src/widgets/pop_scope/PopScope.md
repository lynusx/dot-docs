---
title: PopScope
slug: PopScope-class
---

管理返回导航手势。

泛型类型应与外层 [Route] 的泛型类型相匹配，或是其超类型。例如，如果外层 Route 是 `MaterialPageRoute<int>`，可以用 `int` 或 `int` 的任意超类型来定义 [PopScope]。

[canPop] 参数设为 `false` 时会禁用返回手势。

[onPopInvokedWithResult] 参数会在尝试 pop 导航时报告，`didPop` 表示此次导航是否成功。`result` 包含 pop 的结果。

Android 有一种系统返回手势，即从屏幕边缘附近向内滑动。Android 会在传递给 Flutter 之前先识别该手势。iOS 也有类似手势，但它是由 Flutter 中的 [CupertinoRouteTransitionMixin] 识别的，而非 iOS 本身，因此它不属于系统返回手势。

如果 [canPop] 为 false，系统返回手势将不会把该路由从外层 [Navigator] 中弹出。[onPopInvokedWithResult] 仍会被调用，且 `didPop` 为 `false`。在 iOS 上，如果使用 [CupertinoRouteTransitionMixin] 且 [canPop] 设为 false，则根本不会检测到任何手势，因此 [onPopInvokedWithResult] 也不会被调用。以编程方式尝试 pop 导航同样会触发 [onPopInvokedWithResult] 调用，`didPop` 表示成功还是失败。

如果 [canPop] 为 true，系统返回手势会像往常一样使外层 [Navigator] 接收到 pop。[onPopInvokedWithResult] 会被调用，`didPop` 为 true，除非 pop 因与 [PopScope] 无关的原因失败，此时 `didPop` 为 false。

{@tool dartpad}
本示例演示了在导航离开某个页面前显示确认对话框。

** See code in examples/api/lib/widgets/pop_scope/pop_scope.0.dart **
{@end-tool}

{@tool dartpad}
本示例演示了如何使用 PopScope 包裹可能带结果 pop 页面的组件。

** See code in examples/api/lib/widgets/pop_scope/pop_scope.1.dart **
{@end-tool}

另请参阅：

- [NavigatorPopHandler]：在嵌套 [Navigator] 的简单场景下，处理系统返回手势的更简洁方式。
- [Form.canPop] 和 [Form.onPopInvokedWithResult]：可用于处理表单存在未保存数据时的系统返回手势。
- [ModalRoute.registerPopEntry] 和 [ModalRoute.unregisterPopEntry]：本组件借助它们与 Flutter 的导航系统集成。

## 构造函数

### new

```dart
const PopScope({
  Key? key,
  required Widget child,
  bool canPop = true,
  PopInvokedWithResultCallback<T>? onPopInvokedWithResult,
  PopInvokedCallback? onPopInvoked,
})
```

创建一个组件，注册一个回调，用于否决用户关闭外层 [ModalRoute] 的尝试。

## 实例属性

### canPop

{@template flutter.widgets.PopScope.canPop}
为 false 时，阻止当前路由被 pop。

这也包括根路由——如果根路由被 pop，Flutter 应用就会退出。

如果一个路由的组件子树中出现了多个 [PopScope] 组件，那么必须每一个的 `canPop` 都为 `true`，该路由才能被 pop。

此布尔值为 false 时，[Android 的预测式返回手势](https://developer.android.com/guide/navigation/predictive-back-gesture)功能将不会播放动画。
{@endtemplate}

### child

该组件在树中的下一级子组件。

{@macro flutter.widgets.ProxyWidget.child}

### onPopInvoked

在路由的 pop 操作被处理后调用。

在此方法被调用时，已经无法阻止 pop 的发生——pop 已经发生了。要提前禁用 pop，请使用 [canPop]。

即使 pop 被取消，此方法仍会被调用。当相关的 [Route.popDisposition] 返回 false 时，pop 就会被取消，例如 [PopScope] 上的 [canPop] 被设为 false 的情况。`didPop` 参数表示返回导航是否真正成功完成。

### onPopInvokedWithResult

{@template flutter.widgets.PopScope.onPopInvokedWithResult}
在路由的 pop 操作被处理后调用。
{@endtemplate}

在此方法被调用时，已经无法阻止 pop 的发生——pop 已经发生了。要提前禁用 pop，请使用 [canPop]。

即使 pop 被取消，此方法仍会被调用。当相关的 [Route.popDisposition] 返回 false 时，pop 就会被取消，例如 [PopScope] 上的 [canPop] 被设为 false 的情况。`didPop` 参数表示返回导航是否真正成功完成。

`result` 包含 pop 的结果。

另请参阅：

- [Route.onPopInvokedWithResult]：与此类似。
