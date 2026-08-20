---
title: SplayTreeMap
slug: SplayTreeMap-class
---

元素之间可相互排序的对象组成的 [Map]。

该 map 基于自平衡二叉树实现，大多数单条目操作都能在摊销意义上的对数时间内完成。

该 map 的键使用构造函数中传入的 `compare` 函数进行比较，无论是用于排序还是用于判断相等。如果该 map 只包含键 `a`，那么 `map.containsKey(b)` 当且仅当 `compare(a, b) == 0` 时才返回 `true`，甚至不会检查 `a == b` 的值。如果省略了 compare 函数，则假定这些对象都是 [Comparable]，并使用它们的 [Comparable.compareTo] 方法进行比较。在这种情况下，不可比较的对象（包括 `null`）无法作为键使用。

为了允许对 `compare` 函数不支持的对象调用 [operator []]、[remove] 或 [containsKey]，可以额外提供一个 `isValidKey` 判定函数。在对某个可能不是 [K] 值的参数值使用 `compare` 函数之前，会先用这个函数进行检测。如果省略，`isValidKey` 函数默认检测该值是否为 [K] 类型。

**注意：** 在对某个 map 执行操作期间（例如在 [forEach] 或 [putIfAbsent] 调用期间执行的函数中），或在迭代该 map（[keys]、[values] 或 [entries]）期间，不要修改这个 map（添加或删除键）。

示例：

```dart
final planetsByMass = SplayTreeMap<double, String>((a, b) => a.compareTo(b));
```

要向 map 添加数据，可使用 [operator[]=]、[addAll] 或 [addEntries]。

```
planetsByMass[0.06] = 'Mercury';
planetsByMass
    .addAll({0.81: 'Venus', 1.0: 'Earth', 0.11: 'Mars', 317.83: 'Jupiter'});
```

要检查 map 是否为空，可使用 [isEmpty] 或 [isNotEmpty]。要获取 map 中条目的数量，可使用 [length]。

```
print(planetsByMass.isEmpty); // false
print(planetsByMass.length); // 5
```

[forEach] 方法会对 map 的每个键值条目调用一个函数。

```
planetsByMass.forEach((key, value) {
  print('$key \t $value');
  // 0.06    Mercury
  // 0.11    Mars
  // 0.81    Venus
  // 1.0     Earth
  // 317.83  Jupiter
});
```

要检查 map 中是否有具有特定键的条目，可使用 [containsKey]。

```
final keyOneExists = planetsByMass.containsKey(1.0); // true
final keyFiveExists = planetsByMass.containsKey(5); // false
```

要检查 map 中是否有具有特定值的条目，可使用 [containsValue]。

```
final earthExists = planetsByMass.containsValue('Earth'); // true
final plutoExists = planetsByMass.containsValue('Pluto'); // false
```

要移除具有特定键的条目，可使用 [remove]。

```
final removedValue = planetsByMass.remove(1.0);
print(removedValue); // Earth
```

要根据键和值同时移除多个条目，可使用 [removeWhere]。

```
planetsByMass.removeWhere((key, value) => key <= 1);
print(planetsByMass); // {317.83: Jupiter}
```

要根据某个键是否已存在对应条目，有条件地添加或修改该键的值，可使用 [putIfAbsent] 或 [update]。

```
planetsByMass.update(1, (v) => '', ifAbsent: () => 'Earth');
planetsByMass.putIfAbsent(317.83, () => 'Another Jupiter');
print(planetsByMass); // {1.0: Earth, 317.83: Jupiter}
```

要根据现有的键和值更新所有键对应的值，可使用 [updateAll]。

```
planetsByMass.updateAll((key, value) => 'X');
print(planetsByMass); // {1.0: X, 317.83: X}
```

要移除所有条目并清空 map，可使用 [clear]。

```
planetsByMass.clear();
print(planetsByMass.isEmpty); // false
print(planetsByMass); // {}
```

**另请参阅：**

- [Map]，键值对集合的通用接口。
- [HashMap] 是无序的（不保证迭代顺序）。
- [LinkedHashMap] 按键的插入顺序进行迭代。

## 构造函数

### from

```dart
SplayTreeMap.from(
  Map<Object?, Object?> other, [
  int Function(K key1, K key2)? compare,
  bool Function(dynamic potentialKey)? isValidKey,
])
```

创建一个包含 [other] 所有键值对的 [SplayTreeMap]。

所有键都必须是 [K] 的实例，所有值都必须是 [V] 的实例。[other] 这个 map 本身可以是任意类型。示例：

```dart
final baseMap = <int, Object>{3: 'C', 1: 'A', 2: 'B'};
final fromBaseMap = SplayTreeMap<int, String>.from(baseMap);
print(fromBaseMap); // {1: A, 2: B, 3: C}
```

### fromIterable

```dart
SplayTreeMap.fromIterable(
  Iterable iterable, {
  K Function(dynamic element)? key,
  V Function(dynamic element)? value,
  int Function(K key1, K key2)? compare,
  bool Function(dynamic potentialKey)? isValidKey,
})
```

创建一个 [SplayTreeMap]，其键和值均由 [iterable] 计算得出。

对于 [iterable] 的每个元素，此构造函数会分别应用 [key] 和 [value] 来计算出一个键值对。

这些键值对的键不要求唯一。同一个键后出现的值会直接覆盖之前的值。

如果没有为 [key] 和 [value] 指定函数，默认直接使用该可迭代对象的值本身。示例：

```dart
final numbers = [12, 11, 14, 13];
final mapFromIterable =
    SplayTreeMap<int, int>.fromIterable(numbers,
        key: (i) => i, value: (i) => i * i);
print(mapFromIterable); // {11: 121, 12: 144, 13: 169, 14: 196}
```

### fromIterables

```dart
SplayTreeMap.fromIterables(
  Iterable<K> keys,
  Iterable<V> values, [
  int Function(K key1, K key2)? compare,
  bool Function(dynamic potentialKey)? isValidKey,
])
```

创建一个 [SplayTreeMap]，将给定的 [keys] 与 [values] 一一关联。

此构造函数会遍历 [keys] 和 [values]，将 [keys] 的每个元素映射到 [values] 中对应的元素。

如果 [keys] 中同一个对象多次出现，后出现的值会覆盖之前的值。

如果两个 [Iterable] 的长度不同，则会发生错误。示例：

```dart
final keys = ['1', '2', '3', '4'];
final values = ['A', 'B', 'C', 'D'];
final mapFromIterables = SplayTreeMap.fromIterables(keys, values);
print(mapFromIterables); // {1: A, 2: B, 3: C, 4: D}
```

### of

```dart
SplayTreeMap.of(
  Map<K, V> other, [
  int Function(K key1, K key2)? compare,
  bool Function(dynamic potentialKey)? isValidKey,
])
```

创建一个包含 [other] 所有键值对的 [SplayTreeMap]。示例：

```dart
final baseMap = <int, String>{3: 'A', 2: 'B', 1: 'C', 4: 'D'};
final mapOf = SplayTreeMap<num, Object>.of(baseMap);
print(mapOf); // {1: C, 2: B, 3: A, 4: D}
```

## 实例方法

### firstKey

```dart
K? firstKey()
```

该 map 中的第一个键。

如果该 map 为空，则返回 `null`。

### firstKeyAfter

```dart
K? firstKeyAfter(K key)
```

获取该 map 中严格大于 [key] 的第一个键。如果没有找到这样的键，返回 `null`。

### lastKey

```dart
K? lastKey()
```

该 map 中的最后一个键。

如果该 map 为空，则返回 `null`。

### lastKeyBefore

```dart
K? lastKeyBefore(K key)
```

该 map 中严格小于 [key] 的最后一个键。

如果没有找到这样的键，返回 `null`。
