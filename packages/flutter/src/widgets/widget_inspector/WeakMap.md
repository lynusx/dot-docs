---
title: WeakMap
slug: WeakMap-class
---

Does not hold keys from garbage collection.

## 实例方法

### clear

```dart
void clear()
```

Removes all pairs from the map.

### remove

```dart
V? remove(K key)
```

Removes the value for the given [key] from the map.

## 操作符

### []

```dart
V? operator [](K key)
```

Returns the value for the given [key] or null if [key] is not in the map or garbage collected.

Does not support records to act as keys.

### []=

```dart
void operator []=(K key, V value)
```

Associates the [key] with the given [value].

