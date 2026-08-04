---
title: ValueListenable
slug: ValueListenable-class
---

An interface for subclasses of [Listenable] that expose a [value].

This interface is implemented by [ValueNotifier<T>] and [Animation<T>], and allows other APIs to accept either of those implementations interchangeably.

See also:

- [ValueListenableBuilder], a widget that uses a builder callback to rebuild whenever a [ValueListenable] object triggers its notifications, providing the builder with the value of the object.

## 构造函数

### new

```dart
const ValueListenable()
```

This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例属性

### value
no setter
The current value of the object.

When the value changes, the callbacks registered with [addListener] will be invoked.

