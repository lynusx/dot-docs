---
title: AutomaticKeepAlive
slug: AutomaticKeepAlive-class
---

允许子树在惰性列表中请求保持存活。

该组件与 [KeepAlive] 类似，但不是通过显式配置，而是监听来自 [child] 及其他后代的 [KeepAliveNotification] 消息。

只要还存在一个或多个已发送 [KeepAliveNotification] 但尚未触发其 [KeepAliveNotification.handle] 的后代，该子树就会保持存活。

要发送这些通知，可考虑使用 [AutomaticKeepAliveClientMixin]。

用于 [SliverList] 和 [SliverGrid] 的 [SliverChildBuilderDelegate] 与 [SliverChildListDelegate] delegate，以及对应的滚动视图 [ListView] 和 [GridView]，都有一个默认启用的 `addAutomaticKeepAlives` 特性。该特性会在每个子级周围插入 [AutomaticKeepAlive] 组件，这些组件又会根据 [KeepAliveNotification] 配置 [KeepAlive] 组件。

[TwoDimensionalChildBuilderDelegate] 和 [TwoDimensionalChildListDelegate] 也支持相同的 `addAutomaticKeepAlives` 特性。

{@tool dartpad}
本示例演示如何将 [AutomaticKeepAlive] 组件与 [AutomaticKeepAliveClientMixin] 结合使用，以便在可滚动列表中有选择地保留各个条目的状态。

通常情况下，像 [ListView.builder] 这样的惰性构建列表中的组件，在离开可见区域后会被销毁以保持性能。这意味着 [StatefulWidget] 内的任何状态，除非被显式保留，否则都会丢失。

在本示例中，每个列表条目都是一个包含计数器和递增按钮的 [StatefulWidget]。为了（根据索引）有选择地保留部分条目的状态，本示例使用了 [AutomaticKeepAlive] 组件与 [AutomaticKeepAliveClientMixin]：

- 条目 state 类中的 `wantKeepAlive` getter，对偶数索引的条目返回 true，表示应保留其状态。
- 对奇数索引的条目，`wantKeepAlive` 返回 false，因此这些条目滚出视图后其状态不会被保留。

** See code in examples/api/lib/widgets/keep_alive/automatic_keep_alive.0.dart **
{@end-tool}

另请参阅：

- [AutomaticKeepAliveClientMixin]，一个为 [AutomaticKeepAlive] 的客户端提供便捷方法的 mixin，与 [State] 子类配合使用。
- [KeepAlive]，将某个子级标记为即使处于本会将其移除的惰性列表中，也需要保持存活。

## 构造函数

### new

```dart
const AutomaticKeepAlive({Key? key, required Widget child})
```

创建一个监听 [KeepAliveNotification] 并据此适当维护一个 [KeepAlive] 组件的组件。

## 实例属性

### child

树中位于该组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}
