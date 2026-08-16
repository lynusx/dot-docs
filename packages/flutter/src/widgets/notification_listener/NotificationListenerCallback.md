---
title: NotificationListenerCallback
slug: NotificationListenerCallback-typedef
---

```dart
typedef NotificationListenerCallback<T extends Notification> =
    bool Function(T notification)
```

[Notification] 监听器的函数签名。

返回 true 以取消通知的冒泡传递；返回 false 则允许该通知继续分发给更上层的祖先。

在 [ListView]、[NestedScrollView]、[GridView] 或任意滚动组件中监听滚动事件时，[NotificationListener] 会很有用。由 [NotificationListener.onNotification] 使用。
