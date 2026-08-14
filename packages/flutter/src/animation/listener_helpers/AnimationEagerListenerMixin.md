---
title: AnimationEagerListenerMixin
slug: AnimationEagerListenerMixin-mixin
---

一个混入（mixin），用一套 dispose 约定替换了 [didRegisterListener]/[didUnregisterListener] 约定。

此混入提供了 [didRegisterListener] 和 [didUnregisterListener] 的实现，因此可以与需要这些方法的混入（如 [AnimationLocalListenersMixin] 和 [AnimationLocalStatusListenersMixin]）搭配使用。

## 实例方法

### didRegisterListener

```dart
void didRegisterListener()
```

此实现会忽略监听器注册。

### didUnregisterListener

```dart
void didUnregisterListener()
```

此实现会忽略监听器注册。

### dispose

```dart
void dispose()
```

释放此对象所使用的资源。调用此方法后，该对象将不再可用。
