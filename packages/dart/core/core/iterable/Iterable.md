---
title: Iterable
slug: Iterable-class
---

一组可以顺序访问的值（即"元素"）的集合。

可迭代对象（Iterable）的元素通过 [iterator] 获取器取得的 [Iterator] 来访问，并使用它逐步遍历这些值。用迭代器逐步遍历的方式是调用 [Iterator.moveNext]，如果该调用返回 `true`，说明迭代器已移动到下一个元素，此时可通过 [Iterator.current] 获取该元素。如果该调用返回 `false`，说明没有更多元素了。只有在最近一次调用 [Iterator.moveNext] 返回 `true` 后，才能使用 [Iterator.current] 的值。如果在某个迭代器第一次调用 [Iterator.moveNext] 之前，或在某次调用返回 false 或抛出错误之后使用它，读取 [Iterator.current] 可能抛出异常，也可能返回任意值。

可以从同一个 `Iterable` 创建多个迭代器。每次读取 `iterator`，都会返回一个新的迭代器，不同的迭代器可以独立地逐步遍历，各自都能访问该可迭代对象的全部元素。同一个可迭代对象的多个迭代器 _应当_ 以相同的顺序提供相同的值（除非底层集合在多次迭代之间被修改，某些集合是允许这样做的）。

也可以使用 for-in 循环结构遍历 `Iterable` 的元素，其底层正是使用了 `iterator` 获取器。例如，可以遍历 [Map] 的所有键，因为 `Map` 的键是可迭代的。

```dart
var kidsBooks = {'Matilda': 'Roald Dahl',
                 'Green Eggs and Ham': 'Dr Seuss',
                 'Where the Wild Things Are': 'Maurice Sendak'};
for (var book in kidsBooks.keys) {
  print('$book was written by ${kidsBooks[book]}');
}
```

[List] 和 [Set] 类都是 `Iterable`，`dart:collection` 库中的大多数类也是如此。

某些 [Iterable] 集合是可以修改的。向 `List` 或 `Set` 添加元素会改变它所包含的元素，向 `Map` 添加新键也会改变 [Map.keys] 的元素。在改动之后创建的迭代器会提供新的元素，且可能保留、也可能不保留已有元素的顺序（例如，向 [HashSet] 添加单个元素后，其顺序可能会完全改变）。

在迭代 _过程中_ 修改集合，通常是 _不允许_ 的。这样做会破坏迭代，其表现通常是下一次调用 [Iterator.moveNext] 时抛出 [ConcurrentModificationError]。集合的改动不应影响 [Iterator.current] 获取器的当前值——`current` 值是由上一次调用 [Iterator.moveNext] 设置的。

有些可迭代对象每次被迭代时都会动态计算其元素，例如由 [Iterable.generate] 返回的可迭代对象，或者由 `sync*` 生成器函数返回的可迭代对象。如果该计算不依赖于其他可能变化的对象，那么每次迭代生成的序列都应该相同。

除 `iterator` 本身之外，`Iterable` 的其他成员都通过查看该可迭代对象的元素来工作。这可以通过遍历 [iterator] 来实现，但某些类可能有更高效的方式来找到结果（例如 [List] 上的 [last] 或 [length]，或者 [Set] 上的 [contains]）。

返回另一个 `Iterable` 的方法（如 [map] 和 [where]）都是 _惰性（lazy）_ 的——它们只会在返回的可迭代对象被迭代时（且仅在必要时）迭代原始对象，而不会提前进行。

由于一个可迭代对象可能被迭代不止一次，不建议在迭代器中出现可被检测到的副作用。对于 [map]、[where] 这类方法，返回的可迭代对象会在每次迭代时执行传入的参数函数，因此这些函数同样不应带有副作用。

`Iterable` 声明提供了一个默认实现，可以通过继承或混入来实现 `Iterable` 接口。它使用 [iterator] 提供的 [Iterator]，实现了除 [iterator] 获取器本身之外的所有成员。`Iterable` 接口的实现在能够做到时，应当为 `Iterable` 的成员提供更高效的实现。

## 构造函数

### empty

```dart
const Iterable.empty()
```

创建一个空的可迭代对象。

该空的可迭代对象没有元素，对它进行迭代总是会立即停止。

### generate

```dart
Iterable.generate(int count, [E generator(int index)?])
```

创建一个动态生成其元素的 `Iterable`。

生成的可迭代对象有 [count] 个元素，索引 `n` 处的元素通过调用 `generator(n)` 计算得到。这些值不会被缓存，因此每次迭代都会重新计算。

如果省略 [generator]，则默认使用整数上的恒等函数 `(int x) => x`，因此只有当类型参数允许整数值时（即 [E] 是 [int] 的超类型），才可以省略它。

作为一个 `Iterable`，`Iterable.generate(n, generator))` 等价于 `const [0, ..., n - 1].map(generator)`。

### withIterator

```dart
Iterable.withIterator(Iterator<E> Function() iteratorFactory)
```

从 [Iterator] 工厂创建一个 [Iterable]。

返回的可迭代对象每次读取 [iterator] 时，都会调用所提供的 [iteratorFactory] 函数创建一个新的迭代器。[iteratorFactory] 函数每次调用都必须返回一个新的 `Iterator<E>` 实例。

当需要从自定义迭代器创建可迭代对象，或希望每次使用时都确保有全新的迭代状态时，此工厂很有用。

示例：

```dart
final numbers = Iterable.withIterator(() => [1, 2, 3].iterator);
print(numbers.toList()); // [1, 2, 3]
```

## 静态方法

### castFrom

```dart
Iterable<T> castFrom(Iterable<S> source)
```

将 [source] 适配为一个 `Iterable<T>`。

任何时候，如果该可迭代对象要产出的元素不是 [T] 的实例，该元素访问就会抛出异常。如果 [source] 的所有元素实际上都是 [T] 的实例，或者只访问那些实际是 [T] 实例的元素，那么得到的可迭代对象就可以当作 `Iterable<T>` 使用。

### iterableToFullString

```dart
String iterableToFullString(
  Iterable iterable, [
  String leftDelimiter = '(',
  String rightDelimiter = ')',
])
```

将 `Iterable` 转换为字符串。

将每个元素转换为字符串，并用 ", " 分隔各结果，然后将结果用 [leftDelimiter] 和 [rightDelimiter] 包裹起来。

与 [iterableToShortString] 不同，此转换不会省略任何元素，也不会对结果大小设置任何限制。

能够处理循环引用的情况，即某个元素转换为字符串的过程中又需要把 [iterable] 再次转换为字符串。

### iterableToShortString

```dart
String iterableToShortString(
  Iterable iterable, [
  String leftDelimiter = '(',
  String rightDelimiter = ')',
])
```

像 [Iterable.toString] 一样，将 `Iterable` 转换为字符串。

允许使用除 "(" 和 ")" 之外的其他分隔符。

能够处理循环引用的情况，即某个元素转换为字符串的过程中又需要把 [iterable] 再次转换为字符串。

## 实例属性

### first

no setter
第一个元素。

如果 `this` 为空，则抛出 [StateError]。否则按迭代顺序返回第一个元素，等价于 `this.elementAt(0)`。

### isEmpty

no setter
此集合是否没有元素。

可以通过检查 `iterator.moveNext()` 是否返回 `false` 来计算。

示例：

```dart
final emptyList = <int>[];
print(emptyList.isEmpty); // true;
print(emptyList.iterator.moveNext()); // false
```

### isNotEmpty

no setter
此集合是否至少有一个元素。

可以通过检查 `iterator.moveNext()` 是否返回 `true` 来计算。

示例：

```dart
final numbers = <int>{1, 2, 3};
print(numbers.isNotEmpty); // true;
print(numbers.iterator.moveNext()); // true
```

### iterator

no setter
一个新的 `Iterator`，用于迭代此 `Iterable` 的元素。

可迭代对象类可以指定其元素的迭代顺序（例如 [List] 总是按索引顺序迭代），也可以不指定顺序（例如基于哈希的 [Set] 可以按任意顺序迭代）。

每次读取 `iterator`，都会返回一个新的迭代器，可用来重新迭代所有元素。只要底层集合未发生变化，同一个可迭代对象的多个迭代器就可以独立地逐步遍历，但应以相同的顺序返回相同的元素。

修改集合可能导致新的迭代器产出不同的元素，也可能改变已有元素的顺序。[List] 精确指定了其迭代顺序，因此修改列表会以可预测的方式改变迭代顺序。基于哈希的 [Set] 在添加新元素时，其迭代顺序可能会完全改变。

在创建新迭代器之后修改底层集合，可能导致该迭代器下一次调用 [Iterator.moveNext] 时出错。任何 _可修改_ 的可迭代对象类都应说明哪些操作会破坏迭代。

### last

no setter
最后一个元素。

如果 `this` 为空，则抛出 [StateError]。否则可能会遍历所有元素，并返回最后看到的那个元素。有些可迭代对象可能有更高效的方式来找到最后一个元素（例如列表可以直接访问最后一个元素，而无需遍历前面的元素）。

### length

no setter
此 [Iterable] 中的元素个数。

统计所有元素可能需要遍历全部元素，因此可能较慢。某些可迭代对象有更高效的方式来找到元素个数，这些实现 _必须_ 重写 `length` 的默认实现。

### single

no setter
检查此可迭代对象是否只有一个元素，并返回该元素。

如果 `this` 为空或有多于一个元素，则抛出 [StateError]。此操作不会遍历超过第二个元素。

## 实例方法

### any

```dart
bool any(bool test(E element))
```

检查此可迭代对象是否有任意元素满足 [test]。

按迭代顺序检查每个元素，只要其中有元素使 [test] 返回 `true`，就返回 `true`，否则返回 false。如果该可迭代对象为空，返回 `false`。

示例：

```dart
final numbers = <int>[1, 2, 3, 5, 6, 7];
var result = numbers.any((element) => element >= 5); // true;
result = numbers.any((element) => element >= 10); // false;
```

### cast

```dart
Iterable<R> cast()
```

将此可迭代对象作为一个 [R] 实例的可迭代对象的视图。

如果此可迭代对象只包含 [R] 的实例，所有操作都能正确工作。如果任何操作尝试访问一个不是 [R] 实例的元素，该访问就会抛出异常。

当返回的可迭代对象创建一个依赖于类型 [R] 的新对象时（例如通过 [toList]），该新对象的类型将恰好是 [R]。

### contains

```dart
bool contains(Object? element)
```

此集合是否包含一个与 [element] 相等的元素。

此操作会按顺序检查每个元素是否与 [element] 相等，除非有更高效的方式来查找与 [element] 相等的元素。一旦找到相等的元素就会停止迭代。

用于判断 [element] 是否与可迭代对象中某个元素相等的相等性，默认使用该元素的 [Object.==]。

某些类型的可迭代对象可能对其元素使用不同的相等性判断。例如，[Set] 的 `contains` 可能使用一种自定义的相等性（参见 [Set.identity]）。同样，[Map.keys] 调用返回的 `Iterable` 应使用与该 `Map` 判断键时相同的相等性。

示例：

```dart
final gasPlanets = <int, String>{1: 'Jupiter', 2: 'Saturn'};
final containsOne = gasPlanets.keys.contains(1); // true
final containsFive = gasPlanets.keys.contains(5); // false
final containsJupiter = gasPlanets.values.contains('Jupiter'); // true
final containsMercury = gasPlanets.values.contains('Mercury'); // false
```

### elementAt

```dart
E elementAt(int index)
```

返回第 [index] 个元素。

[index] 必须是非负数且小于 [length]。索引 0 表示第一个元素（因此 `iterable.elementAt(0)` 等价于 `iterable.first`）。

可能会按迭代顺序遍历元素，跳过前 [index] 个元素后返回下一个。有些可迭代对象可能有更高效的方式来找到该元素。

示例：

```dart
final numbers = <int>[1, 2, 3, 5, 6, 7];
final elementAt = numbers.elementAt(4); // 6
```

### every

```dart
bool every(bool test(E element))
```

检查此可迭代对象的每个元素是否都满足 [test]。

按迭代顺序检查每个元素，只要其中有元素使 [test] 返回 `false`，就返回 `false`，否则返回 `true`。如果该可迭代对象为空，返回 `true`。

示例：

```dart
final planetsByMass = <double, String>{0.06: 'Mercury', 0.81: 'Venus',
  0.11: 'Mars'};
// 检查所有键是否都小于 1。
final every = planetsByMass.keys.every((key) => key < 1.0); // true
```

### expand

```dart
Iterable<T> expand(Iterable<T> toElements(E element))
```

将此 [Iterable] 的每个元素展开成零个或多个元素。

对此可迭代对象的每个元素，按迭代顺序遍历 [toElements] 返回的元素，得到最终结果的 Iterable。

返回的 [Iterable] 是惰性的，每次迭代返回的可迭代对象时，都会对此可迭代对象的每个元素调用 [toElements]。

示例：

```dart
Iterable<int> count(int n) sync* {
  for (var i = 1; i <= n; i++) {
    yield i;
   }
 }

var numbers = [1, 3, 0, 2];
print(numbers.expand(count)); // (1, 1, 2, 3, 1, 2)
```

等价于：

```
Iterable<T> expand<T>(Iterable<T> toElements(E e)) sync* {
  for (var value in this) {
    yield* toElements(value);
  }
}
```

### firstWhere

```dart
E firstWhere(bool test(E element), {E orElse()?})
```

满足给定谓词 [test] 的第一个元素。

遍历各元素，返回第一个满足 [test] 的元素。

示例：

```dart
final numbers = <int>[1, 2, 3, 5, 6, 7];
var result = numbers.firstWhere((element) => element < 5); // 1
result = numbers.firstWhere((element) => element > 5); // 6
result =
    numbers.firstWhere((element) => element > 10, orElse: () => -1); // -1
```

如果没有元素满足 [test]，则返回调用 [orElse] 函数的结果。如果省略 [orElse]，则默认抛出 [StateError]。一旦找到第一个匹配的元素就会停止迭代。

### fold

```dart
T fold(T initialValue, T combine(T previousValue, E element))
```

通过反复将该集合的每个元素与一个已有的值组合，将该集合归约为单个值。

以 [initialValue] 作为初始值，然后遍历各元素，用 [combine] 函数根据每个元素更新该值，其效果等同于：

```
var value = initialValue;
for (E element in this) {
  value = combine(value, element);
}
return value;
```

计算可迭代对象元素总和的示例：

```dart
final numbers = <double>[10, 2, 5, 0.5];
const initialValue = 100.0;
final result = numbers.fold<double>(
    initialValue, (previousValue, element) => previousValue + element);
print(result); // 117.5
```

### followedBy

```dart
Iterable<E> followedBy(Iterable<E> other)
```

创建此可迭代对象与 [other] 的惰性拼接结果。

返回的可迭代对象会先提供与此可迭代对象相同的元素，然后再提供 [other] 的元素，顺序与原始各可迭代对象中的顺序一致。

示例：

```dart
var planets = <String>['Earth', 'Jupiter'];
var updated = planets.followedBy(['Mars', 'Venus']);
print(updated); // (Earth, Jupiter, Mars, Venus)
```

### forEach

```dart
void forEach(void action(E element))
```

按迭代顺序对此可迭代对象的每个元素调用 [action]。

示例：

```dart
final numbers = <int>[1, 2, 6, 7];
numbers.forEach(print);
// 1
// 2
// 6
// 7
```

### join

```dart
String join([String separator = ""])
```

将每个元素转换为 [String]，并把这些字符串连接起来。

遍历此可迭代对象的各元素，通过调用 [Object.toString] 将每个元素转换为 [String]，然后把这些字符串连接起来，元素之间用 [separator] 字符串隔开。

示例：

```dart
final planetsByMass = <double, String>{0.06: 'Mercury', 0.81: 'Venus',
  0.11: 'Mars'};
final joinedNames = planetsByMass.values.join('-'); // Mercury-Venus-Mars
```

### lastWhere

```dart
E lastWhere(bool test(E element), {E orElse()?})
```

满足给定谓词 [test] 的最后一个元素。

可以直接访问其元素的可迭代对象，可能以任意顺序检查其元素（例如列表可能先检查最后一个元素，再向列表开头方向移动）。默认实现按迭代顺序遍历各元素，对每个元素检查 `test(element)`，最终返回最后一个匹配的元素。

示例：

```dart
final numbers = <int>[1, 2, 3, 5, 6, 7];
var result = numbers.lastWhere((element) => element < 5); // 3
result = numbers.lastWhere((element) => element > 5); // 7
result = numbers.lastWhere((element) => element > 10,
    orElse: () => -1); // -1
```

如果没有元素满足 [test]，则返回调用 [orElse] 函数的结果。如果省略 [orElse]，则默认抛出 [StateError]。

### map

```dart
Iterable<T> map(T toElement(E e))
```

对此可迭代对象的当前元素应用 [toElement] 后得到的元素。

返回一个新的惰性 [Iterable]，其元素是通过对此 `Iterable` 的每个元素按迭代顺序调用 `toElement` 创建的。

返回的可迭代对象是惰性的，因此它不会在自身被迭代之前遍历此可迭代对象的元素，之后会应用 [toElement] 逐个创建元素。转换后的元素不会被缓存。多次迭代返回的 [Iterable]，会在每次迭代时对每个元素调用一次传入的 [toElement] 函数。

返回的可迭代对象上的方法，可以在不需要某个元素的结果时省略对该元素调用 `toElement`。例如，[elementAt] 可能只调用一次 `toElement`。

等价于：

```
Iterable<T> map<T>(T toElement(E e)) sync* {
  for (var value in this) {
    yield toElement(value);
  }
}
```

示例：

```dart import:convert
var products = jsonDecode('''
[
  {"name": "Screwdriver", "price": 42.00},
  {"name": "Wingnut", "price": 0.50}
]
''');
var values = products.map((product) => product['price'] as double);
var totalPrice = values.fold(0.0, (a, b) => a + b); // 42.5.
```

### reduce

```dart
E reduce(E combine(E value, E element))
```

通过反复使用所提供的函数组合该集合的各元素，将该集合归约为单个值。

该可迭代对象必须至少有一个元素。如果只有一个元素，就返回该元素。

否则，此方法从迭代器给出的第一个元素开始，然后按迭代顺序将它与剩余元素依次组合，其效果等同于：

```
E value = iterable.first;
iterable.skip(1).forEach((element) {
  value = combine(value, element);
});
return value;
```

计算可迭代对象元素总和的示例：

```dart
final numbers = <double>[10, 2, 5, 0.5];
final result = numbers.reduce((value, element) => value + element);
print(result); // 17.5
```

如果该可迭代对象可能为空，请考虑使用 [fold]。

### singleWhere

```dart
E singleWhere(bool test(E element), {E orElse()?})
```

满足 [test] 的那个唯一元素。

检查各元素，看 `test(element)` 是否返回 true。如果恰好有一个元素满足 [test]，则返回该元素。如果找到多于一个匹配的元素，抛出 [StateError]。如果没有找到匹配的元素，返回 [orElse] 的结果。如果省略 [orElse]，则默认抛出 [StateError]。

示例：

```dart
final numbers = <int>[2, 2, 10];
var result = numbers.singleWhere((element) => element > 5); // 10
```

当没有找到匹配的元素时，会改为返回调用 [orElse] 的结果。

```dart continued
result = numbers.singleWhere((element) => element == 1,
    orElse: () => -1); // -1
```

不能存在多于一个匹配的元素。

```dart continued
result = numbers.singleWhere((element) => element == 2); // 抛出 Error。
```

### skip

```dart
Iterable<E> skip(int count)
```

创建一个提供除前 [count] 个元素之外所有元素的 [Iterable]。

当返回的可迭代对象被迭代时，它会开始迭代 `this`，先跳过最初的 [count] 个元素。如果 `this` 的元素少于 `count` 个，那么得到的 Iterable 为空。之后，剩余的元素会按此可迭代对象中相同的顺序被迭代。

有些可迭代对象可能无需先遍历前面的元素，就能找到后面的元素，例如迭代 [List] 时。这类可迭代对象可以忽略最初跳过的那些元素。

示例：

```dart
final numbers = <int>[1, 2, 3, 5, 6, 7];
final result = numbers.skip(4); // (6, 7)
final skipAll = numbers.skip(100); // () - no elements.
```

[count] 不能为负数。

### skipWhile

```dart
Iterable<E> skipWhile(bool test(E value))
```

创建一个跳过前导元素（只要满足 [test]）的 `Iterable`。

过滤是惰性发生的。返回的可迭代对象每个新的 [Iterator] 都会遍历 `this` 的全部元素。

返回的可迭代对象通过迭代此可迭代对象来提供元素，但会跳过所有 `test(element)` 返回 true 的前导元素。如果所有元素都满足 `test`，得到的可迭代对象为空；否则，它会从第一个使 `test(element)` 返回 `false` 的元素开始，按原始顺序迭代剩余元素。

示例：

```dart
final numbers = <int>[1, 2, 3, 5, 6, 7];
var result = numbers.skipWhile((x) => x < 5); // (5, 6, 7)
result = numbers.skipWhile((x) => x != 3); // (3, 5, 6, 7)
result = numbers.skipWhile((x) => x != 4); // ()
result = numbers.skipWhile((x) => x.isOdd); // (2, 3, 5, 6, 7)
```

### take

```dart
Iterable<E> take(int count)
```

创建一个由此可迭代对象前 [count] 个元素组成的惰性可迭代对象。

如果 `this` 包含的元素少于 `count` 个，返回的 `Iterable` 可能包含少于 `count` 个元素。

这些元素可以通过逐步遍历 [iterator]，直到看到 [count] 个元素来计算得到。

`count` 不能为负数。

示例：

```dart
final numbers = <int>[1, 2, 3, 5, 6, 7];
final result = numbers.take(4); // (1, 2, 3, 5)
final takeAll = numbers.take(100); // (1, 2, 3, 5, 6, 7)
```

### takeWhile

```dart
Iterable<E> takeWhile(bool test(E value))
```

创建一个由满足 [test] 的前导元素组成的惰性可迭代对象。

过滤是惰性发生的。返回的可迭代对象每个新的迭代器，都会开始迭代 `this` 的元素。

这些元素可以通过逐步遍历 [iterator]，直到找到某个使 `test(element)` 为 false 的元素来计算得到。到那时，返回的可迭代对象就会停止（其 `moveNext()` 返回 false）。

示例：

```dart
final numbers = <int>[1, 2, 3, 5, 6, 7];
var result = numbers.takeWhile((x) => x < 5); // (1, 2, 3)
result = numbers.takeWhile((x) => x != 3); // (1, 2)
result = numbers.takeWhile((x) => x != 4); // (1, 2, 3, 5, 6, 7)
result = numbers.takeWhile((x) => x.isOdd); // (1)
```

### toList

```dart
List<E> toList({bool growable = true})
```

创建一个包含此 [Iterable] 各元素的 [List]。

元素按迭代顺序排列。如果 [growable] 为 false，该列表就是定长的。

示例：

```dart
final planets = <int, String>{1: 'Mercury', 2: 'Venus', 3: 'Mars'};
final keysList = planets.keys.toList(growable: false); // [1, 2, 3]
final valuesList =
    planets.values.toList(growable: false); // [Mercury, Venus, Mars]
```

### toSet

```dart
Set<E> toSet()
```

创建一个与此可迭代对象包含相同元素的 [Set]。

如果该可迭代对象中某个元素出现不止一次，或包含一个或多个相等的元素，得到的集合所含元素可能比该可迭代对象少。集合中元素的顺序不保证与该可迭代对象中的顺序相同。

示例：

```dart
final planets = <int, String>{1: 'Mercury', 2: 'Venus', 3: 'Mars'};
final valueSet = planets.values.toSet(); // {Mercury, Venus, Mars}
```

### toString

```dart
String toString()
```

返回 `this`（部分）元素的字符串表示形式。

元素由其自身的 `toString` 结果表示。

默认表示形式总是包含前三个元素。如果该可迭代对象中的元素少于一百个，还会包含最后两个元素。

如果得到的字符串不超过 80 个字符，则会从该可迭代对象的开头包含更多元素。

如果已知某些元素不会出现在输出中，转换过程可能会省略对它们调用 `toString`，并且可能在迭代一百个元素后停止。

### where

```dart
Iterable<E> where(bool test(E element))
```

创建一个新的惰性 [Iterable]，包含所有满足谓词 [test] 的元素。

匹配的元素在返回的可迭代对象中的顺序，与它们在 [iterator] 中的顺序相同。

此方法返回映射后元素的一个视图。只要返回的 [Iterable] 尚未被迭代，所提供的函数 [test] 就不会被调用。迭代不会缓存结果，因此多次迭代返回的 [Iterable]，可能会对同一个元素多次调用所提供的函数 [test]。

示例：

```dart
final numbers = <int>[1, 2, 3, 5, 6, 7];
var result = numbers.where((x) => x < 5); // (1, 2, 3)
result = numbers.where((x) => x > 5); // (6, 7)
result = numbers.where((x) => x.isEven); // (2, 6)
```

### whereType

```dart
Iterable<T> whereType()
```

创建一个新的惰性 [Iterable]，包含所有类型为 [T] 的元素。

匹配的元素在返回的可迭代对象中的顺序，与它们在 [iterator] 中的顺序相同。

此方法返回映射后元素的一个视图。迭代不会缓存结果，因此如果底层元素在多次迭代之间发生变化，多次迭代返回的 [Iterable] 可能会产生不同的结果。
