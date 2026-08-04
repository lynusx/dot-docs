---
title: ScrollNotificationObserverState
slug: ScrollNotificationObserverState-class
---

The listener list state for a [ScrollNotificationObserver] returned by [ScrollNotificationObserver.of].

[ScrollNotificationObserver] is similar to [NotificationListener]. It supports a listener list instead of just a single listener and its listeners run unconditionally, they do not require a gating boolean return value.

## 实例方法

### addListener

```dart
void addListener(ScrollNotificationCallback listener)
```

Add a [ScrollNotificationCallback] that will be called each time a descendant scrolls.

### removeListener

```dart
void removeListener(ScrollNotificationCallback listener)
```

Remove the specified [ScrollNotificationCallback].

