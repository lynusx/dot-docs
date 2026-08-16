---
title: NavigatorPopHandler
slug: NavigatorPopHandler-class
---

支持处理系统返回手势。

通常包裹一个嵌套的 [Navigator] 组件，使其能够在 [onPopWithResult] 回调中处理系统返回手势。

类型参数 `<T>` 表示 [Route] 返回值的类型，该值会被传递给 [onPopWithResult]。

{@tool dartpad}
此示例演示了在使用嵌套 [Navigator] 时，如何用此组件正确处理系统返回手势。

** See code in examples/api/lib/widgets/navigator_pop_handler/navigator_pop_handler.0.dart **
{@end-tool}

{@tool dartpad}
此示例演示了当底部导航栏的每个标签页各自拥有独立的嵌套 [Navigator] 时，如何用此组件正确处理系统返回手势。

** See code in examples/api/lib/widgets/navigator_pop_handler/navigator_pop_handler.1.dart **
{@end-tool}

另请参阅：

- [PopScope]，它允许切换 [Navigator] 是否具备处理 pop 的能力。
- [NavigationNotification]，它指示某个子树中的 [Navigator] 是否能够处理 pop。

## 构造函数

### new

```dart
const NavigatorPopHandler({
  Key? key,
  VoidCallback? onPop,
  PopResultCallback<T>? onPopWithResult,
  bool enabled = true,
  required Widget child,
})
```

创建一个 [NavigatorPopHandler] 实例。

## 实例属性

### child

放置在组件树中此组件之下的组件。

通常这是一个会在 [onPopWithResult] 被调用时处理 pop 的 [Navigator]。

### enabled

此组件处理系统返回手势的能力是否被启用。

为 false 时，不会对系统返回手势产生任何影响。若提供了 [onPop]，它仍会被调用。

例如，当嵌套的 [Navigator] 不再处于活动状态但仍保留在组件树中时（例如处于一个非活动标签页中），可以使用此属性。

默认为 true。

### onPop

当发生一个可处理的 pop 事件时调用。

例如，当 [child] 中的 [Navigator] 的路由栈上有多个路由时，pop 是可处理的；当只有单个路由时则不可处理，此时 [onPop] 不会被调用。

通常用它来 pop [child] 中的 [Navigator]。完整示例请参阅 [NavigatorPopHandler] 上的示例代码。

### onPopWithResult

当发生一个可处理的 pop 事件时调用。

例如，当 [child] 中的 [Navigator] 的路由栈上有多个路由时，pop 是可处理的；当只有单个路由时则不可处理，此时 [onPopWithResult] 不会被调用。

通常用它来 pop [child] 中的 [Navigator]。完整示例请参阅 [NavigatorPopHandler] 上的示例代码。

传入的 `result` 是被 pop 的 [Route] 的结果。
