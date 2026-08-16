---
title: LayoutChangedNotification
slug: LayoutChangedNotification-class
---

表示接收该通知的对象的某个后代节点的布局已经以某种方式发生了变化，因此关于该布局的任何假设都已不再成立。

例如，在尝试对齐多个后代节点时，这个通知会很有用。

要监听子树中的通知，请使用 [NotificationListener<LayoutChangedNotification>]。

要发送通知，请对想要发送的通知调用 [dispatch]。该通知会被投递给给定 [BuildContext] 的所有祖先节点中、具有相应类型参数的 [NotificationListener] 组件。

在 widgets 库中，只有 [SizeChangedLayoutNotifier] 类和 [Scrollable] 类会发送该通知（具体来说，它们分别发送 [SizeChangedLayoutNotification] 和 [ScrollNotification]）。过渡动画（transitions）则不会发送该通知。在 build 方法中改变自身的布局并不会自动触发该通知的发送。如果某个祖先节点期望在任何布局变化时都能收到通知，请确保要么只使用永远不会改变布局的组件，要么使用会在适当时机通知其祖先节点的组件，或者在适当时机自行发送通知。

另外，由于该通知是在布局发生变化时发送的，它只适用于依赖布局的绘制效果。举例来说，如果用该通知来改变 build，那么效果总会落后一帧，看起来会相当难看且有卡顿感。

## 构造函数

### new

```dart
const LayoutChangedNotification()
```

创建一个新的 [LayoutChangedNotification]。
