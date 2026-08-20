---
title: SplayTreeSet
slug: SplayTreeSet-class
---

元素之间可相互排序的对象组成的 [Set]。

该集合基于自平衡二叉树实现，大多数操作都能在摊销意义上的对数时间内完成。

该集合的元素使用构造函数中传入的 `compare` 函数进行比较，无论是用于排序还是用于判断相等。如果该集合只包含对象 `a`，那么 `set.contains(b)` 当且仅当 `compare(a, b) == 0` 时才返回 `true`，甚至不会检查 `a == b` 的值。如果省略了 compare 函数，则假定这些对象都是 [Comparable]，并使用它们的 [Comparable.compareTo] 方法进行比较。在这种情况下，不可比较的对象（包括 `null`）无法作为元素使用。

**注意：** 在对某个集合执行操作期间（例如在 [forEach] 或 [containsAll] 调用期间执行的函数中），或在迭代该集合期间，不要修改这个集合（添加或删除元素）。

当元素位于集合中时，不要以任何会改变其相等性（从而改变其哈希码）的方式修改这些元素。某些特殊类型的集合在相等性方面可能更宽松，此时应在文档中说明其不同的行为和限制。

示例：

```dart
final planets = SplayTreeSet<String>((a, b) => a.compareTo(b));
```

要向集合添加数据，可使用 [add] 或 [addAll]。

```
planets.add('Neptune');
planets.addAll({'Venus', 'Mars', 'Earth', 'Jupiter'});
print(planets); // {Earth, Jupiter, Mars, Neptune, Venus}
```

要检查集合是否为空，可使用 [isEmpty] 或 [isNotEmpty]。要获取集合中元素的数量，可使用 [length]。

```
final isEmpty = planets.isEmpty; // false
final length = planets.length; // 5
```

要检查集合中是否包含特定元素，可使用 [contains]。

```
final marsExists = planets.contains('Mars'); // true
```

要通过索引获取元素的值，可使用 [elementAt]。

```
final elementAt = planets.elementAt(1);
print(elementAt); // Jupiter
```

要复制该集合，可使用 [toSet]。

```
final copySet = planets.toSet(); // a `SplayTreeSet` with the same ordering.
print(copySet); // {Earth, Jupiter, Mars, Neptune, Venus}
```

要移除一个元素，可使用 [remove]。

```
final removedValue = planets.remove('Mars'); // true
print(planets); // {Earth, Jupiter, Neptune, Venus}
```

要同时移除多个元素，可使用 [removeWhere]。

```
planets.removeWhere((element) => element.startsWith('J'));
print(planets); // {Earth, Neptune, Venus}
```

要移除此集合中所有不满足某条件的元素，可使用 [retainWhere]。

```
planets.retainWhere((element) => element.contains('Earth'));
print(planets); // {Earth}
```

要移除所有元素并清空集合，可使用 [clear]。

```
planets.clear();
print(planets.isEmpty); // true
print(planets); // {}
```

**另请参阅：**

- [Set] 是对象集合的基类。
- [HashSet] 不保证对象的迭代顺序。
- [LinkedHashSet] 按插入顺序存储对象。

## 构造函数

### new

```dart
SplayTreeSet([
  int Function(E key1, E key2)? compare,
  bool Function(dynamic potentialKey)? isValidKey,
])
```

使用给定的 compare 函数创建一个新的 [SplayTreeSet]。

如果省略了 [compare] 函数，默认使用 [Comparable.compare]，此时元素必须是可比较的。

提供的 `compare` 函数可能并不适用于所有对象，甚至可能并不适用于所有 `E` 实例。

对于向集合添加元素的操作，用户不应传入不适用于该 compare 函数的对象。

[contains]、[remove]、[lookup]、[removeAll] 和 [retainAll] 等方法的类型声明允许接受任意对象，可以使用 [isValidKey] 检测在把这些对象交给 `compare` 函数之前先过滤一遍。

如果提供了 [isValidKey]，上述方法中只有满足 `isValidKey(other)` 的值才会用 `compare` 方法进行比较。如果 `isValidKey` 函数对某个对象返回 false，则会认为该对象不在集合中。

如果省略，`isValidKey` 函数默认根据类型参数进行检测：`other is E`。

### from

```dart
SplayTreeSet.from(
  Iterable elements, [
  int Function(E key1, E key2)? compare,
  bool Function(dynamic potentialKey)? isValidKey,
])
```

创建一个包含所有 [elements] 的 [SplayTreeSet]。

该集合的行为等同于通过 `SplayTreeSet<E>(compare, isValidKey)` 创建。

所有 [elements] 都应是 [E] 的实例，且都是 [compare] 的有效参数。`elements` 这个可迭代对象本身可以是任意元素类型，因此该构造函数可用于对 `Set` 进行向下转型，例如：

```dart
Set<SuperType> superSet = ...;
Set<SubType> subSet =
    SplayTreeSet<SubType>.from(superSet.whereType<SubType>());
```

示例：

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

根据 [elements] 创建一个 [SplayTreeSet]。

该集合的行为等同于通过 `new SplayTreeSet<E>(compare, isValidKey)` 创建。

所有 [elements] 都应是 [compare] 函数的有效参数。示例：

```dart
final baseSet = <int>{1, 2, 3};
final setOf = SplayTreeSet<num>.of(baseSet);
print(setOf); // {1, 2, 3}
```
