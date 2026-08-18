---
title: AbiSpecificIntegerArray
slug: AbiSpecificIntegerArray-extension
---

Bounds checking indexing methods on [Array]s of [AbiSpecificInteger].

## 实例属性

### elements

no setter
A list view of the bytes of this array.

Has the same length and elements (as accessed using the index operator) as this array, and writes to either the list or this arrary are visible in both.

## 操作符

### []

```dart
int operator [](int index)
```

Loads a Dart value from this array at [index].

This extension method must be invoked on a receiver of type `Array<T>` where `T` is a compile-time constant type.

### []=

```dart
void operator []=(int index, int value)
```

Stores a Dart value in this array at [index].

This extension method must be invoked on a receiver of type `Array<T>` where `T` is a compile-time constant type.
