---
title: ObserverList
slug: ObserverList-class
---

A list optimized for the observer pattern when there are small numbers of observers.

Consider using an [ObserverList] instead of a [List] when the number of [contains] calls dominates the number of [add] and [remove] calls.

This class will include in the [iterator] each added item in the order it was added, as many times as it was added.

If there will be a large number of observers, consider using [HashedObserverList] instead. It has slightly different iteration semantics, but serves a similar purpose, while being more efficient for large numbers of observers.

See also:

- [HashedObserverList] for a list that is optimized for larger numbers of observers.

## 实例方法

### add

```dart
void add(T item)
```

Adds an item to the end of this list.

This operation has constant time complexity.

### clear

```dart
void clear()
```

Removes all items from the [ObserverList].

### remove

```dart
bool remove(T item)
```

Removes an item from the list.

This is O(N) in the number of items in the list.

Returns whether the item was present in the list.

### toList

```dart
List<T> toList({bool growable = true})
```

override
Creates a List containing the elements of the [ObserverList].

Overrides the default implementation of the [Iterable] to reduce number of allocations.

