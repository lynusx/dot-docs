---
title: ProxyElement
slug: ProxyElement-class
---

An [Element] that uses a [ProxyWidget] as its configuration.

## 构造函数

### new

```dart
ProxyElement(Widget widget)
```

Initializes fields for subclasses.

## 实例方法

### notifyClients

```dart
void notifyClients(covariant ProxyWidget oldWidget)
```

Notify other objects that the widget associated with this element has changed.

Called during [update] (via [updated]) after changing the widget associated with this element but before rebuilding this element.

### updated

```dart
void updated(covariant ProxyWidget oldWidget)
```

Called during build when the [widget] has changed.

By default, calls [notifyClients]. Subclasses may override this method to avoid calling [notifyClients] unnecessarily (e.g. if the old and new widgets are equivalent).

