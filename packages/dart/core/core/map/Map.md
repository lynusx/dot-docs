---
title: Map
slug: Map-class
---

映射（Map）是一组键/值对的集合，可以通过关联的键检索对应的值。

映射中的键数量有限，每个键都恰好关联一个值。

映射及其键和值都可以被迭代。迭代顺序由具体的映射类型决定。例如：

- 普通的 [HashMap] 是无序的（不保证任何顺序）；
- [LinkedHashMap] 按键的插入顺序迭代；
- 而像 [SplayTreeMap] 这样的有序映射按排序后的顺序迭代键。

通常不允许在对映射执行操作期间修改映射（添加或删除键），例如在 [forEach] 调用期间被调用的函数中。在迭代键或值时修改映射，也可能破坏迭代过程。

通常不允许在键位于映射中时修改其相等性（因此也不能修改其哈希码）。某些特化子类型可能允许这样做，此时应在文档中说明该行为。

键的相等性必须是一种等价关系。如果映射中存储的键与用于查找的键在两者是否相等这一点上不一致（即相等性不具有 _对称性_），则查找行为是未定义的。

## 构造函数

### new

```dart
Map()
```

创建一个空的 [LinkedHashMap]。

此构造函数等价于非常量的映射字面量 `<K, V>{}`。

`LinkedHashMap` 要求键实现兼容的 `operator==` 和 `hashCode`。它按键的插入顺序迭代。

### from

```dart
Map.from(Map other)
```

创建一个与 [other] 具有相同键和值的 [LinkedHashMap]。

所有键都必须是 [K] 的实例，所有值都必须是 [V] 的实例。与 [Map.of] 不同，[other] 映射本身可以是任意类型，键和值的类型检查在运行时进行（也可能失败）。

尽可能优先使用 [Map.of]；只有在需要创建一个类型比原映射更精确的新映射，且已知所有键和值都具有那些更精确的类型时，才使用 `Map.from`。

`LinkedHashMap` 要求键实现兼容的 `operator==` 和 `hashCode`。它按键的插入顺序迭代。

```dart
final planets = <num, String>{1: 'Mercury', 2: 'Venus', 3: 'Earth', 4: 'Mars'};
final mapFrom = Map<int, String>.from(planets);
print(mapFrom); // {1: Mercury, 2: Venus, 3: Earth, 4: Mars}
```

### fromEntries

```dart
Map.fromEntries(Iterable<MapEntry<K, V>> entries)
```

创建一个新映射并添加所有条目。

返回一个新的 `Map<K, V>`，其中 [entries] 的所有条目都按迭代顺序被添加。

如果多个 [entries] 具有相同的键，后出现的会覆盖先出现的值。

等价于以下映射字面量：

```dart
<K, V>{for (var e in entries) e.key: e.value}
```

示例：

```dart
final moonCount = <String, int>{'Mercury': 0, 'Venus': 0, 'Earth': 1,
  'Mars': 2, 'Jupiter': 79, 'Saturn': 82, 'Uranus': 27, 'Neptune': 14};
final map = Map.fromEntries(moonCount.entries);
```

### fromIterable

```dart
Map.fromIterable(
  Iterable iterable, {
  K key(dynamic element)?,
  V value(dynamic element)?,
})
```

创建一个 Map 实例，其键和值根据 [iterable] 计算得出。

对于 [iterable] 中的每个元素，分别对该元素应用 [key] 和 [value] 来计算出一个键/值对。

等价于以下映射字面量：

```dart
<K, V>{for (var v in iterable) key(v): value(v)}
```

通常更推荐使用字面量形式，因为它能提供更精确的类型。

下面的示例根据一个整数列表创建新映射。`map` 的键是转换为字符串的 `list` 值，`map` 的值是 `list` 值的平方：

```dart
final numbers = <int>[1, 2, 3];
final map = Map<String, int>.fromIterable(numbers,
    key: (item) => item.toString(),
    value: (item) => item * item);
print(map); // {1: 1, 2: 4, 3: 9}
```

如果没有为 [key] 和 [value] 指定值，默认使用恒等函数。此时，可迭代对象的元素必须可赋值给所创建映射的键或值类型。

在下面的示例中，`map` 的键及其对应值直接就是 `list` 的值：

```dart
final numbers = <int>[1, 2, 3];
final map = Map.fromIterable(numbers);
print(map); // {1: 1, 2: 2, 3: 3}
```

源 [iterable] 计算出的键不需要唯一。键的最后一次出现会覆盖之前所有出现的值。

所创建的映射是一个 [LinkedHashMap]。`LinkedHashMap` 要求键实现兼容的 `operator==` 和 `hashCode`。它按键的插入顺序迭代。

### fromIterables

```dart
Map.fromIterables(Iterable<K> keys, Iterable<V> values)
```

创建一个映射，将给定的 [keys] 与给定的 [values] 一一对应。

映射的构建过程同时迭代 [keys] 和 [values]，并为每一对键值添加一个条目。

```dart
final rings = <bool>[false, false, true, true];
final planets = <String>{'Earth', 'Mars', 'Jupiter', 'Saturn'};
final map = Map<String, bool>.fromIterables(planets, rings);
print(map); // {Earth: false, Mars: false, Jupiter: true, Saturn: true}
```

如果 [keys] 中同一个对象出现多次，最后一次出现的值会覆盖之前的值。

这两个 [Iterable] 的长度必须相同。

所创建的映射是一个 [LinkedHashMap]。`LinkedHashMap` 要求键实现兼容的 `operator==` 和 `hashCode`。它按键的插入顺序迭代。

### identity

```dart
Map.identity()
```

创建一个恒等映射（identity map），默认实现为 [LinkedHashMap]。

恒等映射使用 [identical] 判断相等性，使用 [identityHashCode] 计算键的哈希码，而不使用键固有的 [Object.==] 和 [Object.hashCode]。

该映射按键的插入顺序迭代。

### of

```dart
Map.of(Map<K, V> other)
```

创建一个与 [other] 具有相同键和值的 [LinkedHashMap]。

`LinkedHashMap` 要求键实现兼容的 `operator==` 和 `hashCode`，并且允许 `null` 作为键。它按键的插入顺序迭代。

```dart
final planets = <int, String>{1: 'Mercury', 2: 'Venus', 3: 'Earth'};
final mapOf = Map<num, String>.of(planets);
print(mapOf); // {1: Mercury, 2: Venus, 3: Earth}
```

### unmodifiable

```dart
Map.unmodifiable(Map<dynamic, dynamic> other)
```

创建一个基于哈希的不可修改映射，包含 [other] 的所有条目。

所有键都必须是 [K] 的实例，所有值都必须是 [V] 的实例。[other] 映射本身可以是任意类型。

该映射要求键实现兼容的 `operator==` 和 `hashCode`。所创建的映射按固定顺序迭代键，并保留 [other] 提供的顺序。

生成的映射行为类似于 [Map.from] 的结果，区别在于此构造函数返回的映射不可修改。

```dart
final planets = <int, String>{1: 'Mercury', 2: 'Venus', 3: 'Earth'};
final unmodifiableMap = Map.unmodifiable(planets);
unmodifiableMap[4] = 'Mars'; // Throws
```

### unmodifiableOf

```dart
Map.unmodifiableOf(Map<K, V> other)
```

创建一个基于哈希的不可修改映射，包含 [other] 的所有条目。

该映射要求键实现兼容的 `operator==` 和 `hashCode`。所创建的映射按固定顺序迭代键，并保留 [other] 提供的顺序。

生成的映射行为类似于 [Map.of] 的结果，区别在于此构造函数返回的映射不可修改。

```dart
final planets = <int, String>{1: 'Mercury', 2: 'Venus', 3: 'Earth'};
final unmodifiableMap = Map.unmodifiableOf(planets);
unmodifiableMap[4] = 'Mars'; // Throws
```

## 静态方法

### castFrom

```dart
Map<K2, V2> castFrom(Map<K, V> source)
```

将 [source] 适配为一个 `Map<K2, V2>`。

任何时候，如果该映射会产生一个不是 [K2] 类型的键或不是 [V2] 类型的值，访问操作就会抛出异常。

任何时候尝试向适配后的映射添加 [K2] 类型的键或 [V2] 类型的值，存储操作都会抛出异常，除非该键同时也是 [K] 的实例，且该值同时也是 [V] 的实例。

如果 [source] 中所有被访问的条目都具有 [K2] 类型的键和 [V2] 类型的值，并且添加到返回映射中的所有条目都具有 [K] 类型的键和 [V] 类型的值，那么返回的映射就可以作为 `Map<K2, V2>` 使用。

接受 `Object?` 类型参数的方法，例如 [containsKey]、[remove] 和 [operator []]，会将参数直接传递给此映射对应的方法，不做任何检查。

## 实例属性

### entries

no setter
此 [Map] 的映射条目。

### isEmpty

no setter
此映射中是否没有任何键/值对。

### isNotEmpty

no setter
此映射中是否至少有一个键/值对。

### keys

no setter
此 [Map] 的所有键。

返回的可迭代对象具有高效的 `length` 和 `contains` 操作，分别基于映射的 [length] 和 [containsKey] 实现。

迭代顺序由具体的 `Map` 实现决定，但在映射发生变化之间必须保持一致。

在迭代键的过程中修改映射，可能会破坏迭代。

### length

no setter
映射中键/值对的数量。

### values

no setter
此 [Map] 的所有值。

值按照其对应键的顺序进行迭代。这意味着并行迭代 [keys] 和 [values] 时，可以得到相互匹配的键值对。

返回的可迭代对象具有基于映射 [length] 的高效 `length` 方法。其 [Iterable.contains] 方法基于 `==` 比较实现。

在迭代值的过程中修改映射，可能会破坏迭代。

## 实例方法

### addAll

```dart
void addAll(Map<K, V> other)
```

将 [other] 的所有键/值对添加到此映射中。

如果 [other] 中的某个键已存在于此映射中，其值会被覆盖。

此操作等价于对 other 中的每个键及其关联值执行 `this[key] = value`。该操作会迭代 [other]，因此 [other] 在迭代期间不能发生变化。

```dart
final planets = <int, String>{1: 'Mercury', 2: 'Earth'};
planets.addAll({5: 'Jupiter', 6: 'Saturn'});
print(planets); // {1: Mercury, 2: Earth, 5: Jupiter, 6: Saturn}
```

### addEntries

```dart
void addEntries(Iterable<MapEntry<K, V>> newEntries)
```

将 [newEntries] 的所有键/值对添加到此映射中。

如果 [newEntries] 中的某个键已存在于此映射中，对应的值会被覆盖。

此操作等价于对该可迭代对象中的每个 [MapEntry] 执行 `this[entry.key] = entry.value`。

```dart
final planets = <int, String>{1: 'Mercury', 2: 'Venus',
  3: 'Earth', 4: 'Mars'};
final gasGiants = <int, String>{5: 'Jupiter', 6: 'Saturn'};
final iceGiants = <int, String>{7: 'Uranus', 8: 'Neptune'};
planets.addEntries(gasGiants.entries);
planets.addEntries(iceGiants.entries);
print(planets);
// {1: Mercury, 2: Venus, 3: Earth, 4: Mars, 5: Jupiter, 6: Saturn,
//  7: Uranus, 8: Neptune}
```

### cast

```dart
Map<RK, RV> cast()
```

在必要时，提供此映射的一个视图，将其键视为 [RK]、值视为 [RV] 的实例。

如果此映射本身已经是 `Map<RK, RV>`，则原样返回。

如果此映射仅包含 [RK] 类型的键和 [RV] 类型的值，所有读取操作都能正常工作。如果某个操作暴露出非 [RK] 类型的键或非 [RV] 类型的值，该操作会抛出异常。

添加到映射中的条目必须对 `Map<K, V>` 和 `Map<RK, RV>` 都有效。

接受 `Object?` 类型参数的方法，例如 [containsKey]、[remove] 和 [operator []]，会将参数直接传递给此映射对应的方法，不做任何检查。这意味着即使看起来不应该有任何效果，`mapWithStringKeys.cast<int,int>().remove("a")` 也能成功执行。

### clear

```dart
void clear()
```

移除映射中的所有条目。

执行后，该映射为空。

```dart
final planets = <int, String>{1: 'Mercury', 2: 'Venus', 3: 'Earth'};
planets.clear(); // {}
```

### containsKey

```dart
bool containsKey(Object? key)
```

此映射是否包含给定的 [key]。

如果映射中存在任意一个键，按映射所用的相等性判断与 `key` 相等，则返回 true。

```dart
final moonCount = <String, int>{'Mercury': 0, 'Venus': 0, 'Earth': 1,
  'Mars': 2, 'Jupiter': 79, 'Saturn': 82, 'Uranus': 27, 'Neptune': 14};
final containsUranus = moonCount.containsKey('Uranus'); // true
final containsPluto = moonCount.containsKey('Pluto'); // false
```

### containsValue

```dart
bool containsValue(Object? value)
```

此映射是否包含给定的 [value]。

如果映射中存在任意一个值，按 `==` 运算符判断与 `value` 相等，则返回 true。

```dart
final moonCount = <String, int>{'Mercury': 0, 'Venus': 0, 'Earth': 1,
  'Mars': 2, 'Jupiter': 79, 'Saturn': 82, 'Uranus': 27, 'Neptune': 14};
final moons3 = moonCount.containsValue(3); // false
final moons82 = moonCount.containsValue(82); // true
```

### forEach

```dart
void forEach(void action(K key, V value))
```

对映射中的每个键/值对应用 [action]。

调用 `action` 时不得向映射添加或删除键。

```dart
final planetsByMass = <num, String>{0.81: 'Venus', 1: 'Earth',
  0.11: 'Mars', 17.15: 'Neptune'};

planetsByMass.forEach((key, value) {
  print('$key: $value');
  // 0.81: Venus
  // 1: Earth
  // 0.11: Mars
  // 17.15: Neptune
});
```

### map

```dart
Map<K2, V2> map(MapEntry<K2, V2> convert(K key, V value))
```

返回一个新映射，此映射的所有条目都经过给定的 [convert] 函数转换。

### putIfAbsent

```dart
V putIfAbsent(K key, V ifAbsent())
```

查找 [key] 对应的值；如果不存在，则添加一个新条目。

如果存在与 [key] 关联的值，则返回该值；否则调用 [ifAbsent] 获取一个新值，将 [key] 与该值关联，然后返回这个新值。

也就是说，如果该键当前在映射中，`map.putIfAbsent(key, ifAbsent)` 等价于 `map[key]`；如果该键当前不在映射中，则等价于 `map[key] = ifAbsent()`（但不保证实现该效果时实际调用了 `[]` 和 `[]=` 运算符）。

```dart
final diameters = <num, String>{1.0: 'Earth'};
final otherDiameters = <double, String>{0.383: 'Mercury', 0.949: 'Venus'};

for (final item in otherDiameters.entries) {
  diameters.putIfAbsent(item.key, () => item.value);
}
print(diameters); // {1.0: Earth, 0.383: Mercury, 0.949: Venus}

// If the key already exists, the current value is returned.
final result = diameters.putIfAbsent(0.383, () => 'Random');
print(result); // Mercury
print(diameters); // {1.0: Earth, 0.383: Mercury, 0.949: Venus}
```

允许 [ifAbsent] 函数修改映射，此时其行为与等价的 `map[key] = ifAbsent()` 相同。

### remove

```dart
V? remove(Object? key)
```

从映射中移除 [key] 及其关联的值（如果存在）。

返回移除前与 `key` 关联的值；如果 `key` 不在映射中，则返回 `null`。

请注意，某些映射允许 `null` 作为值，因此返回 `null` 并不总是意味着该键不存在。

```dart
final terrestrial = <int, String>{1: 'Mercury', 2: 'Venus', 3: 'Earth'};
final removedValue = terrestrial.remove(2); // Venus
print(terrestrial); // {1: Mercury, 3: Earth}
```

### removeWhere

```dart
void removeWhere(bool test(K key, V value))
```

移除此映射中所有满足给定 [test] 的条目。

```dart
final terrestrial = <int, String>{1: 'Mercury', 2: 'Venus', 3: 'Earth'};
terrestrial.removeWhere((key, value) => value.startsWith('E'));
print(terrestrial); // {1: Mercury, 2: Venus}
```

### update

```dart
V update(K key, V update(V value), {V ifAbsent()?})
```

更新给定 [key] 对应的值。

返回与该键关联的新值。

如果该键存在，使用当前值调用 [update]，并将新值存储到映射中。

如果该键不存在且提供了 [ifAbsent]，则调用 [ifAbsent]，并将该键及其返回值添加到映射中。

如果该键不存在，则必须提供 [ifAbsent]。

```dart
final planetsFromSun = <int, String>{1: 'Mercury', 2: 'unknown',
  3: 'Earth'};
// Update value for known key value 2.
planetsFromSun.update(2, (value) => 'Venus');
print(planetsFromSun); // {1: Mercury, 2: Venus, 3: Earth}

final largestPlanets = <int, String>{1: 'Jupiter', 2: 'Saturn',
  3: 'Neptune'};
// Key value 8 is missing from list, add it using [ifAbsent].
largestPlanets.update(8, (value) => 'New', ifAbsent: () => 'Mercury');
print(largestPlanets); // {1: Jupiter, 2: Saturn, 3: Neptune, 8: Mercury}
```

### updateAll

```dart
void updateAll(V update(K key, V value))
```

更新所有值。

迭代映射中的所有条目，并用调用 [update] 的结果更新它们。

```dart
final terrestrial = <int, String>{1: 'Mercury', 2: 'Venus', 3: 'Earth'};
terrestrial.updateAll((key, value) => value.toUpperCase());
print(terrestrial); // {1: MERCURY, 2: VENUS, 3: EARTH}
```

## 操作符

### []

```dart
V? operator [](Object? key)
```

给定 [key] 对应的值；如果 [key] 不在映射中，则为 `null`。

某些映射允许 `null` 作为值。对于这类映射，使用此运算符进行查找时，无法区分"键不在映射中"和"键存在但值为 `null`"这两种情况。如果需要区分，可以使用 [containsKey] 或 [putIfAbsent] 等方法。

### []=

```dart
void operator []=(K key, V value)
```

将 [key] 与给定的 [value] 关联。

如果该键已存在于映射中，则更改其关联的值；否则将该键/值对添加到映射中。
