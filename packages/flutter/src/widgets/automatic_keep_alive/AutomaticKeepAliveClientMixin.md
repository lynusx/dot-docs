---
title: AutomaticKeepAliveClientMixin
slug: AutomaticKeepAliveClientMixin-mixin
---

一个为 [AutomaticKeepAlive] 的客户端提供便捷方法的 mixin。它与 [State] 子类配合使用，用于在惰性构建的列表中管理保持存活的行为。

该 mixin 通过在必要时自动发送 [KeepAliveNotification] 来简化与 [AutomaticKeepAlive] 的交互。子类必须实现 [wantKeepAlive] 来表明该组件是否应保持存活，并在其值发生变化时调用 [updateKeepAlive]。

该 mixin 内部管理着一个 [KeepAliveHandle]，用来将保持存活需求的变化通知给最近的 [AutomaticKeepAlive] 祖先。[AutomaticKeepAlive] 会监听该 mixin 发送的 [KeepAliveNotification]，并在子树不再于视口中可见时，动态地用 [KeepAlive] 组件将其包裹，以保留其状态。

子类必须实现 [wantKeepAlive]，且其 [build] 方法必须调用 `super.build`（不过应忽略其返回值）。

之后，每当 [wantKeepAlive] 的值发生变化（或可能发生变化）时，子类应调用 [updateKeepAlive]。

类型参数 `T` 是混入该类的 [State] 所对应的 [StatefulWidget] 子类的类型。

用于 [SliverList] 和 [SliverGrid] 的 [SliverChildBuilderDelegate] 与 [SliverChildListDelegate] delegate，以及对应的滚动视图 [ListView] 和 [GridView]，都有一个默认启用的 `addAutomaticKeepAlives` 特性。该特性会在每个子级周围插入 [AutomaticKeepAlive] 组件，这些组件又会根据 [KeepAliveNotification] 配置 [KeepAlive] 组件。

[TwoDimensionalChildBuilderDelegate] 和 [TwoDimensionalChildListDelegate] 也支持相同的 `addAutomaticKeepAlives` 特性。

{@tool dartpad}
本示例演示如何使用 [AutomaticKeepAliveClientMixin]，让某个组件即使滚出视图之外也能保持其状态存活。

** See code in examples/api/lib/widgets/keep_alive/automatic_keep_alive_client_mixin.0.dart **
{@end-tool}

另请参阅：

- [AutomaticKeepAlive]，监听来自该 mixin 的消息。
- [KeepAliveNotification]，该 mixin 发送的通知。
- [KeepAlive]，将某个子级标记为即使处于本会将其移除的惰性列表中，也需要保持存活。

## 实例属性

### wantKeepAlive

无 setter
当前实例是否应保持存活。

每当该 getter 的值发生变化时，都应调用 [updateKeepAlive]。

## 实例方法

### updateKeepAlive

```dart
void updateKeepAlive()
```

通过在适当时机触发 [KeepAliveNotification] 或 [KeepAliveHandle]，确保任何 [AutomaticKeepAlive] 祖先都处于正确的状态。
