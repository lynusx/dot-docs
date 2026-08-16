---
title: WeakMap
slug: WeakMap-class
---

不会阻止键（key）被垃圾回收。

## 实例方法

### clear

```dart
void clear()
```

移除该 map 中的所有键值对。

### remove

```dart
V? remove(K key)
```

从该 map 中移除给定 [key] 对应的值。

## 操作符

### []

```dart
V? operator [](K key)
```

返回给定 [key] 对应的值；如果该 [key] 不在 map 中或已被垃圾回收，则返回 null。

不支持使用记录（record）作为键。

### []=

```dart
void operator []=(K key, V value)
```

将 [key] 与给定的 [value] 关联起来。
