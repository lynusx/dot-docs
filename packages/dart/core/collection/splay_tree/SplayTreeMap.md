---
title: SplayTreeMap
slug: SplayTreeMap-class
---

A [Map] of objects that can be ordered relative to each other.

The map is based on a self-balancing binary tree. It allows most single-entry operations in amortized logarithmic time.

Keys of the map are compared using the `compare` function passed in the constructor, both for ordering and for equality. If the map contains only the key `a`, then `map.containsKey(b)` will return `true` if and only if `compare(a, b) == 0`, and the value of `a == b` is not even checked. If the compare function is omitted, the objects are assumed to be [Comparable], and are compared using their [Comparable.compareTo] method. Non-comparable objects (including `null`) will not work as keys in that case.

To allow calling [operator []], [remove] or [containsKey] with objects that are not supported by the `compare` function, an extra `isValidKey` predicate function can be supplied. This function is tested before using the `compare` function on an argument value that may not be a [K] value. If omitted, the `isValidKey` function defaults to testing if the value is a [K].

**Notice:** Do not modify a map (add or remove keys) while an operation is being performed on that map, for example in functions called during a [forEach] or [putIfAbsent] call, or while iterating the map ([keys], [values] or [entries]).

Example:

```dart
final planetsByMass = SplayTreeMap<double, String>((a, b) => a.compareTo(b));
```

To add data to a map, use [operator[]=], [addAll] or [addEntries].

```
planetsByMass[0.06] = 'Mercury';
planetsByMass
    .addAll({0.81: 'Venus', 1.0: 'Earth', 0.11: 'Mars', 317.83: 'Jupiter'});
```

To check if the map is empty, use [isEmpty] or [isNotEmpty]. To find the number of map entries, use [length].

```
print(planetsByMass.isEmpty); // false
print(planetsByMass.length); // 5
```

The [forEach] method calls a function for each key/value entry of the map.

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

To check whether the map has an entry with a specific key, use [containsKey].

```
final keyOneExists = planetsByMass.containsKey(1.0); // true
final keyFiveExists = planetsByMass.containsKey(5); // false
```

To check whether the map has an entry with a specific value, use [containsValue].

```
final earthExists = planetsByMass.containsValue('Earth'); // true
final plutoExists = planetsByMass.containsValue('Pluto'); // false
```

To remove an entry with a specific key, use [remove].

```
final removedValue = planetsByMass.remove(1.0);
print(removedValue); // Earth
```

To remove multiple entries at the same time, based on their keys and values, use [removeWhere].

```
planetsByMass.removeWhere((key, value) => key <= 1);
print(planetsByMass); // {317.83: Jupiter}
```

To conditionally add or modify a value for a specific key, depending on whether there already is an entry with that key, use [putIfAbsent] or [update].

```
planetsByMass.update(1, (v) => '', ifAbsent: () => 'Earth');
planetsByMass.putIfAbsent(317.83, () => 'Another Jupiter');
print(planetsByMass); // {1.0: Earth, 317.83: Jupiter}
```

To update the values of all keys, based on the existing key and value, use [updateAll].

```
planetsByMass.updateAll((key, value) => 'X');
print(planetsByMass); // {1.0: X, 317.83: X}
```

To remove all entries and empty the map, use [clear].

```
planetsByMass.clear();
print(planetsByMass.isEmpty); // false
print(planetsByMass); // {}
```

**See also:**

- [Map], the general interface of key/value pair collections.
- [HashMap] is unordered (the order of iteration is not guaranteed).
- [LinkedHashMap] iterates in key insertion order.

## 构造函数

### from

```dart
SplayTreeMap.from(
  Map<Object?, Object?> other, [
  int Function(K key1, K key2)? compare,
  bool Function(dynamic potentialKey)? isValidKey,
])
```

Creates a [SplayTreeMap] that contains all key/value pairs of [other].

The keys must all be instances of [K] and the values of [V]. The [other] map itself can have any type. Example:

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

Creates a [SplayTreeMap] where the keys and values are computed from the [iterable].

For each element of the [iterable] this constructor computes a key/value pair, by applying [key] and [value] respectively.

The keys of the key/value pairs do not need to be unique. The last occurrence of a key will simply overwrite any previous value.

If no functions are specified for [key] and [value], the default is to use the iterable value itself. Example:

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

Creates a [SplayTreeMap] associating the given [keys] to [values].

This constructor iterates over [keys] and [values] and maps each element of [keys] to the corresponding element of [values].

If [keys] contains the same object multiple times, the last occurrence overwrites the previous value.

It is an error if the two [Iterable]s don't have the same length. Example:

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

Creates a [SplayTreeMap] that contains all key/value pairs of [other]. Example:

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

The first key in the map.

Returns `null` if the map is empty.

### firstKeyAfter

```dart
K? firstKeyAfter(K key)
```

Get the first key in the map that is strictly larger than [key]. Returns `null` if such a key was not found.

### lastKey

```dart
K? lastKey()
```

The last key in the map.

Returns `null` if the map is empty.

### lastKeyBefore

```dart
K? lastKeyBefore(K key)
```

The last key in the map that is strictly smaller than [key].

Returns `null` if such a key was not found.
