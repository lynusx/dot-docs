---
title: LinkedHashMap
slug: LinkedHashMap-class
---

按插入顺序排列、查找耗时预期为常数时间的 [Map]。

非常量的 map 字面量（例如 `{"a": 42, "b": 7}`）就是一个 `LinkedHashMap`。

[keys]、[values] 和 [entries] 按键的插入顺序进行迭代。

该 map 使用哈希表来查找条目，因此键必须具有合适的 [Object.operator==] 和 [Object.hashCode] 实现。如果哈希码分布不佳，map 操作的性能可能会受到影响。

键的插入顺序会被记住，键按其插入 map 的顺序进行迭代。值和条目按其对应键的顺序进行迭代。如果某个键已在 map 中，修改其值不会改变迭代顺序，但移除该键后再重新添加，会使其排到迭代顺序的最后。

**注意：** 在对某个 map 执行操作期间（例如在 [forEach] 或 [putIfAbsent] 调用期间执行的函数中），或在迭代该 map（[keys]、[values] 或 [entries]）期间，不要修改这个 map（添加或删除键）。

`LinkedHashMap` 的键必须具有一致的 [Object.==] 和 [Object.hashCode] 实现。这意味着 `==` 运算符必须在键上定义一个稳定的等价关系（自反、对称、传递，且随时间保持一致），并且对于被 `==` 判定为相等的对象，`hashCode` 必须相同。

示例：

```dart
final planetsByDiameter = {0.949: 'Venus'}; // A new LinkedHashMap
```

要向 map 添加数据，可使用 [operator[]=]、[addAll] 或 [addEntries]。

```dart continued
planetsByDiameter[1] = 'Earth';
planetsByDiameter.addAll({0.532: 'Mars', 11.209: 'Jupiter'});
```

要检查 map 是否为空，可使用 [isEmpty] 或 [isNotEmpty]。要获取 map 中条目的数量，可使用 [length]。

```dart continued
print(planetsByDiameter.isEmpty); // false
print(planetsByDiameter.length); // 4
print(planetsByDiameter);
// {0.949: Venus, 1.0: Earth, 0.532: Mars, 11.209: Jupiter}
```

[forEach] 方法会对 map 的每个键值条目调用一个函数。

```dart continued
planetsByDiameter.forEach((key, value) {
  print('$key \t $value');
  // 0.949    Venus
  // 1.0      Earth
  // 0.532    Mars
  // 11.209   Jupiter
});
```

要检查 map 中是否有具有特定键的条目，可使用 [containsKey]。

```dart continued
final keyOneExists = planetsByDiameter.containsKey(1); // true
final keyFiveExists = planetsByDiameter.containsKey(5); // false
```

要检查 map 中是否有具有特定值的条目，可使用 [containsValue]。

```dart continued
final earthExists = planetsByDiameter.containsValue('Earth'); // true
final saturnExists =  planetsByDiameter.containsValue('Saturn'); // false
```

要移除具有特定键的条目，可使用 [remove]。

```dart continued
final removedValue = planetsByDiameter.remove(1);
print(removedValue); // Earth
print(planetsByDiameter); // {0.949: Venus, 0.532: Mars, 11.209: Jupiter}
```

要根据键和值同时移除多个条目，可使用 [removeWhere]。

```dart continued
planetsByDiameter.removeWhere((key, value) => key == 0.949);
print(planetsByDiameter); // {0.532: Mars, 11.209: Jupiter}
```

要根据某个键是否已存在对应条目，有条件地添加或修改该键的值，可使用 [putIfAbsent] 或 [update]。

```dart continued
planetsByDiameter.update(0.949, (v) => 'Venus', ifAbsent: () => 'Venus');
planetsByDiameter.putIfAbsent(0.532, () => "Another Mars if needed");
print(planetsByDiameter); // {0.532: Mars, 11.209: Jupiter, 0.949: Venus}
```

要根据现有的键和值更新所有键对应的值，可使用 [updateAll]。

```dart continued
planetsByDiameter.updateAll((key, value) => 'X');
print(planetsByDiameter); // {0.532: X, 11.209: X, 0.949: X}
```

要移除所有条目并清空 map，可使用 [clear]。

```dart continued
planetsByDiameter.clear();
print(planetsByDiameter); // {}
print(planetsByDiameter.isEmpty); // true
```

**另请参阅：**

- [Map]，键值对集合的通用接口。
- [HashMap] 是无序的（不保证迭代顺序）。
- [SplayTreeMap] 按排序顺序迭代键。

## 构造函数

### new

```dart
LinkedHashMap({
  bool Function(K, K)? equals,
  int Function(K)? hashCode,
  bool Function(dynamic)? isValidKey,
})
```

创建一个基于哈希表、按插入顺序排列的 [Map]。

如果提供了 [equals]，会用它来比较哈希表中的键与新键。如果省略 [equals]，则改用键自身的 [Object.==]。[equals] 函数**不得**修改以其作为相等性判断依据的这个 map，否则最终行为未作规定。

同样，如果提供了 [hashCode]，会用它为键生成哈希值，以便将键放入哈希表中。如果省略，则使用键自身的 [Object.hashCode]。[hashCode] 函数**不得**修改以其作为哈希码计算依据的这个 map，否则最终行为未作规定。

所使用的 `equals` 和 `hashCode` 方法应始终保持一致：如果 `equals(a, b)` 为真，则 `hashCode(a) == hashCode(b)` 也必须成立。一个对象位于哈希表中期间，其哈希值，或者说其判定相等的依据，都不应发生变化。如果某个对象的哈希码或相等性确实发生了变化，最终行为未作规定。

如果提供了 [equals] 或 [hashCode] 中的一个，通常也应同时提供另一个。

有些 [equals] 或 [hashCode] 函数可能并不适用于所有对象。如果提供了 [isValidKey]，会用它来检查一个可能不是 [K] 实例的潜在键，例如 [operator []]、[remove] 和 [containsKey] 的参数，它们的类型都是 `Object?`。如果 [isValidKey] 对某个对象返回 `false`，则不会调用 [equals] 和 [hashCode] 函数，并且会认为 map 中不存在与该对象相等的键。[isValidKey] 函数默认只检测该对象是否是 [K] 的实例。

示例：

```dart template:expression
LikedHashMap<int,int>(equals: (int a, int b) => (b - a) % 5 == 0,
                      hashCode: (int e) => e % 5)
```

这个示例中的 map 不需要传入 `isValidKey` 函数。默认函数只接受 `int` 值，而这些值可以安全地传给 `equals` 和 `hashCode` 函数。

如果 `equals`、`hashCode`、`isValidKey` 均未提供，则默认的 `isValidKey` 会改为接受所有键。默认的相等性判断和 hashcode 运算被假定对所有对象都适用。

同样，如果 `equals` 为 [identical]、`hashCode` 为 [identityHashCode]，且省略了 `isValidKey`，则得到的 map 是基于身份的，此时 `isValidKey` 默认接受所有键。这样的 map 也可以直接使用 [LinkedHashMap.identity] 创建。

### from

```dart
LinkedHashMap.from(Map<dynamic, dynamic> other)
```

创建一个包含 [other] 所有键值对的 [LinkedHashMap]。

所有键都必须是 [K] 的实例，所有值都必须是 [V] 的实例。[other] 这个 map 本身可以是任意类型。示例：

```dart
final baseMap = <num, Object>{1: 'A', 2: 'B', 3: 'C'};
final fromBaseMap = LinkedHashMap<int, String>.from(baseMap);
print(fromBaseMap); // {1: A, 2: B, 3: C}
```

### fromEntries

```dart
LinkedHashMap.fromEntries(Iterable<MapEntry<K, V>> entries)
```

创建一个包含 [entries] 中所有条目的 [LinkedHashMap]。

返回一个新的 `LinkedHashMap<K, V>`，其中 [entries] 的所有条目均按迭代顺序被添加进去。

如果 [entries] 中有多个条目使用相同的键，后出现的条目会覆盖先出现的条目。示例：

```dart
final numbers = [11, 12, 13, 14];
final map = LinkedHashMap.fromEntries(numbers.map((i) => MapEntry(i, i * i)));
print(map); // {11: 121, 12: 144, 13: 169, 14: 196}
```

### fromIterable

```dart
LinkedHashMap.fromIterable(
  Iterable iterable, {
  K Function(dynamic element)? key,
  V Function(dynamic element)? value,
})
```

创建一个 [LinkedHashMap]，其键和值均由 [iterable] 计算得出。

对于 [iterable] 的每个元素，此构造函数会分别应用 [key] 和 [value] 来计算出一个键值对。

这些键值对的键不要求唯一。同一个键后出现的值会直接覆盖之前的值。

如果没有为 [key] 和 [value] 指定值，两者默认都使用恒等函数。示例：

```dart
final numbers = [11, 12, 13, 14];
final mapFromIterable =
    LinkedHashMap.fromIterable(numbers, key: (i) => i, value: (i) => i * i);
print(mapFromIterable); // {11: 121, 12: 144, 13: 169, 14: 196}
```

### fromIterables

```dart
LinkedHashMap.fromIterables(Iterable<K> keys, Iterable<V> values)
```

创建一个 [LinkedHashMap]，将给定的 [keys] 与 [values] 一一关联。

此构造函数会遍历 [keys] 和 [values]，将 [keys] 的每个元素映射到 [values] 中对应的元素。

如果 [keys] 中同一个对象多次出现，后出现的值会覆盖之前的值。

如果两个 [Iterable] 的长度不同，则会发生错误。示例：

```dart
final values = [0.06, 0.81, 1, 0.11];
final keys = ['Mercury', 'Venus', 'Earth', 'Mars'];
final mapFromIterables = LinkedHashMap.fromIterables(keys, values);
print(mapFromIterables);
// {Mercury: 0.06, Venus: 0.81, Earth: 1, Mars: 0.11}
```

### identity

```dart
LinkedHashMap.identity()
```

创建一个基于身份的、按插入顺序排列的 map。

实际上等价于以下简写形式：

```dart template:expression
LinkedHashMap<K, V>(equals: identical,
                    hashCode: identityHashCode)
```

### of

```dart
LinkedHashMap.of(Map<K, V> other)
```

创建一个包含 [other] 所有键值对的 [LinkedHashMap]。示例：

```dart
final baseMap = <int, String>{3: 'A', 2: 'B', 1: 'C', 4: 'D'};
final mapOf = LinkedHashMap<num, Object>.of(baseMap);
print(mapOf); // {3: A, 2: B, 1: C, 4: D}
```
