---
title: ChildBackButtonDispatcher
slug: ChildBackButtonDispatcher-class
---

A variant of [BackButtonDispatcher] which listens to notifications from a parent back button dispatcher, and can take priority from its parent for the handling of such notifications.

Useful when [Router]s are being nested within each other.

Use [Router.of] to obtain a reference to the nearest ancestor [Router], from which the [Router.backButtonDispatcher] can be found, and then used as the [parent] of the [ChildBackButtonDispatcher].

## 构造函数

### new

```dart
ChildBackButtonDispatcher(BackButtonDispatcher parent)
```

Creates a back button dispatcher that acts as the child of another.

## 实例属性

### parent
The back button dispatcher that this object will attempt to take priority over when [takePriority] is called.

The parent must have a listener registered before this child object can have its [takePriority] or [deferTo] methods used.

## 实例方法

### notifiedByParent

```dart
Future<bool> notifiedByParent(Future<bool> defaultValue)
```

The parent of this child back button dispatcher decide to let this child to handle the invoke the callback request in [BackButtonDispatcher.invokeCallback].

Return a boolean future with true if this child will handle the request; otherwise, return a boolean future with false.

