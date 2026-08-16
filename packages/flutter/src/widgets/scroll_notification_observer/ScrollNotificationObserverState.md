---
title: ScrollNotificationObserverState
slug: ScrollNotificationObserverState-class
---

[ScrollNotificationObserver.of] 返回的、对应 [ScrollNotificationObserver] 的监听器列表状态。

[ScrollNotificationObserver] 与 [NotificationListener] 类似。它支持一个监听器列表，而不仅仅是单个监听器，并且其监听器的运行是无条件的，不需要通过布尔返回值来控制是否继续冒泡。

## 实例方法

### addListener

```dart
void addListener(ScrollNotificationCallback listener)
```

添加一个 [ScrollNotificationCallback]，它会在每次后代滚动时被调用。

### removeListener

```dart
void removeListener(ScrollNotificationCallback listener)
```

移除指定的 [ScrollNotificationCallback]。
