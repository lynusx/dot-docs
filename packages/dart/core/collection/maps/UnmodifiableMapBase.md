---
title: UnmodifiableMapBase
slug: UnmodifiableMapBase-typedef
---

```dart
abstract class UnmodifiableMapBase<K, V> = MapBase<K, V>
    with _UnmodifiableMapMixin<K, V>
```

不可修改的 [Map] 的基本实现。

此类为不可修改 [Map] 除两个成员之外的其余所有成员提供了基本实现。可以通过继承此类，并实现 `keys` 和 `operator[]` 来实现一个简单的不可修改 `Map` 类。

修改类操作在被调用时会抛出异常。其余非修改类操作均基于 `keys` 和 `operator[]` 实现。

`keys` 这个可迭代对象应具有高效的 [Iterable.length] 和 [Iterable.contains] 操作，并且应能在迭代过程中捕获对 keys 的并发修改。

通常还可以通过重写其他一些成员来实现更高效的版本。
