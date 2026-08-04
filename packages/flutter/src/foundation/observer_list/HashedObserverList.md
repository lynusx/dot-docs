---
title: HashedObserverList
slug: HashedObserverList-class
---

A list optimized for the observer pattern, but for larger numbers of observers.

For small numbers of observers (e.g. less than 10), use [ObserverList] instead.

The iteration semantics of the this class are slightly different from [ObserverList]. This class will only return an item once in the [iterator], no matter how many times it was added, although it does require that an item be removed as many times as it was added for it to stop appearing in the [iterator]. It will return them in the order the first instance of an item was originally added.

See also:

- [ObserverList] for a list that is fast for small numbers of observers.

## 实例方法

### add

```dart
void add(T item)
```

Adds an item to the end of this list.

This has constant time complexity.

### clear

```dart
void clear()
```

Removes all items from the [HashedObserverList].

### remove

```dart
bool remove(T item)
```

Removes an item from the list.

This operation has constant time complexity.

Returns whether the item was present in the list.

### toList

```dart
List<T> toList({bool growable = true})
```

override
Creates a List containing the elements of the [HashedObserverList].

Overrides the default implementation of [Iterable] to reduce number of allocations.

