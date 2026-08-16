---
title: ScrollNotificationCallback
slug: ScrollNotificationCallback-typedef
---

```dart
typedef ScrollNotificationCallback =
    void Function(ScrollNotification notification)
```

[ScrollNotificationObserver] 所使用的 [ScrollNotification] 监听器。

[ScrollNotificationObserver] 与 [NotificationListener] 类似，不同之处在于它支持一个监听器列表而非单个监听器，且其监听器无条件执行，不需要通过布尔返回值来判断是否继续传播。
