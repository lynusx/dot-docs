---
title: AnimationEagerListenerMixin
slug: AnimationEagerListenerMixin-mixin
---

A mixin that replaces the [didRegisterListener]/[didUnregisterListener] contract with a dispose contract.

This mixin provides implementations of [didRegisterListener] and [didUnregisterListener], and therefore can be used in conjunction with mixins that require these methods, [AnimationLocalListenersMixin] and [AnimationLocalStatusListenersMixin].

## 实例方法

### didRegisterListener

```dart
void didRegisterListener()
```

This implementation ignores listener registrations.

### didUnregisterListener

```dart
void didUnregisterListener()
```

This implementation ignores listener registrations.

### dispose

```dart
void dispose()
```

Release the resources used by this object. The object is no longer usable after this method is called.

