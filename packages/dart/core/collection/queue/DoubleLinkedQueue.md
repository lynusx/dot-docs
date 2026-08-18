---
title: DoubleLinkedQueue
slug: DoubleLinkedQueue-class
---

A [Queue] implementation based on a double-linked list.

Allows constant time add, remove-at-ends and peek operations.

## 构造函数

### from

```dart
DoubleLinkedQueue.from(Iterable<dynamic> elements)
```

Creates a double-linked queue containing all [elements].

The element order in the queue is as if the elements were added using [addLast] in the order provided by [elements].iterator.

All the [elements] should be instances of [E]. The [elements] iterable itself may have any element type, so this constructor can be used to down-cast a [Queue], for example as:

```dart
Queue<SuperType> superQueue = ...;
Queue<SubType> subQueue =
    DoubleLinkedQueue<SubType>.from(superQueue.whereType<SubType>());
```

### of

```dart
DoubleLinkedQueue.of(Iterable<E> elements)
```

Creates a double-linked queue from [elements].

The element order in the queue is as if the elements were added using [addLast] in the order provided by [elements].iterator.

## 实例方法

### firstEntry

```dart
DoubleLinkedQueueEntry<E>? firstEntry()
```

The entry object of the first element in the queue.

Each element of the queue has an associated [DoubleLinkedQueueEntry].

Returns the entry object corresponding to the first element of the queue, or `null` if the queue is empty.

The entry objects can also be accessed using [lastEntry], and they can be iterated using [DoubleLinkedQueueEntry.nextEntry] and [DoubleLinkedQueueEntry.previousEntry].

### forEachEntry

```dart
void forEachEntry(void action(DoubleLinkedQueueEntry<E> element))
```

Calls [action] for each entry object of this double-linked queue.

Each element of the queue has an associated [DoubleLinkedQueueEntry]. This method iterates the entry objects from first to last and calls [action] with each object in turn.

The entry objects can also be accessed using [firstEntry] and [lastEntry], and iterated using [DoubleLinkedQueueEntry.nextEntry()] and [DoubleLinkedQueueEntry.previousEntry()].

The [action] function can use methods on [DoubleLinkedQueueEntry] to remove the entry or it can insert elements before or after the entry. If the current entry is removed, iteration continues with the entry that was following the current entry when [action] was called. Any elements inserted after the current element before it is removed will not be visited by the iteration.

### lastEntry

```dart
DoubleLinkedQueueEntry<E>? lastEntry()
```

The entry object of the last element in the queue.

Each element of the queue has an associated [DoubleLinkedQueueEntry].

Returns the entry object corresponding to the last element of the queue, or `null` if the queue is empty.

The entry objects can also be accessed using [firstEntry], and they can be iterated using [DoubleLinkedQueueEntry.nextEntry] and [DoubleLinkedQueueEntry.previousEntry].
