---
title: SplayTreeSet
slug: SplayTreeSet-class
---

A [Set] of objects that can be ordered relative to each other.

The set is based on a self-balancing binary tree. It allows most operations in amortized logarithmic time.

Elements of the set are compared using the `compare` function passed in the constructor, both for ordering and for equality. If the set contains only an object `a`, then `set.contains(b)` will return `true` if and only if `compare(a, b) == 0`, and the value of `a == b` is not even checked. If the compare function is omitted, the objects are assumed to be [Comparable], and are compared using their [Comparable.compareTo] method. Non-comparable objects (including `null`) will not work as an element in that case.

**Note:** Do not modify a set (add or remove elements) while an operation is being performed on that set, for example in functions called during a [forEach] or [containsAll] call, or while iterating the set.

Do not modify elements in a way which changes their equality (and thus their hash code) while they are in the set. Some specialized kinds of sets may be more permissive with regards to equality, in which case they should document their different behavior and restrictions.

Example:

```dart
final planets = SplayTreeSet<String>((a, b) => a.compareTo(b));
```

To add data to a set, use [add] or [addAll].

```
planets.add('Neptune');
planets.addAll({'Venus', 'Mars', 'Earth', 'Jupiter'});
print(planets); // {Earth, Jupiter, Mars, Neptune, Venus}
```

To check if the set is empty, use [isEmpty] or [isNotEmpty]. To find the number of elements in the set, use [length].

```
final isEmpty = planets.isEmpty; // false
final length = planets.length; // 5
```

To check whether the set contains a specific element, use [contains].

```
final marsExists = planets.contains('Mars'); // true
```

To get element value using index, use [elementAt].

```
final elementAt = planets.elementAt(1);
print(elementAt); // Jupiter
```

To make a copy of set, use [toSet].

```
final copySet = planets.toSet(); // a `SplayTreeSet` with the same ordering.
print(copySet); // {Earth, Jupiter, Mars, Neptune, Venus}
```

To remove an element, use [remove].

```
final removedValue = planets.remove('Mars'); // true
print(planets); // {Earth, Jupiter, Neptune, Venus}
```

To remove multiple elements at the same time, use [removeWhere].

```
planets.removeWhere((element) => element.startsWith('J'));
print(planets); // {Earth, Neptune, Venus}
```

To removes all elements in this set that do not meet a condition, use [retainWhere].

```
planets.retainWhere((element) => element.contains('Earth'));
print(planets); // {Earth}
```

To remove all elements and empty the set, use [clear].

```
planets.clear();
print(planets.isEmpty); // true
print(planets); // {}
```

**See also:**

- [Set] is a base-class for collection of objects.
- [HashSet] the order of the objects in the iterations is not guaranteed.
- [LinkedHashSet] objects stored based on insertion order.

## 构造函数

### new

```dart
SplayTreeSet([
  int Function(E key1, E key2)? compare,
  bool Function(dynamic potentialKey)? isValidKey,
])
```

Create a new [SplayTreeSet] with the given compare function.

If the [compare] function is omitted, it defaults to [Comparable.compare], and the elements must be comparable.

A provided `compare` function may not work on all objects. It may not even work on all `E` instances.

For operations that add elements to the set, the user is supposed to not pass in objects that don't work with the compare function.

The methods [contains], [remove], [lookup], [removeAll] or [retainAll] are typed to accept any object(s), and the [isValidKey] test can used to filter those objects before handing them to the `compare` function.

If [isValidKey] is provided, only values satisfying `isValidKey(other)` are compared using the `compare` method in the methods mentioned above. If the `isValidKey` function returns false for an object, it is assumed to not be in the set.

If omitted, the `isValidKey` function defaults to checking against the type parameter: `other is E`.

### from

```dart
SplayTreeSet.from(
  Iterable elements, [
  int Function(E key1, E key2)? compare,
  bool Function(dynamic potentialKey)? isValidKey,
])
```

Creates a [SplayTreeSet] that contains all [elements].

The set works as if created by `SplayTreeSet<E>(compare, isValidKey)`.

All the [elements] should be instances of [E] and valid arguments to [compare]. The `elements` iterable itself may have any element type, so this constructor can be used to down-cast a `Set`, for example as:

```dart
Set<SuperType> superSet = ...;
Set<SubType> subSet =
    SplayTreeSet<SubType>.from(superSet.whereType<SubType>());
```

Example:

```dart
final numbers = <num>[20, 30, 10];
final setFrom = SplayTreeSet<int>.from(numbers);
print(setFrom); // {10, 20, 30}
```

### of

```dart
SplayTreeSet.of(
  Iterable<E> elements, [
  int Function(E key1, E key2)? compare,
  bool Function(dynamic potentialKey)? isValidKey,
])
```

Creates a [SplayTreeSet] from [elements].

The set works as if created by `new SplayTreeSet<E>(compare, isValidKey)`.

All the [elements] should be valid as arguments to the [compare] function. Example:

```dart
final baseSet = <int>{1, 2, 3};
final setOf = SplayTreeSet<num>.of(baseSet);
print(setOf); // {1, 2, 3}
```
