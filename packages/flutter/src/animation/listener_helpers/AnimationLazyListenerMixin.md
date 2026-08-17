---
title: AnimationLazyListenerMixin
slug: AnimationLazyListenerMixin-mixin
---

一个混入（mixin），帮助仅在此对象已注册监听器时才监听另一个对象。

此混入提供了 [didRegisterListener] 和 [didUnregisterListener] 的实现，因此可以与需要这些方法的混入（如 [AnimationLocalListenersMixin] 和 [AnimationLocalStatusListenersMixin]）搭配使用。

## 实例属性

### isListening

无设置器
是否存在任何监听器。

## 实例方法

### didRegisterListener

```dart
void didRegisterListener()
```

每当注册一个监听器使监听器列表从空变为非空时，都会调用 [didStartListening]。

另请参阅：

- [didUnregisterListener]，它可能使监听器列表再次变为空，进而导致此方法再次调用 [didStartListening]。

### didStartListening

```dart
void didStartListening()
```

当监听器数量从零变为一时调用。

### didStopListening

```dart
void didStopListening()
```

当监听器数量从一变为零时调用。

### didUnregisterListener

```dart
void didUnregisterListener()
```

当唯一剩余的监听器被注销、使列表变为空时，调用 [didStopListening]。

另请参阅：

- [didRegisterListener]，它会使监听器列表变为非空。
