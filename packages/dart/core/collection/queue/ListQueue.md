---
title: ListQueue
slug: ListQueue-class
---

List based [Queue].

Keeps a cyclic buffer of elements, and grows to a larger buffer when it fills up. This guarantees constant time peek and remove operations, and amortized constant time add operations.

The structure is efficient for any queue or stack usage.

Example:

```dart
final queue = ListQueue<int>();
```

To add objects to a queue, use [add], [addAll], [addFirst] or[addLast].

```dart continued
queue.add(5);
queue.addFirst(0);
queue.addLast(10);
queue.addAll([1, 2, 3]);
print(queue); // {0, 5, 10, 1, 2, 3}
```

To check if the queue is empty, use [isEmpty] or [isNotEmpty]. To find the number of queue entries, use [length].

```dart continued
final isEmpty = queue.isEmpty; // false
final queueSize = queue.length; // 6
```

To get first or last item from queue, use [first] or [last].

```dart continued
final first = queue.first; // 0
final last = queue.last; // 3
```

To get item value using index, use [elementAt].

```dart continued
final itemAt = queue.elementAt(2); // 10
```

To convert queue to list, call [toList].

```dart continued
final numbers = queue.toList();
print(numbers); // [0, 5, 10, 1, 2, 3]
```

To remove item from queue, call [remove], [removeFirst] or [removeLast].

```dart continued
queue.remove(10);
queue.removeFirst();
queue.removeLast();
print(queue); // {5, 1, 2}
```

To remove multiple elements at the same time, use [removeWhere].

```dart continued
queue.removeWhere((element) => element == 1);
print(queue); // {5, 2}
```

To remove all elements in this queue that do not meet a condition, use [retainWhere].

```dart continued
queue.retainWhere((element) => element < 4);
print(queue); // {2}
```

To remove all items and empty the set, use [clear].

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

Create an empty queue.

If [initialCapacity] is given, prepare the queue for at least that many elements.

### from

```dart
ListQueue.from(Iterable<dynamic> elements)
```

Create a `ListQueue` containing all [elements].

The elements are added to the queue, as by [addLast], in the order given by `elements.iterator`.

All the [elements] should be instances of [E]. The `elements` iterable itself may have any element type, so this constructor can be used to down-cast a `Queue`, for example as:

```dart
Queue<SuperType> superQueue = ...;
Queue<SubType> subQueue =
    ListQueue<SubType>.from(superQueue.whereType<SubType>());
```

Example:

```dart
final numbers = <num>[10, 20, 30];
final queue = ListQueue<int>.from(numbers);
print(queue); // {10, 20, 30}
```

### of

```dart
ListQueue.of(Iterable<E> elements)
```

Create a `ListQueue` from [elements].

The elements are added to the queue, as by [addLast], in the order given by `elements.iterator`. Example:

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

Remove all elements matched by [test].

This method is inefficient since it works by repeatedly removing single elements, each of which can take linear time.

### retainWhere

```dart
void retainWhere(bool test(E element))
```

Remove all elements not matched by [test].

This method is inefficient since it works by repeatedly removing single elements, each of which can take linear time.
