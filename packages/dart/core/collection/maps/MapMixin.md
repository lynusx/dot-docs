---
title: MapMixin
slug: MapMixin-typedef
---

```dart
typedef MapMixin<K, V> = MapBase<K, V>
```

实现 [Map] 的混入。

此混入为 [Map] 除五个成员之外的其余所有成员提供了基本实现。可以通过混入此类，并实现 `keys`、`operator[]`、`operator[]=`、`remove` 和 `clear` 来实现一个基本的 `Map` 类。其余操作均基于这五个成员实现。

`keys` 这个可迭代对象应具有高效的 [Iterable.length] 和 [Iterable.contains] 操作，并且应能在迭代过程中捕获对 keys 的并发修改。

通常还可以通过重写其他一些成员来实现更高效的版本。
