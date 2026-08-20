---
title: Queue
slug: Queue-class
---

[Queue] 是一种可以在两端进行操作的集合。可以通过 [forEach] 或使用 [Iterator] 来遍历队列的元素。

通常不允许在队列执行某项操作期间（例如调用 [forEach] 期间）修改该队列（添加或删除条目）。在迭代队列的同时修改它，很可能会破坏迭代过程。无论是直接使用 [iterator]，还是迭代由 [map] 或 [where] 等方法返回的 `Iterable`，都是如此。

示例：

```dart
final queue = Queue<int>(); // ListQueue() by default
print(queue.runtimeType); // ListQueue

// Adding items to queue
queue.addAll([1, 2, 3]);
queue.addFirst(0);
queue.addLast(10);
print(queue); // {0, 1, 2, 3, 10}

// Removing items from queue
queue.removeFirst();
queue.removeLast();
print(queue); // {1, 2, 3}
```

## 构造函数

### new

```dart
Queue()
```

创建一个队列。

### from

```dart
Queue.from(Iterable elements)
```

创建一个包含所有 [elements] 的队列。

队列中的元素顺序与按 [elements].iterator 提供的顺序、使用 [addLast] 添加这些元素时得到的顺序一致。

所有 [elements] 都应是 [E] 的实例。`elements` 这个可迭代对象本身可以是任意元素类型，因此该构造函数可用于对 `Queue` 进行向下转型，例如：

```dart
Queue<SuperType> superQueue = ...;
Queue<SubType> subQueue =
    Queue<SubType>.from(superQueue.whereType<SubType>());
```

### of

```dart
Queue.of(Iterable<E> elements)
```

根据 [elements] 创建一个队列。

队列中的元素顺序与按 [elements].iterator 提供的顺序、使用 [addLast] 添加这些元素时得到的顺序一致。

## 静态方法

### castFrom

```dart
Queue<T> castFrom(Queue<S> source)
```

将 [source] 适配为一个 `Queue<T>`。

每当该队列试图产出一个不是 [T] 的元素时，此次元素访问都会抛出异常。

当一个 [T] 类型的值被存入这个适配后的队列时，除非该值同时也是 [S] 的实例，否则此次操作会抛出异常。

如果 [source] 中被访问到的所有元素实际上都是 [T] 的实例，并且存入返回队列的所有元素实际上都是 [S] 的实例，那么返回的队列就可以当作 `Queue<T>` 使用。

接受 `Object?` 类型参数的方法（如 [contains] 和 [remove]）会将参数直接传给此队列对应的方法，不做任何检查。

## 实例方法

### add

```dart
void add(E value)
```

将 [value] 添加到队列末尾。

### addAll

```dart
void addAll(Iterable<E> iterable)
```

将 [iterable] 的所有元素添加到队列末尾。队列的长度会增加 [iterable] 的长度。

### addFirst

```dart
void addFirst(E value)
```

将 [value] 添加到队列开头。

### addLast

```dart
void addLast(E value)
```

将 [value] 添加到队列末尾。

### cast

```dart
Queue<R> cast()
```

如有需要，将此队列作为一个 [R] 实例的队列提供视图。

如果此队列只包含 [R] 的实例，所有读取操作都能正常工作。如果任何操作试图访问一个不是 [R] 实例的元素，该次访问会抛出异常。

添加到该队列的元素（例如通过 [addFirst] 或 [addAll]）必须是 [R] 的实例才是添加函数的有效参数，同时它们也必须是 [E] 的实例才能被此队列接受。

接受 `Object?` 类型参数的方法（如 [contains] 和 [remove]）会将参数直接传给此队列对应的方法，不做任何检查。这意味着即使看起来不应该产生任何效果，`queueOfStrings.cast<int>().remove("a")` 也能成功执行。

### clear

```dart
void clear()
```

移除队列中的所有元素。队列的大小变为零。

### remove

```dart
bool remove(Object? value)
```

从队列中移除单个 [value] 实例。

如果移除了某个值，返回 `true`；如果队列中没有与 [value] 相等的元素，返回 `false`。

### removeFirst

```dart
E removeFirst()
```

移除并返回此队列的第一个元素。

调用此方法时，队列不能为空。

### removeLast

```dart
E removeLast()
```

移除并返回队列的最后一个元素。

调用此方法时，队列不能为空。

### removeWhere

```dart
void removeWhere(bool test(E element))
```

从队列中移除所有与 [test] 匹配的元素。

`test` 函数不得抛出异常，也不得修改该队列。

### retainWhere

```dart
void retainWhere(bool test(E element))
```

从队列中移除所有与 [test] 不匹配的元素。

`test` 函数不得抛出异常，也不得修改该队列。
