---
title: AnimationWithParentMixin
slug: AnimationWithParentMixin-mixin
---

Implements most of the [Animation] interface by deferring its behavior to a given [parent] Animation.

To implement an [Animation] that is driven by a parent, it is only necessary to mix in this class, implement [parent], and implement `T get value`.

To define a mapping from values in the range 0..1, consider subclassing [Tween] instead.

## 实例属性

### parent
no setter
The animation whose value this animation will proxy.

This animation must remain the same for the lifetime of this object. If you wish to proxy a different animation at different times, consider using [ProxyAnimation].

### status
no setter
The current status of this animation.

## 实例方法

### addListener

```dart
void addListener(VoidCallback listener)
```

Calls the listener every time the value of the animation changes.

Listeners can be removed with [removeListener].

### addStatusListener

```dart
void addStatusListener(AnimationStatusListener listener)
```

Calls listener every time the status of the animation changes.

Listeners can be removed with [removeStatusListener].

### removeListener

```dart
void removeListener(VoidCallback listener)
```

Stop calling the listener every time the value of the animation changes.

Listeners can be added with [addListener].

### removeStatusListener

```dart
void removeStatusListener(AnimationStatusListener listener)
```

Stops calling the listener every time the status of the animation changes.

Listeners can be added with [addStatusListener].

