---
title: LinkedHashSet
slug: LinkedHashSet-class
---

[LinkedHashSet] 是基于哈希表实现的 [Set]。

[Set] 的默认实现就是 [LinkedHashSet]。

`LinkedHashSet` 还会记录元素的插入顺序，迭代按从先到后的插入顺序进行。

`LinkedHashSet` 的元素必须具有一致的 [Object.==] 和 [Object.hashCode] 实现。这意味着 `==` 运算符必须在元素上定义一个稳定的等价关系（自反、对称、传递，且随时间保持一致），并且对于被 `==` 判定为相等的对象，`hashCode` 必须相同。

元素的迭代按元素插入顺序进行。后添加的元素会在迭代中排在先添加元素的后面。添加一个已存在于集合中的元素不会改变其在迭代顺序中的位置，但移除某个元素后再重新添加，会使其成为迭代中的最后一个元素。

只要对象的哈希码分布良好，`HashSet` 上大多数简单操作都能以（可能是摊销意义上的）常数时间完成：[add]、[contains]、[remove] 和 [length]。

**注意：** 在对某个集合执行操作期间（例如在 [forEach] 或 [containsAll] 调用期间执行的函数中），或在迭代该集合期间，不要修改这个集合（添加或删除元素）。

当元素位于集合中时，不要以任何会改变其相等性（从而改变其哈希码）的方式修改这些元素。某些特殊类型的集合在相等性方面可能更宽松，此时应在文档中说明其不同的行为和限制。

示例：

```dart
final planets = <String>{}; // LinkedHashSet
```

要向集合添加数据，可使用 [add] 或 [addAll]。

```dart continued
final uranusAdded = planets.add('Uranus'); // true
planets.addAll({'Venus', 'Mars', 'Earth', 'Jupiter'});
print(planets); // {Uranus, Venus, Mars, Earth, Jupiter}
```

要检查集合是否为空，可使用 [isEmpty] 或 [isNotEmpty]。要获取集合中元素的数量，可使用 [length]。

```dart continued
print(planets.isEmpty); // false
print(planets.length); // 5
```

要检查集合中是否有具有特定值的元素，可使用 [contains]。

```dart continued
final marsExists = planets.contains('Mars'); // true
```

[forEach] 方法会对集合的每个元素调用一个函数。

```dart continued
planets.forEach(print);
// Uranus
// Venus
// Mars
// Earth
// Jupiter
```

要复制该集合，可使用 [toSet]。

```dart continued
final copySet = planets.toSet();
print(copySet); // {Uranus, Venus, Mars, Earth, Jupiter}
```

要移除一个元素，可使用 [remove]。

```dart continued
final removedValue = planets.remove('Mars'); // Mars
print(planets); // {Uranus, Venus, Earth, Jupiter}
```

要同时移除多个元素，可使用 [removeWhere] 或 [removeAll]。

```dart continued
planets.removeWhere((element) => element.startsWith('E'));
print(planets); // {Uranus, Venus, Jupiter}
```

要移除此集合中所有不满足某条件的元素，可使用 [retainWhere]。

````dart continued
planets.retainWhere((element) => element.contains('Jupiter'));
print(planets); // {Jupiter}
```dart continued
要移除所有元素并清空集合，可使用 [clear]。
```dart continued
planets.clear();
print(planets.isEmpty); // true
print(planets); // {}
````

**另请参阅：**

- [Set] 是每个对象只能出现一次的集合的通用接口。
- [HashSet] 不保证对象的迭代顺序。
- [SplayTreeSet] 按排序顺序迭代对象。

## 构造函数

### new

```dart
LinkedHashSet({
  bool Function(E, E)? equals,
  int Function(E)? hashCode,
  bool Function(dynamic)? isValidKey,
})
```

使用提供的 [equals] 和 [hashCode] 创建一个按插入顺序排列的哈希集合。

提供的 [equals] 必须定义一个稳定的等价关系，且 [hashCode] 必须与 [equals] 保持一致。

如果提供了 [equals] 和 [hashCode] 中的一个，通常也应同时提供另一个。

有些 [equals] 或 [hashCode] 函数可能并不适用于所有对象。如果提供了 [isValidKey]，会用它来检查一个可能不是 [E] 实例的潜在元素，例如 [contains] 的参数，其类型为 `Object?`。如果 [isValidKey] 对某个对象返回 `false`，则不会调用 [equals] 和 [hashCode] 函数，并且会认为 map 中不存在与该对象相等的键。[isValidKey] 函数默认只检测该对象是否是 [E] 的实例，这意味着：

```dart template:expression
LinkedHashSet<int>(equals: (int e1, int e2) => (e1 - e2) % 5 == 0,
                   hashCode: (int e) => e % 5);
```

不需要传入 `isValidKey` 参数，因为它默认只接受 `int` 值，而这些值同时被 `equals` 和 `hashCode` 接受。

如果 `equals`、`hashCode`、`isValidKey` 均未提供，则默认的 `isValidKey` 会改为接受所有值。默认的相等性判断和 hashcode 运算被假定对所有对象都适用。

同样，如果 `equals` 为 [identical]、`hashCode` 为 [identityHashCode]，且省略了 `isValidKey`，则得到的集合是基于身份的，此时 `isValidKey` 默认接受所有键。这样的 map 也可以直接使用 [LinkedHashSet.identity] 创建。

### from

```dart
LinkedHashSet.from(Iterable<dynamic> elements)
```

创建一个包含所有 [elements] 的链式哈希集合。

按照 `LinkedHashSet<E>()` 的方式创建一个链式哈希集合，并按 `elements` 的迭代顺序将其每个元素添加到此集合中。

所有 [elements] 都应是 [E] 的实例。`elements` 这个可迭代对象本身可以是任意元素类型，因此该构造函数可用于对 `Set` 进行向下转型，例如：

```dart
Set<SuperType> superSet = ...;
Iterable<SuperType> tmp = superSet.where((e) => e is SubType);
Set<SubType> subSet = LinkedHashSet<SubType>.from(tmp);
```

示例：

```dart
final numbers = <num>[10, 20, 30];
final setFrom = LinkedHashSet<int>.from(numbers);
print(setFrom); // {10, 20, 30}
```

### identity

```dart
LinkedHashSet.identity()
```

创建一个基于身份的、按插入顺序排列的集合。

实际上等价于以下简写形式：

```dart
LinkedHashSet<E>(equals: identical, hashCode: identityHashCode)
```

### of

```dart
LinkedHashSet.of(Iterable<E> elements)
```

根据 [elements] 创建一个链式哈希集合。

按照 `LinkedHashSet<E>()` 的方式创建一个链式哈希集合，并按 `elements` 的迭代顺序将其每个元素添加到此集合中。示例：

```dart
final baseSet = <int>{1, 2, 3};
final setOf = LinkedHashSet<num>.of(baseSet);
print(setOf); // {1, 2, 3}
```

## 实例属性

### iterator

无 setter
提供一个按插入顺序迭代集合元素的迭代器。

## 实例方法

### forEach

```dart
void forEach(void action(E element))
```

对集合的每个元素执行一个函数。

元素按插入顺序进行迭代。
