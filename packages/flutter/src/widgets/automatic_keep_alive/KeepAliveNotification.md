---
title: KeepAliveNotification
slug: KeepAliveNotification-class
---

表示该通知所冒泡经过的子树必须保持存活，即使按优化策略它通常会被丢弃。

例如，一个获得焦点的文本字段可能会发送该通知，以表明即使用户将该字段滚出屏幕，它也不应被销毁。

每个 [KeepAliveNotification] 都配置有一个 [handle]，它由一个 [Listenable] 构成，当该子树不再需要保持存活时会被触发。

只要发送该通知的组件从树中被移除（在 [State.deactivate] 中），就应触发 [handle]。如果该组件随后被重建、且仍需要保持存活，则应在构建期间立即发送一个新的通知（可以使用同一个 [Listenable]）。

该通知由 [AutomaticKeepAlive] 组件监听，[SliverList]（以及 [ListView]）和 [SliverGrid]（以及 [GridView]）组件会自动将其添加到树中。

如果没有按上述方式触发 [handle]，很可能导致 [AutomaticKeepAlive] 无法准确追踪该组件是否应保持存活，从而造成内存泄漏或数据丢失。例如，如果请求保持存活的组件从子树中被移除，但在移除过程中没有触发其 [Listenable]，那么该子树会一直保持存活，直到该列表本身被销毁为止。同样，如果 [Listenable] 在该组件仍需要保持存活期间被触发，但没有立即发送新的 [KeepAliveNotification]，那么该组件就有可能在仍需保持存活的情况下被垃圾回收。

在同一个 [AutomaticKeepAlive] 中，若未在发送第二个通知之前触发某个 [handle]，却在两个 [KeepAliveNotification] 中使用同一个 [handle]，则属于错误用法。

如果想要更便捷地与 [AutomaticKeepAlive] 组件交互，可考虑使用内部会用到 [KeepAliveNotification] 的 [AutomaticKeepAliveClientMixin]。

## 构造函数

### new

```dart
const KeepAliveNotification(Listenable handle)
```

创建一个通知，表示某个子树必须保持存活。

## 实例属性

### handle

一个 [Listenable]，会在发送该通知的组件不再需要保持存活时通知其客户端。

只要发送通知的组件从树中被移除（在 [State.deactivate] 中），就应触发该 [Listenable]。如果该组件随后被重建、且仍需要保持存活，则应在构建期间立即发送一个新的通知（可以使用同一个 [Listenable]）。

另请参阅：

- [KeepAliveHandle]，一个便于配合该属性使用的便捷类。
