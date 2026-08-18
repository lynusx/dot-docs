---
title: PointerArray
slug: PointerArray-extension
---

Bounds checking indexing methods on [Array]s of [Pointer].

## 实例属性

### elements

no setter
A list view of the bytes of this array.

Has the same length and elements (as accessed using the index operator) as this array, and writes to either the list or this arrary are visible in both.

## 操作符

### []

```dart
Pointer<T> operator [](int index)
```

Loads a Dart value from this array at [index].

This extension method must be invoked on a receiver of type `Array<T>` where `T` is a compile-time constant type.

### []=

```dart
void operator []=(int index, Pointer<T> value)
```

Stores a Dart value in this array at [index].

This extension method must be invoked on a receiver of type `Array<T>` where `T` is a compile-time constant type.
