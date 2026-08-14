---
title: AnimationLocalStatusListenersMixin
slug: AnimationLocalStatusListenersMixin-mixin
---

一个混入（mixin），实现了 addStatusListener/removeStatusListener 协议，并在调用 notifyStatusListeners 时通知所有已注册的监听器。

此混入要求混入的类提供 [didRegisterListener] 和 [didUnregisterListener] 方法。可以通过混入本库中的另一个混入（如 [AnimationLazyListenerMixin]）来获得这些方法的实现。

## 实例方法

### addStatusListener

```dart
void addStatusListener(AnimationStatusListener listener)
```

每当动画的状态发生变化时都会调用该监听器。

可以使用 [removeStatusListener] 移除监听器。

### clearStatusListeners

```dart
void clearStatusListeners()
```

移除所有通过 [addStatusListener] 添加的监听器。

如果使用此混入的类同时也使用了 [AnimationEagerListenerMixin]，通常会从该类的 `dispose` 方法中调用此方法。

调用此方法不会触发 [didUnregisterListener]。

### didRegisterListener

```dart
void didRegisterListener()
```

在通过 [addStatusListener] 添加状态监听器之前立即调用。

调用此方法时，已注册的监听器尚未被 [notifyStatusListeners] 通知。

### didUnregisterListener

```dart
void didUnregisterListener()
```

在通过 [removeStatusListener] 移除状态监听器之后立即调用。

调用此方法时，已移除的监听器不会再被 [notifyStatusListeners] 通知。

### notifyStatusListeners

```dart
void notifyStatusListeners(AnimationStatus status)
```

调用所有状态监听器。

如果在此函数执行期间添加或移除了监听器，这些修改不会影响本次迭代中被调用的监听器。

### removeStatusListener

```dart
void removeStatusListener(AnimationStatusListener listener)
```

停止在动画的状态发生变化时调用该监听器。

可以使用 [addStatusListener] 添加监听器。
