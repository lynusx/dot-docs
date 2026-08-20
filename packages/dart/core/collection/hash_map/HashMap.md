---
title: HashMap
slug: HashMap-class
---

基于哈希表实现的 [Map]。

[HashMap] 是无序的（不保证迭代顺序）。

`HashMap` 的键必须具有一致的 [Object.==] 和 [Object.hashCode] 实现。这意味着 `==` 运算符必须在键上定义一个稳定的等价关系（自反、对称、传递，且随时间保持一致），并且对于被 `==` 判定为相等的对象，`hashCode` 必须相同。

对该 map 的键、值或条目进行迭代（通过 [forEach]）时，可能按任意顺序进行。迭代顺序只有在 map 被修改时才会改变。值的迭代顺序与其关联键的迭代顺序一致，因此并行迭代 [keys] 和 [values] 会得到相互匹配的键值对。

**注意：** 在对某个 map 执行操作期间（例如在 [forEach] 或 [putIfAbsent] 调用期间执行的函数中），或在迭代该 map（[keys]、[values] 或 [entries]）期间，不要修改这个 map（添加或删除键）。修改一个已存在键的值（例如通过 [operator[]=] 或 [update]）不会影响 map 的结构，也不会破坏迭代过程。

当键位于 map 中时，不要以任何会改变其相等性（从而改变其哈希码）的方式修改这些键。如果某个 map 键的 [Object.hashCode] 发生变化，可能会导致之后对该键的查找失败。

示例：

```dart
final Map<int, String> planets = HashMap(); // Is a HashMap
```

要向 map 添加数据，可使用 [operator[]=]、[addAll] 或 [addEntries]。

```dart continued
planets[3] = 'Earth';
planets.addAll({4: 'Mars'});
final gasGiants = {6: 'Jupiter', 5: 'Saturn'};
planets.addEntries(gasGiants.entries);
print(planets); // fx {5: Saturn, 6: Jupiter, 3: Earth, 4: Mars}
```

要检查 map 是否为空，可使用 [isEmpty] 或 [isNotEmpty]。要获取 map 中条目的数量，可使用 [length]。

```dart continued
final isEmpty = planets.isEmpty; // false
final length = planets.length; // 4
```

[forEach] 会遍历 map 的所有条目。

```dart continued
planets.forEach((key, value) {
  print('$key \t $value');
  // 5        Saturn
  // 4        Mars
  // 3        Earth
  // 6        Jupiter
});
```

要检查 map 中是否有具有特定键的条目，可使用 [containsKey]。

```dart continued
final keyOneExists = planets.containsKey(4); // true
final keyFiveExists = planets.containsKey(1); // false
```

要检查 map 中是否有具有特定值的条目，可使用 [containsValue]。

```dart continued
final marsExists = planets.containsValue('Mars'); // true
final venusExists = planets.containsValue('Venus'); // false
```

要移除具有特定键的条目，可使用 [remove]。

```dart continued
final removeValue = planets.remove(6);
print(removeValue); // Jupiter
print(planets); // fx {4: Mars, 3: Earth, 5: Saturn}
```

要根据键和值同时移除多个条目，可使用 [removeWhere]。

```dart continued
planets.removeWhere((key, value) => key == 5);
print(planets); // fx {3: Earth, 4: Mars}
```

要根据某个键是否已存在对应条目，有条件地添加或修改该键的值，可使用 [putIfAbsent] 或 [update]。

```dart continued
planets.update(4, (v) => 'Saturn');
planets.update(8, (v) => '', ifAbsent: () => 'Neptune');
planets.putIfAbsent(4, () => 'Another Saturn');
print(planets); // fx {4: Saturn, 8: Neptune, 3: Earth}
```

要根据现有的键和值更新所有键对应的值，可使用 [updateAll]。

```dart continued
planets.updateAll((key, value) => 'X');
print(planets); // fx {8: X, 3: X, 4: X}
```

要移除所有条目并清空 map，可使用 [clear]。

```dart continued
planets.clear();
print(planets); // {}
print(planets.isEmpty); // true
```

**另请参阅：**

- [Map]，键值对集合的通用接口。
- [LinkedHashMap] 按键的插入顺序进行迭代。
- [SplayTreeMap] 按排序顺序迭代键。

## 构造函数

### new

```dart
HashMap({
  bool Function(K, K)? equals,
  int Function(K)? hashCode,
  bool Function(dynamic)? isValidKey,
})
```

创建一个基于哈希表的无序 [Map]。

创建出的 map 不以任何方式排序。迭代其键或值时，迭代顺序未作规定，只保证在 map 未被修改期间保持不变。

如果提供了 [equals]，会用它来比较 map 中的键与新键。如果省略 [equals]，则改用键自身的 [Object.==]。[equals] 函数**不得**修改以其作为相等性判断依据的这个 map，否则最终行为未作规定。

同样，如果提供了 [hashCode]，会用它为键生成哈希值，以便将键放入 map 中。如果省略 [hashCode]，则使用键自身的 [Object.hashCode]。[hashCode] 函数**不得**修改以其作为哈希码计算依据的这个 map，否则最终行为未作规定。

所使用的 `equals` 和 `hashCode` 方法应始终保持一致：如果 `equals(a, b)` 为真，则 `hashCode(a) == hashCode(b)` 也必须成立。一个对象作为 map 的键期间，其哈希值，或者说其判定相等的依据，都不应发生变化。如果某个对象的哈希码或相等性确实发生了变化，最终行为未作规定。

如果提供了 [equals] 和 [hashCode] 中的一个，通常也应同时提供另一个。

有些 [equals] 或 [hashCode] 函数可能并不适用于所有对象。如果提供了 [isValidKey]，会用它来检查一个可能不是 [K] 实例的潜在键，例如 [operator []]、[remove] 和 [containsKey] 的参数，它们的类型都是 `Object?`。如果 [isValidKey] 对某个对象返回 `false`，则不会调用 [equals] 和 [hashCode] 函数，并且会认为 map 中不存在与该对象相等的键。[isValidKey] 函数默认只检测该对象是否是 [K] 的实例。

示例：

```dart template:expression
HashMap<int,int>(equals: (int a, int b) => (b - a) % 5 == 0,
                 hashCode: (int e) => e % 5)
```

这个示例中的 map 不需要传入 `isValidKey` 函数。默认函数只接受 `int` 值，而这些值可以安全地传给 `equals` 和 `hashCode` 函数。

如果 `equals`、`hashCode`、`isValidKey` 均未提供，则默认的 `isValidKey` 会改为接受所有键。默认的相等性判断和哈希码运算已知对所有对象都适用。

同样，如果 `equals` 为 [identical]、`hashCode` 为 [identityHashCode]，且省略了 `isValidKey`，则得到的 map 是基于身份的，此时 `isValidKey` 默认接受所有键。这样的 map 也可以直接使用 [HashMap.identity] 创建。

### from

```dart
HashMap.from(Map<dynamic, dynamic> other)
```

创建一个包含 [other] 所有键值对的 [HashMap]。

所有键都必须是 [K] 的实例，所有值都必须是 [V] 的实例。[other] 这个 map 本身可以是任意类型。

```dart
final baseMap = {1: 'A', 2: 'B', 3: 'C'};
final fromBaseMap = HashMap<int, String>.from(baseMap);
print(fromBaseMap); // {1: A, 2: B, 3: C}
```

### fromEntries

```dart
HashMap.fromEntries(Iterable<MapEntry<K, V>> entries)
```

创建一个包含 [entries] 中所有条目的 [HashMap]。

返回一个新的 `HashMap<K, V>`，其中 [entries] 的所有条目均按迭代顺序被添加进去。

如果 [entries] 中有多个条目使用相同的键，后出现的条目会覆盖先出现的条目。

示例：

```dart
final numbers = [11, 12, 13, 14];
final map = HashMap.fromEntries(numbers.map((i) => MapEntry(i, i * i)));
print(map); // {11: 121, 12: 144, 13: 169, 14: 196}
```

### fromIterable

```dart
HashMap.fromIterable(
  Iterable iterable, {
  K Function(dynamic element)? key,
  V Function(dynamic element)? value,
})
```

创建一个 [HashMap]，其键和值均由 [iterable] 计算得出。

对于 [iterable] 的每个元素，此构造函数会分别应用 [key] 和 [value] 来计算出一个键值对。

这些键值对的键不要求唯一。同一个键后出现的值会直接覆盖之前的值。

如果没有为 [key] 和 [value] 指定值，默认使用恒等函数。示例：

```dart
final numbers = [11, 12, 13, 14];
final mapFromIterable = HashMap<int, int>.fromIterable(numbers,
    key: (i) => i, value: (i) => i * i);
print(mapFromIterable); // {11: 121, 12: 144, 13: 169, 14: 196}
```

### fromIterables

```dart
HashMap.fromIterables(Iterable<K> keys, Iterable<V> values)
```

创建一个 [HashMap]，将给定的 [keys] 与 [values] 一一关联。

此构造函数会遍历 [keys] 和 [values]，将 [keys] 的每个元素映射到 [values] 中对应的元素。

如果 [keys] 中同一个对象多次出现，后出现的值会覆盖之前的值。

如果两个 [Iterable] 的长度不同，则会发生错误。示例：

```dart
final keys = ['Mercury', 'Venus', 'Earth', 'Mars'];
final values = [0.06, 0.81, 1, 0.11];
final mapFromIterables = HashMap.fromIterables(keys, values);
print(mapFromIterables);
// {Earth: 1, Mercury: 0.06, Mars: 0.11, Venus: 0.81}
```

### identity

```dart
HashMap.identity()
```

创建一个基于身份的无序 map。

此 map 的键仅在与同一个对象比较时才被视为相等，完全不使用 [Object.==]。

实际上等价于以下简写形式：

```dart
HashMap<K, V>(equals: identical, hashCode: identityHashCode)
```

### of

```dart
HashMap.of(Map<K, V> other)
```

创建一个包含 [other] 所有键值对的 [HashMap]。示例：

```dart
final baseMap = <int, String>{1: 'A', 2: 'B', 3: 'C'};
final mapOf = HashMap<num, Object>.of(baseMap);
print(mapOf); // {1: A, 2: B, 3: C}
```
