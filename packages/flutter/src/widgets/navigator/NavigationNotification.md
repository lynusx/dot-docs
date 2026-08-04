---
title: NavigationNotification
slug: NavigationNotification-class
---

A notification that a change in navigation has taken place.

Specifically, this notification indicates that at least one of the following has occurred:

- That route stack of a [Navigator] has changed in any way.
- The ability to pop has changed, such as controlled by [PopScope].

## 构造函数

### new

```dart
const NavigationNotification({required bool canHandlePop})
```

Creates a notification that some change in navigation has happened.

## 实例属性

### canHandlePop
Indicates that the originator of this [Notification] is capable of handling a navigation pop.

