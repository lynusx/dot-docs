---
title: KeepAlive
slug: KeepAlive-class
---

将子组件标记为需要保持存活，即使它位于一个原本会将其移除的懒加载列表中。

该组件用于 [RenderAbstractViewport]（如 [Viewport] 或 [TwoDimensionalViewport]），以管理那些即使被滚出视图之外也需要保持存活的组件的生命周期。

与 [SliverList] 和 [SliverGrid] 搭配使用的 [SliverChildBuilderDelegate] 与 [SliverChildListDelegate] 委托，以及对应的滚动视图 [ListView] 和 [GridView]，都有一个默认启用的 `addAutomaticKeepAlives` 特性。该特性会在每个子组件周围插入 [AutomaticKeepAlive] 组件，后者会根据 [KeepAliveNotification] 通知来配置 [KeepAlive] 组件。

[TwoDimensionalChildBuilderDelegate] 和 [TwoDimensionalChildListDelegate] 同样支持 `addAutomaticKeepAlives` 特性。

保持存活的行为既可以通过直接使用 [KeepAlive]，也可以依赖通知来管理。为方便起见，可以将 [AutomaticKeepAliveClientMixin] 混入 [State] 子类中。更多细节请参阅 [AutomaticKeepAliveClientMixin] 的文档。

{@tool dartpad}
此示例演示了如何使用 [KeepAlive] 组件在列表项被滚出视图之外时保留 [ListView] 中各个列表项的状态。

默认情况下，[ListView.builder] 只会保持视口中当前可见的组件存活。当某一项滚出视图后，它可能会被销毁以释放资源。如果不做显式保留，这会导致有状态组件（[StatefulWidget]）的状态丢失。

在此示例中，列表中的每一项都是一个维护计数器的 [StatefulWidget]。点击“+”按钮会使计数器递增。为了有选择地保留状态，每一项都被包裹在一个 [KeepAlive] 组件中，其 keepAlive 参数根据该项的索引来设置：

- 对于偶数索引的项，`keepAlive: true`，因此即使滚出屏幕，其状态也会被保留。
- 对于奇数索引的项，`keepAlive: false`，因此当它们不再可见时，其状态会被丢弃。

** See code in examples/api/lib/widgets/keep_alive/keep_alive.0.dart **
{@end-tool}

另请参阅：

- [AutomaticKeepAlive]：允许子树请求在懒加载列表中保持存活。
- [AutomaticKeepAliveClientMixin]：一个为 [AutomaticKeepAlive] 的客户端提供便捷方法的混入（mixin）。与 [State] 子类搭配使用。

## 构造函数

### new

```dart
const KeepAlive({Key? key, required bool keepAlive, required Widget child})
```

将子组件标记为需要保持存活。

## 实例属性

### keepAlive

是否保持子组件存活。

如果为 false，则效果等同于省略了该组件。
