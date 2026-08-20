---
title: DoubleLinkedQueue
slug: DoubleLinkedQueue-class
---

基于双向链表实现的 [Queue]。

支持以常数时间进行添加、两端移除和查看（peek）操作。

## 构造函数

### from

```dart
DoubleLinkedQueue.from(Iterable<dynamic> elements)
```

创建一个包含所有 [elements] 的双向链式队列。

队列中的元素顺序与按 [elements].iterator 提供的顺序、使用 [addLast] 添加这些元素时得到的顺序一致。

所有 [elements] 都应是 [E] 的实例。[elements] 这个可迭代对象本身可以是任意元素类型，因此该构造函数可用于对 [Queue] 进行向下转型，例如：

```dart
Queue<SuperType> superQueue = ...;
Queue<SubType> subQueue =
    DoubleLinkedQueue<SubType>.from(superQueue.whereType<SubType>());
```

### of

```dart
DoubleLinkedQueue.of(Iterable<E> elements)
```

根据 [elements] 创建一个双向链式队列。

队列中的元素顺序与按 [elements].iterator 提供的顺序、使用 [addLast] 添加这些元素时得到的顺序一致。

## 实例方法

### firstEntry

```dart
DoubleLinkedQueueEntry<E>? firstEntry()
```

队列中第一个元素的条目对象。

队列的每个元素都关联一个 [DoubleLinkedQueueEntry]。

返回对应队列第一个元素的条目对象；如果队列为空，则返回 `null`。

也可以使用 [lastEntry] 访问这些条目对象，并可通过 [DoubleLinkedQueueEntry.nextEntry] 和 [DoubleLinkedQueueEntry.previousEntry] 对其进行迭代。

### forEachEntry

```dart
void forEachEntry(void action(DoubleLinkedQueueEntry<E> element))
```

对此双向链式队列的每个条目对象调用 [action]。

队列的每个元素都关联一个 [DoubleLinkedQueueEntry]。此方法从头到尾迭代这些条目对象，并依次对每个对象调用 [action]。

也可以使用 [firstEntry] 和 [lastEntry] 访问这些条目对象，并可通过 [DoubleLinkedQueueEntry.nextEntry()] 和 [DoubleLinkedQueueEntry.previousEntry()] 对其进行迭代。

[action] 函数可以使用 [DoubleLinkedQueueEntry] 上的方法移除该条目，也可以在该条目前后插入元素。如果当前条目被移除，迭代会继续处理调用 [action] 时紧跟在当前条目之后的那个条目。在当前元素被移除之前插入到其后的任何元素都不会被此次迭代访问到。

### lastEntry

```dart
DoubleLinkedQueueEntry<E>? lastEntry()
```

队列中最后一个元素的条目对象。

队列的每个元素都关联一个 [DoubleLinkedQueueEntry]。

返回对应队列最后一个元素的条目对象；如果队列为空，则返回 `null`。

也可以使用 [firstEntry] 访问这些条目对象，并可通过 [DoubleLinkedQueueEntry.nextEntry] 和 [DoubleLinkedQueueEntry.previousEntry] 对其进行迭代。
