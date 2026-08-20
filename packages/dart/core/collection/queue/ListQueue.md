---
title: ListQueue
slug: ListQueue-class
---

基于 List 实现的 [Queue]。

维护一个循环缓冲区来存放元素，缓冲区填满后会扩容为更大的缓冲区。这保证了查看（peek）和移除操作均为常数时间，添加操作为摊销意义上的常数时间。

此数据结构在用作队列或栈时都很高效。

示例：

```dart
final queue = ListQueue<int>();
```

要向队列添加对象，可使用 [add]、[addAll]、[addFirst] 或 [addLast]。

```dart continued
queue.add(5);
queue.addFirst(0);
queue.addLast(10);
queue.addAll([1, 2, 3]);
print(queue); // {0, 5, 10, 1, 2, 3}
```

要检查队列是否为空，可使用 [isEmpty] 或 [isNotEmpty]。要获取队列中条目的数量，可使用 [length]。

```dart continued
final isEmpty = queue.isEmpty; // false
final queueSize = queue.length; // 6
```

要获取队列的第一个或最后一个条目，可使用 [first] 或 [last]。

```dart continued
final first = queue.first; // 0
final last = queue.last; // 3
```

要通过索引获取条目的值，可使用 [elementAt]。

```dart continued
final itemAt = queue.elementAt(2); // 10
```

要将队列转换为列表，可调用 [toList]。

```dart continued
final numbers = queue.toList();
print(numbers); // [0, 5, 10, 1, 2, 3]
```

要从队列中移除条目，可调用 [remove]、[removeFirst] 或 [removeLast]。

```dart continued
queue.remove(10);
queue.removeFirst();
queue.removeLast();
print(queue); // {5, 1, 2}
```

要同时移除多个元素，可使用 [removeWhere]。

```dart continued
queue.removeWhere((element) => element == 1);
print(queue); // {5, 2}
```

要移除此队列中所有不满足某条件的元素，可使用 [retainWhere]。

```dart continued
queue.retainWhere((element) => element < 4);
print(queue); // {2}
```

要移除所有条目并清空该集合，可使用 [clear]。

```dart continued
queue.clear();
print(queue.isEmpty); // true
print(queue); // {}
```

## 构造函数

### new

```dart
ListQueue([int? initialCapacity])
```

创建一个空队列。

如果给定了 [initialCapacity]，会为队列预留至少能容纳该数量元素的空间。

### from

```dart
ListQueue.from(Iterable<dynamic> elements)
```

创建一个包含所有 [elements] 的 `ListQueue`。

这些元素会按照 `elements.iterator` 给出的顺序，以 [addLast] 的方式添加到队列中。

所有 [elements] 都应是 [E] 的实例。`elements` 这个可迭代对象本身可以是任意元素类型，因此该构造函数可用于对 `Queue` 进行向下转型，例如：

```dart
Queue<SuperType> superQueue = ...;
Queue<SubType> subQueue =
    ListQueue<SubType>.from(superQueue.whereType<SubType>());
```

示例：

```dart
final numbers = <num>[10, 20, 30];
final queue = ListQueue<int>.from(numbers);
print(queue); // {10, 20, 30}
```

### of

```dart
ListQueue.of(Iterable<E> elements)
```

根据 [elements] 创建一个 `ListQueue`。

这些元素会按照 `elements.iterator` 给出的顺序，以 [addLast] 的方式添加到队列中。示例：

```dart
final baseQueue = ListQueue.of([1.0, 2.0, 3.0]); // A ListQueue<double>
final numQueue = ListQueue<num>.of(baseQueue);
print(numQueue); // {1.0, 2.0, 3.0}
```

## 实例方法

### removeWhere

```dart
void removeWhere(bool test(E element))
```

移除所有与 [test] 匹配的元素。

此方法效率不高，因为它是通过反复移除单个元素来实现的，每次移除都可能耗费线性时间。

### retainWhere

```dart
void retainWhere(bool test(E element))
```

移除所有与 [test] 不匹配的元素。

此方法效率不高，因为它是通过反复移除单个元素来实现的，每次移除都可能耗费线性时间。
