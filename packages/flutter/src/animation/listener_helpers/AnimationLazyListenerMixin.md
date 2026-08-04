---
title: AnimationLazyListenerMixin
slug: AnimationLazyListenerMixin-mixin
---

A mixin that helps listen to another object only when this object has registered listeners.

This mixin provides implementations of [didRegisterListener] and [didUnregisterListener], and therefore can be used in conjunction with mixins that require these methods, [AnimationLocalListenersMixin] and [AnimationLocalStatusListenersMixin].

## 实例属性

### isListening
no setter
Whether there are any listeners.

## 实例方法

### didRegisterListener

```dart
void didRegisterListener()
```

Calls [didStartListening] every time a registration of a listener causes an empty list of listeners to become non-empty.

See also:

- [didUnregisterListener], which may cause the listener list to become empty again, and in turn cause this method to call [didStartListening] again.

### didStartListening

```dart
void didStartListening()
```

Called when the number of listeners changes from zero to one.

### didStopListening

```dart
void didStopListening()
```

Called when the number of listeners changes from one to zero.

### didUnregisterListener

```dart
void didUnregisterListener()
```

Calls [didStopListening] when an only remaining listener is unregistered, thus making the list empty.

See also:

- [didRegisterListener], which causes the listener list to become non-empty.

