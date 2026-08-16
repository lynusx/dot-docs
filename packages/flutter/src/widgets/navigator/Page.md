---
title: Page
slug: Page-class
---

描述一个 [Route] 的配置。

类型参数 `T` 是对应 [Route] 的返回类型，会被 [Route.currentResult]、[Route.popped] 和 [Route.didPop] 使用。

[canPop] 和 [onPopInvoked] 用于拦截出栈（pop）操作。

{@tool dartpad}
此示例演示了如何使用 [canPop] 和 [onPopInvoked] 来拦截出栈操作。

** See code in examples/api/lib/widgets/page/page_can_pop.0.dart **
{@end-tool}

另请参阅：

- [Navigator.pages]，它接受一个 [Page] 列表并更新其路由历史。

## 构造函数

### new

```dart
const Page({
  LocalKey? key,
  String? name,
  Object? arguments,
  String? restorationId,
  bool canPop = true,
  PopInvokedWithResultCallback<T> onPopInvoked = _defaultPopInvokedHandler,
})
```

创建一个页面，并为子类初始化 [key]。

## 实例属性

### canPop

为 false 时，会阻止关联的路由被出栈（pop）。

如果对 Navigator 中的第一个页面将其设为 false，会阻止 Flutter 应用退出。

如果某个路由的组件子树中存在任何 [PopScope] 组件，那么除了这里的 canPop 之外，这些组件各自的 `canPop` 也都必须为 `true`，该路由才能出栈。

### key

与此页面关联的 key。

该 key 会在 [canUpdate] 中用于比较页面。

### onPopInvoked

在关联路由上的出栈（pop）操作被处理之后调用。

在此方法被调用时，已经无法阻止出栈发生了——出栈已经完成。要提前禁止出栈，请使用 [canPop]。

即使出栈被取消，这个方法仍然会被调用。当关联的 [Route.popDisposition] 返回 false，或者 [canPop] 被设为 false 时，出栈就会被取消。`didPop` 参数表明返回导航是否真正成功发生。

### restorationId

用于保存和恢复此页面所配置 [Route] 状态的恢复 ID（restoration ID）。

如果未提供恢复 ID，该 [Route] 将不会恢复其状态。

另请参阅：

- [RestorationManager]，其中解释了 Flutter 中状态恢复的工作原理。

## 实例方法

### canUpdate

```dart
bool canUpdate(Page<dynamic> other)
```

此页面是否可以用 [other] 页面来更新。

如果两个页面拥有相同的 [runtimeType] 和 [key]，就认为它们是可以互相更新的。

### createRoute

```dart
Route<T> createRoute(BuildContext context)
```

创建与此页面对应的 [Route]。

创建出的 [Route] 的 [Route.settings] 属性必须被设为此 [Page]。
