---
title: PersistentHashMap
slug: PersistentHashMap-class
---

一个键/值对集合，可以按键高效检索值。

此类实现了一个持久化的映射：为该映射扩展新的键/值对时，不会修改已有实例，而是创建一个新实例。

与 [Map] 不同，此类不支持将 `null` 作为键值，并且只实现了框架核心某个特定用例所需的功能。

底层实现使用了一种带压缩（位图索引）节点的哈希数组映射字典树（hash array mapped trie）数据结构变体。

另请参阅：

- [Bagwell, Phil. Ideal hash trees.](https://infoscience.epfl.ch/record/64398)；
- [Steindorfer, Michael J., and Jurgen J. Vinju. "Optimizing hash-array mapped tries for fast and lean immutable JVM collections."](https://dl.acm.org/doi/abs/10.1145/2814270.2814312)；
- [Clojure 的 `PersistentHashMap`](https://github.com/clojure/clojure/blob/master/src/jvm/clojure/lang/PersistentHashMap.java)。

## 构造函数

### empty

```dart
const PersistentHashMap.empty()
```

创建一个空的哈希映射。

## 实例方法

### put

```dart
PersistentHashMap<K, V> put(K key, V value)
```

如果此映射尚未包含给定的 [key] 到 [value] 映射，则创建一个新版本的映射，其中包含当前映射的所有内容，外加给定的 [key] 到 [value] 映射。

## 操作符

### []

```dart
V? operator [](K key)
```

返回与给定 [key] 关联的值；如果 [key] 不在映射中，则返回 `null`。
