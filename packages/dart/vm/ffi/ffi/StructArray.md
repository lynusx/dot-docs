---
title: StructArray
slug: StructArray-extension
---

Bounds checking indexing methods on [Array]s of [Struct].

## 实例属性

### elements
no setter
A list view of the bytes of this array.

Has the same length and elements (as accessed using the index operator) as this array.

## 操作符

### []

```dart
T operator [](int index)
```

This extension method must be invoked on a receiver of type `Pointer<T>` where `T` is a compile-time constant type.

