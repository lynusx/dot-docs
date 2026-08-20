---
title: HashSet
slug: HashSet-class
---

基于哈希表实现的无序 [Set]。

`HashSet` 的元素必须具有一致的相等性判断和 hashCode 实现。这意味着相等性判断操作必须在元素上定义一个稳定的等价关系（自反、对称、传递，且随时间保持一致），并且 hashCode 必须与相等性判断保持一致，即被判定为相等的对象具有相同的 hashCode。

只要对象的哈希码分布良好，`HashSet` 上大多数简单操作都能以（可能是摊销意义上的）常数时间完成：[add]、[contains]、[remove] 和 [length]。

**该集合的迭代顺序未作规定，取决于所提供元素的哈希码。** 不过该顺序是稳定的：只要集合未被修改，对同一个集合进行多次迭代会得到相同的顺序。

**注意：** 在对某个集合执行操作期间（例如在 [forEach] 或 [containsAll] 调用期间执行的函数中），或在迭代该集合期间，不要修改这个集合（添加或删除元素）。

当元素位于集合中时，不要以任何会改变其相等性（从而改变其哈希码）的方式修改这些元素。某些特殊类型的集合在相等性方面可能更宽松，此时应在文档中说明其不同的行为和限制。

示例：

```dart
final letters = HashSet<String>();
```

要向集合添加数据，可使用 [add] 或 [addAll]。

```dart continued
letters.add('A');
letters.addAll({'B', 'C', 'D'});
```

要检查集合是否为空，可使用 [isEmpty] 或 [isNotEmpty]。要获取集合中元素的数量，可使用 [length]。

```dart continued
print(letters.isEmpty); // false
print(letters.length); // 4
print(letters); // fx {A, D, C, B}
```

要检查集合中是否有具有特定值的元素，可使用 [contains]。

```dart continued
final bExists = letters.contains('B'); // true
```

[forEach] 方法会对集合的每个元素调用一个函数。

```dart continued
letters.forEach(print);
// A
// D
// C
// B
```

要复制该集合，可使用 [toSet]。

```dart continued
final anotherSet = letters.toSet();
print(anotherSet); // fx {A, C, D, B}
```

要移除一个元素，可使用 [remove]。

```dart continued
final removedValue = letters.remove('A'); // true
print(letters); // fx {B, C, D}
```

要同时移除多个元素，可使用 [removeWhere] 或 [removeAll]。

```dart continued
letters.removeWhere((element) => element.startsWith('B'));
print(letters); // fx {D, C}
```

要移除此集合中所有不满足某条件的元素，可使用 [retainWhere]。

```dart continued
letters.retainWhere((element) => element.contains('C'));
print(letters); // {C}
```

要移除所有元素并清空集合，可使用 [clear]。

```dart continued
letters.clear();
print(letters.isEmpty); // true
print(letters); // {}
```

**另请参阅：**

- [Set] 是每个对象只能出现一次的集合的通用接口。
- [LinkedHashSet] 按插入顺序存储对象。
- [SplayTreeSet] 按排序顺序迭代对象。

## 构造函数

### new

```dart
HashSet({
  bool Function(E, E)? equals,
  int Function(E)? hashCode,
  bool Function(dynamic)? isValidKey,
})
```

使用提供的 [equals] 作为相等性判断依据创建一个哈希集合。

提供的 [equals] 必须定义一个稳定的等价关系，且 [hashCode] 必须与 [equals] 保持一致。

如果省略了 [equals] 或 [hashCode]，该集合会改用元素固有的 [Object.==] 和 [Object.hashCode]。

如果提供了 [equals] 和 [hashCode] 中的一个，通常也应同时提供另一个。

有些 [equals] 或 [hashCode] 函数可能并不适用于所有对象。如果提供了 [isValidKey]，会用它来检查一个可能不是 [E] 实例的潜在元素，例如 [contains] 的参数，其类型为 `Object?`。如果 [isValidKey] 对某个对象返回 `false`，则不会调用 [equals] 和 [hashCode] 函数，并且会认为 map 中不存在与该对象相等的键。[isValidKey] 函数默认只检测该对象是否是 [E] 的实例，这意味着：

```dart template:expression
HashSet<int>(equals: (int e1, int e2) => (e1 - e2) % 5 == 0,
             hashCode: (int e) => e % 5)
```

不需要传入 `isValidKey` 参数，因为它默认只接受 `int` 值，而这些值同时被 `equals` 和 `hashCode` 接受。

如果 `equals`、`hashCode`、`isValidKey` 均未提供，则默认的 `isValidKey` 会改为接受所有值。默认的相等性判断和 hashcode 运算被假定对所有对象都适用。

同样，如果 `equals` 为 [identical]、`hashCode` 为 [identityHashCode]，且省略了 `isValidKey`，则得到的集合是基于身份的，此时 `isValidKey` 默认接受所有键。这样的 map 也可以直接使用 [HashSet.identity] 创建。

### from

```dart
HashSet.from(Iterable<dynamic> elements)
```

创建一个包含所有 [elements] 的哈希集合。

按照 `HashSet<E>()` 的方式创建一个哈希集合，并将给定的所有 [elements] 添加进去。元素按顺序添加。如果 [elements] 中存在两个相等但不相同的条目，最终得到的集合中会保留第一个。

所有 [elements] 都应是 [E] 的实例。`elements` 这个可迭代对象本身可以是任意元素类型，因此该构造函数可用于对 `Set` 进行向下转型，例如：

```dart
Set<SuperType> superSet = ...;
Set<SubType> subSet =
    HashSet<SubType>.from(superSet.whereType<SubType>());
```

示例：

```dart
final numbers = <num>[10, 20, 30];
final hashSetFrom = HashSet<int>.from(numbers);
print(hashSetFrom); // fx {20, 10, 30}
```

### identity

```dart
HashSet.identity()
```

创建一个基于身份的无序集合。

实际上等价于以下简写形式：

```dart
HashSet<E>(equals: identical, hashCode: identityHashCode)
```

### of

```dart
HashSet.of(Iterable<E> elements)
```

创建一个包含所有 [elements] 的哈希集合。

按照 `HashSet<E>()` 的方式创建一个哈希集合，并将给定的所有 [elements] 添加进去。元素按顺序添加。如果 [elements] 中存在两个相等但不相同的条目，最终得到的集合中会保留第一个。示例：

```dart
final baseSet = <int>{1, 2, 3};
final hashSetOf = HashSet<num>.of(baseSet);
print(hashSetOf); // fx {3, 1, 2}
```

## 实例属性

### iterator

无 setter
提供一个用于迭代此集合元素的迭代器。

迭代顺序未作规定，但在集合未发生变化期间保持一致。
