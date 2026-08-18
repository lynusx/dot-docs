---
title: List
slug: List-class
---

一个带长度的、可通过索引访问的对象集合。

此类的子类实现了不同种类的列表。最常见的列表种类有：

- **定长列表**

如果尝试使用会改变列表长度的操作，就会发生错误。

- **可增长列表**

完整实现了此类定义的 API。

由 `[]` 创建的默认可增长列表，会维护一个内部缓冲区，并在需要时增大该缓冲区。这保证了一系列 [add] 操作的每次执行都是均摊常数时间。直接设置长度所需时间可能与新长度成正比，并可能改变内部容量，导致随后的一次 add 操作需要立即扩大缓冲区容量。其他列表实现可能有不同的性能表现。

定长列表示例：

```dart
final fixedLengthList = List<int>.filled(5, 0); // 创建定长列表。
print(fixedLengthList); // [0, 0, 0, 0, 0]
fixedLengthList[0] = 87;
fixedLengthList.setAll(1, [1, 2, 3]);
print(fixedLengthList); // [87, 1, 2, 3, 0]
// 定长列表的长度不能改变或增大
fixedLengthList.length = 0;  // 抛出异常
fixedLengthList.add(499);    // 抛出异常
```

可增长列表示例：

```dart
final growableList = <String>['A', 'B']; // 创建可增长列表。
```

要向可增长列表添加数据，可使用 [operator[]=]、[add] 或 [addAll]。

```
growableList[0] = 'G';
print(growableList); // [G, B]
growableList.add('X');
growableList.addAll({'C', 'B'});
print(growableList); // [G, B, X, C, B]
```

要检查某元素是否在列表中及其位置，可使用 [indexOf] 或 [lastIndexOf]。

```
final indexA = growableList.indexOf('A'); // -1 (not in the list)
final firstIndexB = growableList.indexOf('B'); // 1
final lastIndexB = growableList.lastIndexOf('B'); // 4
```

要从可增长列表中移除元素，可使用 [remove]、[removeAt]、[removeLast]、[removeRange] 或 [removeWhere]。

```
growableList.remove('C');
growableList.removeLast();
print(growableList); // [G, B, X]
```

要在列表某个位置插入元素，可使用 [insert] 或 [insertAll]。

```
growableList.insert(1, 'New');
print(growableList); // [G, New, B, X]
```

要替换列表中一段范围内的元素，可使用 [fillRange]、[replaceRange] 或 [setRange]。

```
growableList.replaceRange(0, 2, ['AB', 'A']);
print(growableList); // [AB, A, B, X]
growableList.fillRange(2, 4, 'F');
print(growableList); // [AB, A, F, F]
```

要对列表中的元素排序，可使用 [sort]。

```
growableList.sort((a, b) => a.compareTo(b));
print(growableList); // [A, AB, F, F]
```

要将此列表中的元素随机打乱，可使用 [shuffle]。

```
growableList.shuffle();
print(growableList); // e.g. [AB, F, A, F]
```

要找到满足某个谓词的第一个元素，或在没有元素满足时给出一个默认值，可使用 [firstWhere]。

```
bool isVowel(String char) => char.length == 1 && "AEIOU".contains(char);
final firstVowel = growableList.firstWhere(isVowel, orElse: () => ''); // ''
```

还有类似的 [lastWhere] 和 [singleWhere] 方法。

列表是一种 [Iterable]，支持它的所有方法，包括 [where]、[map]、[whereType] 和 [toList]。

列表是 [Iterable]。迭代按索引顺序遍历各个值。改变值本身不会影响迭代，但在迭代步骤之间改变有效索引范围——也就是改变列表的长度——会导致 [ConcurrentModificationError]。这意味着只有可增长列表才会抛出 ConcurrentModificationError。如果长度临时发生变化，并在继续迭代之前恢复，迭代器可能不会检测到这一变化。

通常不允许在对列表执行某项操作（例如调用 [forEach] 或 [sort]）的过程中修改该列表的长度（添加或移除元素）。在迭代过程中改变列表的长度——无论是直接迭代该列表，还是迭代一个以该列表为后盾的 [Iterable]——都会破坏迭代。

## 构造函数

### empty

```dart
List.empty({bool growable = false})
```

创建一个新的空列表。

如果 [growable] 为 `false`（默认值），该列表是一个长度为零的定长列表。如果 [growable] 为 `true`，该列表是可增长的，等价于 `<E>[]`。

```dart
final growableList = List.empty(growable: true); // []
growableList.add(1); // [1]

final fixedLengthList = List.empty(growable: false);
fixedLengthList.add(1); // 错误
```

### filled

```dart
List.filled(int length, E fill, {bool growable = false})
```

创建一个具有给定长度的列表，每个位置都填充 [fill]。

[length] 必须是非负整数。

示例：

```dart
final zeroList = List<int>.filled(3, 0, growable: true); // [0, 0, 0]
```

如果 [growable] 为 false（默认值），创建的列表是定长的；如果 [growable] 为 true，则是可增长的。如果该列表是可增长的，增大其 [length] 时 _不会_ 用 [fill] 初始化新的条目。列表创建并填充完成后，与使用 `[]` 或其他 [List] 构造函数创建的其他任何可增长或定长列表没有区别。

创建的列表中，所有元素共享同一个 [fill] 值。

```dart
final shared = List.filled(3, []);
shared[0].add(499);
print(shared);  // [[499], [499], [499]]
```

可以使用 [List.generate] 创建一个定长列表，且每个位置都是一个新对象。

```dart
final unique = List.generate(3, (_) => []);
unique[0].add(499);
print(unique); // [[499], [], []]
```

### from

```dart
List.from(Iterable<Object?> elements, {bool growable = true})
```

创建一个包含所有 [elements] 的列表。

[elements] 的 [Iterator] 提供了元素的顺序。

所有 [elements] 都应是 [E] 的实例。

示例：

```dart
final numbers = <num>[1, 2, 3];
final listFrom = List<int>.from(numbers);
print(listFrom); // [1, 2, 3]
```

`elements` 这个可迭代对象本身可以是任意元素类型，因此此构造函数可用于对 `List` 进行向下转型，例如：

```dart import:convert
const jsonArray = '''
  [{"text": "foo", "value": 1, "status": true},
   {"text": "bar", "value": 2, "status": false}]
''';
final List<dynamic> dynamicList = jsonDecode(jsonArray);
final List<Map<String, dynamic>> fooData =
    List.from(dynamicList.where((x) => x is Map && x['text'] == 'foo'));
print(fooData); // [{text: foo, value: 1, status: true}]
```

当 [growable] 为 true 时，此构造函数会创建可增长列表；否则返回定长列表。

### generate

```dart
List.generate(int length, E generator(int index), {bool growable = true})
```

生成一个由若干值组成的列表。

创建一个具有 [length] 个位置的列表，并按递增顺序，对范围 `0` .. `length - 1` 内的每个索引调用 [generator]，用生成的值填充各位置。

```dart
final growableList =
    List<int>.generate(3, (int index) => index * index, growable: true);
print(growableList); // [0, 1, 4]

final fixedLengthList =
    List<int>.generate(3, (int index) => index * index, growable: false);
print(fixedLengthList); // [0, 1, 4]
```

如果 [growable] 被设置为 false，创建的列表是定长的。

[length] 必须为非负数。

### of

```dart
List.of(Iterable<E> elements, {bool growable = true})
```

根据 [elements] 创建一个列表。

[elements] 的 [Iterator] 提供了元素的顺序。

当 [growable] 为 true 时，此构造函数会创建可增长列表；否则返回定长列表。

```dart
final numbers = <int>[1, 2, 3];
final listOf = List<num>.of(numbers);
print(listOf); // [1, 2, 3]
```

### unmodifiable

```dart
List.unmodifiable(Iterable elements)
```

创建一个包含所有 [elements] 的不可修改列表。

[elements] 的 [Iterator] 提供了元素的顺序。

不可修改列表不能改变其长度或元素。如果各元素本身是不可变的，那么得到的列表也是不可变的。

```dart
final numbers = <int>[1, 2, 3];
final unmodifiableList = List.unmodifiable(numbers); // [1, 2, 3]
unmodifiableList[1] = 87; // 抛出异常。
```

### unmodifiableOf

```dart
List.unmodifiableOf(Iterable<E> elements)
```

创建一个包含所有 [elements] 的不可修改列表。

[elements] 的 [Iterator] 提供了元素的顺序。

不可修改列表不能改变其长度或元素。如果各元素本身是不可变的，那么得到的列表也是不可变的。

```dart
final numbers = <int>[1, 2, 3];
final unmodifiableList = List.unmodifiable(numbers); // [1, 2, 3]
unmodifiableList[1] = 87; // 抛出异常。
```

## 静态方法

### castFrom

```dart
List<T> castFrom(List<S> source)
```

将 [source] 适配为一个 `List<T>`。

任何时候，如果该列表要产出的元素不是 [T]，该元素访问就会抛出异常。

任何时候，如果尝试向适配后的列表中存入一个 [T] 值，除非该值同时也是 [S] 的实例，否则该存储操作就会抛出异常。

如果 [source] 中所有被访问的元素实际上都是 [T] 的实例，并且存入返回列表的所有元素实际上都是 [S] 的实例，那么返回的列表就可以当作 `List<T>` 使用。

接受 `Object?` 作为参数的方法（如 [contains] 和 [remove]），会将该参数不做任何检查地直接传给此列表的方法。

### copyRange

```dart
void copyRange(
  List<T> target,
  int at,
  List<T> source, [
  int? start,
  int? end,
])
```

将一个列表中的一段范围复制到另一个列表中。

这是一个实用函数，可用于实现 [setRange] 之类的方法。

从 [start] 到 [end] 的范围必须是 [source] 的一个有效范围，并且从位置 [at] 开始必须有足够的空间容纳 `end - start` 个元素。如果省略 [start]，默认为零。如果省略 [end]，默认为 [source].length。

如果 [source] 和 [target] 是同一个列表，且源范围与目标范围有重叠，会妥善处理这种重叠，使目标范围最终包含源范围原本的内容。否则，元素复制的顺序不作保证。

### writeIterable

```dart
void writeIterable(List<T> target, int at, Iterable<T> source)
```

将一个可迭代对象的元素写入列表。

这是一个实用函数，可用于实现 [setAll] 之类的方法。

[source] 的元素从位置 [at] 开始写入 [target]。写完 [target] 的最后一个位置后，[source] 中不能再有更多元素。

如果 source 是一个列表，[copyRange] 函数可能会更高效。

## 实例属性

### first

列表的第一个元素。

访问列表的第一个元素时，该列表必须非空。

与 [Iterable] 不同，列表的第一个元素是可以修改的。无论是获取还是设置该值，`list.first` 都等价于 `list[0]`。

```dart
final numbers = <int>[1, 2, 3];
print(numbers.first); // 1
numbers.first = 10;
print(numbers.first); // 10
numbers.clear();
numbers.first; // 抛出异常。
```

### last

列表的最后一个元素。

访问列表的最后一个元素时，该列表必须非空。

与 [Iterable] 不同，列表的最后一个元素是可以修改的。无论是获取还是设置该值，`list.last` 都等价于 `theList[theList.length - 1]`。

```dart
final numbers = <int>[1, 2, 3];
print(numbers.last); // 3
numbers.last = 10;
print(numbers.last); // 10
numbers.clear();
numbers.last; // 抛出异常。
```

### length

no setter
此列表中对象的个数。

对列表而言，有效索引范围是 `0` 到 `length - 1`。

```dart
final numbers = <int>[1, 2, 3];
print(numbers.length); // 3
```

### length

设置 `length` 会改变列表中元素的个数。

该列表必须是可增长的。如果 [newLength] 大于当前长度，新增的条目会被初始化为 `null`；因此如果元素类型 [E] 是非空的，[newLength] 就不能大于当前长度。

```dart
final maybeNumbers = <int?>[1, null, 3];
maybeNumbers.length = 5;
print(maybeNumbers); // [1, null, 3, null, null]
maybeNumbers.length = 2;
print(maybeNumbers); // [1, null]

final numbers = <int>[1, 2, 3];
numbers.length = 1;
print(numbers); // [1]
numbers.length = 5; // 抛出异常，不能添加 `null`。
```

### reversed

no setter
此列表中各对象按逆序排列组成的 [Iterable]。

```dart
final numbers = <String>['two', 'three', 'four'];
final reverseOrder = numbers.reversed;
print(reverseOrder.toList()); // [four, three, two]
```

## 实例方法

### add

```dart
void add(E value)
```

将 [value] 添加到此列表末尾，长度增加一。

该列表必须是可增长的。

```dart
final numbers = <int>[1, 2, 3];
numbers.add(4);
print(numbers); // [1, 2, 3, 4]
```

### addAll

```dart
void addAll(Iterable<E> iterable)
```

将 [iterable] 的所有对象追加到此列表末尾。

将该列表的长度增加 [iterable] 中的对象个数。该列表必须是可增长的。

```dart
final numbers = <int>[1, 2, 3];
numbers.addAll([4, 5, 6]);
print(numbers); // [1, 2, 3, 4, 5, 6]
```

### asMap

```dart
Map<int, E> asMap()
```

此列表的一个不可修改的 [Map] 视图。

该映射以此列表的索引为键，以对应的对象为值。`Map.keys` 这个 [Iterable] 按数值顺序迭代此列表的索引。

```dart
var words = <String>['fee', 'fi', 'fo', 'fum'];
var map = words.asMap();  // {0: fee, 1: fi, 2: fo, 3: fum}
map.keys.toList(); // [0, 1, 2, 3]
```

### cast

```dart
List<R> cast()
```

返回此列表作为 [R] 实例列表的一个视图。

如果此列表只包含 [R] 的实例，所有读取操作都能正确工作。如果任何操作尝试读取一个不是 [R] 实例的元素，该访问就会抛出异常。

添加到列表的元素（例如通过 [add] 或 [addAll]）必须是 [R] 的实例，才能作为添加函数的有效参数；同时它们也必须是 [E] 的实例，才能被此列表接受。

接受 `Object?` 作为参数的方法（如 [contains] 和 [remove]），会将该参数不做任何检查地直接传给此列表的方法。这意味着即使看起来不应该有任何效果，`listOfStrings.cast<int>().remove("a")` 也能成功执行。

通常实现为 `List.castFrom<E, R>(this)`。

### clear

```dart
void clear()
```

移除此列表中的所有对象；该列表的长度变为零。

该列表必须是可增长的。

```dart
final numbers = <int>[1, 2, 3];
numbers.clear();
print(numbers.length); // 0
print(numbers); // []
```

### fillRange

```dart
void fillRange(int start, int end, [E? fillValue])
```

用 [fillValue] 覆盖一段范围内的元素。

将所有大于等于 [start] 且小于 [end] 的位置设置为 [fillValue]。

由 [start] 和 [end] 给出的范围必须有效。如果 0 ≤ `start` ≤ `end` ≤ [length]，从 [start] 到 [end] 的范围就是有效的。空范围（`end == start`）也是有效的。

如果元素类型不可为空，则必须提供 [fillValue]，且不能为 `null`。

示例：

```dart
final words = List.filled(5, 'old');
print(words); // [old, old, old, old, old]
words.fillRange(1, 3, 'new');
print(words); // [old, new, new, old, old]
```

### getRange

```dart
Iterable<E> getRange(int start, int end)
```

创建一个遍历一段范围内元素的 [Iterable]。

返回的可迭代对象遍历此列表中位置大于等于 [start] 且小于 [end] 的元素。

调用时给出的范围 [start] 和 [end] 必须有效。如果 0 ≤ `start` ≤ `end` ≤ [length]，从 [start] 到 [end] 的范围就是有效的。空范围（`end == start`）也是有效的。

返回的 [Iterable] 的行为类似 `skip(start).take(end - start)`。也就是说，如果此列表大小发生变化，它 _不会_ 出错，只是如果提前到达列表末尾（即 `end`，甚至 `start`，超过了 [length]），就会提前结束。

```dart
final colors = <String>['red', 'green', 'blue', 'orange', 'pink'];
final firstRange = colors.getRange(0, 3);
print(firstRange.join(', ')); // red, green, blue

final secondRange = colors.getRange(2, 5);
print(secondRange.join(', ')); // blue, orange, pink
```

### indexOf

```dart
int indexOf(E element, [int start = 0])
```

[element] 在此列表中的第一个索引。

从索引 [start] 开始搜索到列表末尾。一旦遇到满足 `o == element` 的对象 `o`，就返回该 `o` 的索引。

```dart
final notes = <String>['do', 're', 'mi', 're'];
print(notes.indexOf('re')); // 1

final indexWithStart = notes.indexOf('re', 2); // 3
```

如果找不到 [element]，返回 -1。

```dart
final notes = <String>['do', 're', 'mi', 're'];
final index = notes.indexOf('fa'); // -1
```

### indexWhere

```dart
int indexWhere(bool test(E element), [int start = 0])
```

列表中满足所提供的 [test] 的第一个索引。

从索引 [start] 开始搜索到列表末尾。一旦遇到满足 `test(o)` 为 true 的对象 `o`，就返回该 `o` 的索引。

```dart
final notes = <String>['do', 're', 'mi', 're'];
final first = notes.indexWhere((note) => note.startsWith('r')); // 1
final second = notes.indexWhere((note) => note.startsWith('r'), 2); // 3
```

如果找不到 [element]，返回 -1。

```dart
final notes = <String>['do', 're', 'mi', 're'];
final index = notes.indexWhere((note) => note.startsWith('k')); // -1
```

### insert

```dart
void insert(int index, E element)
```

在此列表的位置 [index] 处插入 [element]。

这会使列表长度增加一，并将该索引处及之后的所有对象向列表末尾方向移动。

该列表必须是可增长的。[index] 值必须是非负数，且不能大于 [length]。

```dart
final numbers = <int>[1, 2, 3, 4];
const index = 2;
numbers.insert(index, 10);
print(numbers); // [1, 2, 10, 3, 4]
```

### insertAll

```dart
void insertAll(int index, Iterable<E> iterable)
```

在此列表的位置 [index] 处插入 [iterable] 的所有对象。

这会使列表长度增加 [iterable] 的长度，并将该位置之后的所有对象向列表末尾方向移动。

该列表必须是可增长的。[index] 值必须是非负数，且不能大于 [length]。

```dart
final numbers = <int>[1, 2, 3, 4];
final insertItems = [10, 11];
numbers.insertAll(2, insertItems);
print(numbers); // [1, 2, 10, 11, 3, 4]
```

### lastIndexOf

```dart
int lastIndexOf(E element, [int? start])
```

[element] 在此列表中的最后一个索引。

从索引 [start] 开始向后搜索到 0。

一旦遇到满足 `o == element` 的对象 `o`，就返回该 `o` 的索引。

```dart
final notes = <String>['do', 're', 'mi', 're'];
const startIndex = 2;
final index = notes.lastIndexOf('re', startIndex); // 1
```

如果未提供 [start]，此方法会从列表末尾开始搜索。

```dart
final notes = <String>['do', 're', 'mi', 're'];
final index = notes.lastIndexOf('re'); // 3
```

如果找不到 [element]，返回 -1。

```dart
final notes = <String>['do', 're', 'mi', 're'];
final index = notes.lastIndexOf('fa'); // -1
```

### lastIndexWhere

```dart
int lastIndexWhere(bool test(E element), [int? start])
```

列表中满足所提供的 [test] 的最后一个索引。

从索引 [start] 开始搜索到 0。一旦遇到满足 `test(o)` 为 true 的对象 `o`，就返回该 `o` 的索引。如果省略 [start]，默认为该列表的 [length]。

```dart
final notes = <String>['do', 're', 'mi', 're'];
final first = notes.lastIndexWhere((note) => note.startsWith('r')); // 3
final second = notes.lastIndexWhere((note) => note.startsWith('r'),
    2); // 1
```

如果找不到 [element]，返回 -1。

```dart
final notes = <String>['do', 're', 'mi', 're'];
final index = notes.lastIndexWhere((note) => note.startsWith('k'));
print(index); // -1
```

### remove

```dart
bool remove(Object? value)
```

从此列表中移除第一次出现的 [value]。

如果 [value] 曾在列表中，返回 true，否则返回 false。该列表必须是可增长的。

```dart
final parts = <String>['head', 'shoulders', 'knees', 'toes'];
final retVal = parts.remove('head'); // true
print(parts); // [shoulders, knees, toes]
```

如果 [value] 原本不在列表中，此方法不产生任何效果。

```dart
final parts = <String>['shoulders', 'knees', 'toes'];
// 注意："head" 已被移除过一次。
final retVal = parts.remove('head'); // false
print(parts); // [shoulders, knees, toes]
```

### removeAt

```dart
E removeAt(int index)
```

从此列表中移除位置 [index] 处的对象。

此方法会使 `this` 的长度减一，并将之后的所有对象都向前移动一个位置。

返回被移除的值。

[index] 必须在 `0 ≤ index < length` 范围内。该列表必须是可增长的。

```dart
final parts = <String>['head', 'shoulder', 'knees', 'toes'];
final retVal = parts.removeAt(2); // knees
print(parts); // [head, shoulder, toes]
```

### removeLast

```dart
E removeLast()
```

移除并返回此列表中最后一个对象。

该列表必须是可增长的且非空。

```dart
final parts = <String>['head', 'shoulder', 'knees', 'toes'];
final retVal = parts.removeLast(); // toes
print(parts); // [head, shoulder, knees]
```

### removeRange

```dart
void removeRange(int start, int end)
```

从列表中移除一段范围内的元素。

移除列表中位置大于等于 [start] 且小于 [end] 的元素。这会使列表长度减少 `end - start`。

由 [start] 和 [end] 给出的范围必须有效。如果 0 ≤ `start` ≤ `end` ≤ [length]，从 [start] 到 [end] 的范围就是有效的。空范围（`end == start`）也是有效的。

该列表必须是可增长的。

```dart
final numbers = <int>[1, 2, 3, 4, 5];
numbers.removeRange(1, 4);
print(numbers); // [1, 5]
```

### removeWhere

```dart
void removeWhere(bool test(E element))
```

从此列表中移除所有满足 [test] 的对象。

如果 `test(o)` 为 true，则对象 `o` 满足 [test]。

```dart
final numbers = <String>['one', 'two', 'three', 'four'];
numbers.removeWhere((item) => item.length == 3);
print(numbers); // [three, four]
```

该列表必须是可增长的。

### replaceRange

```dart
void replaceRange(int start, int end, Iterable<E> replacements)
```

用 [replacements] 的元素替换一段范围内的元素。

先移除从 [start] 到 [end] 范围内的对象，然后在 [start] 处插入 [replacements] 的元素。

```dart
final numbers = <int>[1, 2, 3, 4, 5];
final replacements = [6, 7];
numbers.replaceRange(1, 4, replacements);
print(numbers); // [1, 6, 7, 5]
```

由 [start] 和 [end] 给出的范围必须有效。如果 0 ≤ `start` ≤ `end` ≤ [length]，从 [start] 到 [end] 的范围就是有效的。空范围（`end == start`）也是有效的。

操作 `list.replaceRange(start, end, replacements)` 大致等价于：

```dart
final numbers = <int>[1, 2, 3, 4, 5];
numbers.removeRange(1, 4);
final replacements = [6, 7];
numbers.insertAll(1, replacements);
print(numbers); // [1, 6, 7, 5]
```

但可能更高效。

该列表必须是可增长的。此方法不适用于定长列表，即使 [replacements] 与被替换范围的元素个数相同也不行。在那种情况下应改用 [setRange]。

### retainWhere

```dart
void retainWhere(bool test(E element))
```

从此列表中移除所有不满足 [test] 的对象。

如果 `test(o)` 为 true，则对象 `o` 满足 [test]。

```dart
final numbers = <String>['one', 'two', 'three', 'four'];
numbers.retainWhere((item) => item.length == 3);
print(numbers); // [one, two]
```

该列表必须是可增长的。

### setAll

```dart
void setAll(int index, Iterable<E> iterable)
```

用 [iterable] 的对象覆盖元素。

[iterable] 的元素从位置 [index] 开始写入此列表。此操作不会增大列表的长度。

[index] 必须是非负数，且不能大于 [length]。

[iterable] 的元素个数不能超过从 [index] 到 [length] 所能容纳的数量。

如果 `iterable` 依赖于此列表，其值可能在 `setAll` 操作 _过程中_ 发生变化。

```dart
final list = <String>['a', 'b', 'c', 'd'];
list.setAll(1, ['bee', 'sea']);
print(list); // [a, bee, sea, d]
```

### setRange

```dart
void setRange(
  int start,
  int end,
  Iterable<E> iterable, [
  int skipCount = 0,
])
```

将 [iterable] 的部分元素写入此列表的一段范围。

先跳过 [iterable] 的前 [skipCount] 个对象，然后将其余对象复制到此列表从 [start]（含）到 [end]（不含）的范围中。

```dart
final list1 = <int>[1, 2, 3, 4];
final list2 = <int>[5, 6, 7, 8, 9];
// 将 list2 的第 4 项和第 5 项复制为 list1 的第 2 项和第 3 项。
const skipCount = 3;
list1.setRange(1, 3, list2, skipCount);
print(list1); // [1, 8, 9, 4]
```

由 [start] 和 [end] 给出的范围必须有效。如果 0 ≤ `start` ≤ `end` ≤ [length]，从 [start] 到 [end] 的范围就是有效的。空范围（`end == start`）也是有效的。

跳过 [skipCount] 个对象之后，[iterable] 必须还有足够的对象来填满从 `start` 到 `end` 的范围。

如果 `iterable` 就是此列表本身，该操作会正确地将原本位于 `skipCount` 到 `skipCount + (end - start)` 范围内的元素复制到 `start` 到 `end` 的范围内，即使这两个范围有重叠也是如此。

如果 `iterable` 以其他方式依赖于此列表，则不作任何保证。

### shuffle

```dart
void shuffle([Random? random])
```

随机打乱此列表中元素的顺序。

```dart
final numbers = <int>[1, 2, 3, 4, 5];
numbers.shuffle();
print(numbers); // [1, 3, 4, 5, 2] 或其他某种随机结果。
```

### sort

```dart
void sort([int compare(E a, E b)?])
```

按 [compare] 函数指定的顺序对此列表排序。

[compare] 函数必须表现得像一个 [Comparator]。

```dart
final numbers = <String>['two', 'three', 'four'];
// 按从短到长排序。
numbers.sort((a, b) => a.length.compareTo(b.length));
print(numbers); // [two, four, three]
```

如果省略 [compare]，默认的 [List] 实现会使用 [Comparable.compare]。

```dart
final numbers = <int>[13, 2, -11, 0];
numbers.sort();
print(numbers); // [-11, 0, 2, 13]
```

在这种情况下，列表中的元素彼此之间必须是 [Comparable] 的。

[Comparator] 可能会把两个不同的对象比较为相等（返回零）。排序函数不保证是稳定的，因此比较为相等的不同对象，在结果中可能以任意顺序出现：

```dart
final numbers = <String>['one', 'two', 'three', 'four'];
numbers.sort((a, b) => a.length.compareTo(b.length));
print(numbers); // [one, two, four, three] 或 [two, one, four, three]
```

### sublist

```dart
List<E> sublist(int start, [int? end])
```

返回一个包含 [start] 到 [end] 之间元素的新列表。

新列表是一个 `List<E>`，包含此列表中位置大于等于 [start] 且小于 [end] 的元素，顺序与它们在此列表中出现的顺序相同。

```dart
final colors = <String>['red', 'green', 'blue', 'orange', 'pink'];
print(colors.sublist(1, 3)); // [green, blue]
```

如果省略 [end]，默认为此列表的 [length]。

```dart
final colors = <String>['red', 'green', 'blue', 'orange', 'pink'];
print(colors.sublist(3)); // [orange, pink]
```

`start` 和 `end` 位置必须满足 0 ≤ `start` ≤ `end` ≤ [length] 的关系。如果 `end` 等于 `start`，返回的列表就是空的。

## 操作符

### +

```dart
List<E> operator +(List<E> other)
```

返回此列表与 [other] 的连接结果。

返回一个新列表，其中先包含此列表的元素，然后是 [other] 的元素。

默认行为是返回一个普通的可增长列表。某些列表类型可能会选择返回与自身相同类型的列表（参见 [Uint8List.+]）。

### ==

```dart
bool operator ==(Object other)
```

此列表是否与 [other] 相等。

默认情况下，列表只与其自身相等。即使 [other] 也是一个列表，相等性比较也不会比较这两个列表的元素。

### []

```dart
E operator [](int index)
```

列表中给定 [index] 处的对象。

[index] 必须是此列表的一个有效索引，即 `index` 必须是非负数，且小于 [length]。

### []=

```dart
void operator []=(int index, E value)
```

将列表中给定 [index] 处的值设置为 [value]。

[index] 必须是此列表的一个有效索引，即 `index` 必须是非负数，且小于 [length]。
