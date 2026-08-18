---
title: Queue
slug: Queue-class
---

A [Queue] is a collection that can be manipulated at both ends. One can iterate over the elements of a queue through [forEach] or with an [Iterator].

It is generally not allowed to modify the queue (add or remove entries) while an operation in the queue is being performed, for example during a call to [forEach]. Modifying the queue while it is being iterated will most likely break the iteration. This goes both for using the [iterator] directly, or for iterating an `Iterable` returned by a method like [map] or [where].

Example:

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

Creates a queue.

### from

```dart
Queue.from(Iterable elements)
```

Creates a queue containing all [elements].

The element order in the queue is as if the elements were added using [addLast] in the order provided by [elements].iterator.

All the [elements] should be instances of [E]. The `elements` iterable itself may have any element type, so this constructor can be used to down-cast a `Queue`, for example as:

```dart
Queue<SuperType> superQueue = ...;
Queue<SubType> subQueue =
    Queue<SubType>.from(superQueue.whereType<SubType>());
```

### of

```dart
Queue.of(Iterable<E> elements)
```

Creates a queue from [elements].

The element order in the queue is as if the elements were added using [addLast] in the order provided by [elements].iterator.

## 静态方法

### castFrom

```dart
Queue<T> castFrom(Queue<S> source)
```

Adapts [source] to be a `Queue<T>`.

Any time the queue would produce an element that is not a [T], the element access will throw.

When a [T] value is stored into the adapted queue, the operation will throw unless the value is also an instance of [S].

If all accessed elements of [source] are actually instances of [T], and if all elements stored into the returned queue are actually instances of [S], then the returned queue can be used as a `Queue<T>`.

Methods which accept `Object?` as argument, like [contains] and [remove], will pass the argument directly to this queue's method without any checks.

## 实例方法

### add

```dart
void add(E value)
```

Adds [value] at the end of the queue.

### addAll

```dart
void addAll(Iterable<E> iterable)
```

Adds all elements of [iterable] at the end of the queue. The length of the queue is extended by the length of [iterable].

### addFirst

```dart
void addFirst(E value)
```

Adds [value] at the beginning of the queue.

### addLast

```dart
void addLast(E value)
```

Adds [value] at the end of the queue.

### cast

```dart
Queue<R> cast()
```

Provides a view of this queue as a queue of [R] instances, if necessary.

If this queue contains only instances of [R], all read operations will work correctly. If any operation tries to access an element that is not an instance of [R], the access will throw instead.

Elements added to the queue (e.g., by using [addFirst] or [addAll]) must be instances of [R] to be valid arguments to the adding function, and they must also be instances of [E] to be accepted by this queue as well.

Methods which accept `Object?` as argument, like [contains] and [remove], will pass the argument directly to the this queue's method without any checks. That means that you can do `queueOfStrings.cast<int>().remove("a")` successfully, even if it looks like it shouldn't have any effect.

### clear

```dart
void clear()
```

Removes all elements in the queue. The size of the queue becomes zero.

### remove

```dart
bool remove(Object? value)
```

Removes a single instance of [value] from the queue.

Returns `true` if a value was removed, or `false` if the queue contained no element equal to [value].

### removeFirst

```dart
E removeFirst()
```

Removes and returns the first element of this queue.

The queue must not be empty when this method is called.

### removeLast

```dart
E removeLast()
```

Removes and returns the last element of the queue.

The queue must not be empty when this method is called.

### removeWhere

```dart
void removeWhere(bool test(E element))
```

Removes all elements matched by [test] from the queue.

The `test` function must not throw or modify the queue.

### retainWhere

```dart
void retainWhere(bool test(E element))
```

Removes all elements not matched by [test] from the queue.

The `test` function must not throw or modify the queue.
