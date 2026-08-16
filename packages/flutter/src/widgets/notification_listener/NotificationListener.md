---
title: NotificationListener
slug: NotificationListener-class
---

一个监听在组件树中向上冒泡的 [Notification] 的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=cAnFbFoGM50}

只有当通知的 [runtimeType] 是 `T` 的子类型时，才会触发 [onNotification] 回调。

要发送通知，请使用 [Notification.dispatch] 方法。

## 构造函数

### new

```dart
const NotificationListener({
  Key? key,
  required Widget child,
  NotificationListenerCallback<T>? onNotification,
})
```

创建一个监听通知的组件。

## 实例属性

### onNotification

当树中该位置收到相应类型的通知时调用。

返回 true 以取消通知的继续冒泡；返回 false 则允许通知继续投递给更上层的祖先节点。

不同通知的发送时机也不同，主要有两种情况：在帧与帧之间发送，以及在布局过程中发送。

对于在布局过程中发送的通知（例如继承自 [LayoutChangedNotification] 的通知），在响应该通知时调用 [State.setState] 已经为时已晚（因为按照定义，既然通知是在树中向上冒泡的，那么此时布局正在某个后代节点中进行）。对于依赖布局的组件，可以考虑改用 [LayoutBuilder]。
