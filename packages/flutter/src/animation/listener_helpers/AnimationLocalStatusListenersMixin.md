---
title: AnimationLocalStatusListenersMixin
slug: AnimationLocalStatusListenersMixin-mixin
---

A mixin that implements the addStatusListener/removeStatusListener protocol and notifies all the registered listeners when notifyStatusListeners is called.

This mixin requires that the mixing class provide methods [didRegisterListener] and [didUnregisterListener]. Implementations of these methods can be obtained by mixing in another mixin from this library, such as [AnimationLazyListenerMixin].

## 实例方法

### addStatusListener

```dart
void addStatusListener(AnimationStatusListener listener)
```

Calls listener every time the status of the animation changes.

Listeners can be removed with [removeStatusListener].

### clearStatusListeners

```dart
void clearStatusListeners()
```

Removes all listeners added with [addStatusListener].

This method is typically called from the `dispose` method of the class using this mixin if the class also uses the [AnimationEagerListenerMixin].

Calling this method will not trigger [didUnregisterListener].

### didRegisterListener

```dart
void didRegisterListener()
```

Called immediately before a status listener is added via [addStatusListener].

At the time this method is called the registered listener is not yet notified by [notifyStatusListeners].

### didUnregisterListener

```dart
void didUnregisterListener()
```

Called immediately after a status listener is removed via [removeStatusListener].

At the time this method is called the removed listener is no longer notified by [notifyStatusListeners].

### notifyStatusListeners

```dart
void notifyStatusListeners(AnimationStatus status)
```

Calls all the status listeners.

If listeners are added or removed during this function, the modifications will not change which listeners are called during this iteration.

### removeStatusListener

```dart
void removeStatusListener(AnimationStatusListener listener)
```

Stops calling the listener every time the status of the animation changes.

Listeners can be added with [addStatusListener].

