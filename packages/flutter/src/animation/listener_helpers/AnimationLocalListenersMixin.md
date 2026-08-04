---
title: AnimationLocalListenersMixin
slug: AnimationLocalListenersMixin-mixin
---

A mixin that implements the [addListener]/[removeListener] protocol and notifies all the registered listeners when [notifyListeners] is called.

This mixin requires that the mixing class provide methods [didRegisterListener] and [didUnregisterListener]. Implementations of these methods can be obtained by mixing in another mixin from this library, such as [AnimationLazyListenerMixin].

## 实例方法

### addListener

```dart
void addListener(VoidCallback listener)
```

Calls the listener every time the value of the animation changes.

Listeners can be removed with [removeListener].

### clearListeners

```dart
void clearListeners()
```

Removes all listeners added with [addListener].

This method is typically called from the `dispose` method of the class using this mixin if the class also uses the [AnimationEagerListenerMixin].

Calling this method will not trigger [didUnregisterListener].

### didRegisterListener

```dart
void didRegisterListener()
```

Called immediately before a listener is added via [addListener].

At the time this method is called the registered listener is not yet notified by [notifyListeners].

### didUnregisterListener

```dart
void didUnregisterListener()
```

Called immediately after a listener is removed via [removeListener].

At the time this method is called the removed listener is no longer notified by [notifyListeners].

### notifyListeners

```dart
void notifyListeners()
```

Calls all the listeners.

If listeners are added or removed during this function, the modifications will not change which listeners are called during this iteration.

### removeListener

```dart
void removeListener(VoidCallback listener)
```

Stop calling the listener every time the value of the animation changes.

Listeners can be added with [addListener].

