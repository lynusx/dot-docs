---
title: SelectionListenerNotifier
slug: SelectionListenerNotifier-class
---

Notifies listeners when the selection under a [SelectionListener] has been changed.

This object is typically provided to a [SelectionListener].

## 实例属性

### registered
no setter
Whether this [SelectionListenerNotifier] has been registered to a [SelectionListener].

### selection
no setter
The details of the selection under the [SelectionListener] that owns this notifier.

Throws an exception if this notifier has not been registered to a [SelectionListener]. To check if a notifier has been registered to a [SelectionListener] use [registered].

## 实例方法

### addListener

```dart
void addListener(VoidCallback listener)
```

override
Calls the listener every time the [SelectionGeometry] of the selection changes under a [SelectionListener].

Listeners can be removed with [removeListener].

