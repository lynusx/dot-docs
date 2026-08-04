---
title: LinkedList
slug: LinkedList-class
---

A specialized double-linked list of elements that extends [LinkedListEntry].

This is not a generic data structure. It only accepts elements that *extend* the [LinkedListEntry] class. See the [Queue] implementations for generic collections that allow constant time adding and removing at the ends.

This is not a [List] implementation. Despite its name, this class does not implement the [List] interface. It does not allow constant time lookup by index.

Because the elements themselves contain the links of this linked list, each element can be in only one list at a time. To add an element to another list, it must first be removed from its current list (if any). For the same reason, the [remove] and [contains] methods are based on *identity*, even if the [LinkedListEntry] chooses to override [Object.==].

In return, each element knows its own place in the linked list, as well as which list it is in. This allows constant time [LinkedListEntry.insertAfter], [LinkedListEntry.insertBefore] and [LinkedListEntry.unlink] operations when all you have is the element.

A `LinkedList` also allows constant time adding and removing at either end, and a constant time length getter.

Example:
```dart
final class EntryItem extends LinkedListEntry<EntryItem> {
  final int id;
  final String text;
  EntryItem(this.id, this.text);

  @override
  String toString() {
    return '$id : $text';
  }
}

void main() {
  final linkedList = LinkedList<EntryItem>();
  linkedList
      .addAll([EntryItem(1, 'A'), EntryItem(2, 'B'), EntryItem(3, 'C')]);
  print(linkedList.first); // 1 : A
  print(linkedList.last); // 3 : C

  // Add new item after first item.
  linkedList.first.insertAfter(EntryItem(15, 'E'));
  // Add new item before last item.
  linkedList.last.insertBefore(EntryItem(10, 'D'));
  // Iterate items.
  for (var entry in linkedList) {
    print(entry);
    // 1 : A
    // 15 : E
    // 2 : B
    // 10 : D
    // 3 : C
  }

  // Remove item using index from list.
  linkedList.elementAt(2).unlink();
  print(linkedList); // (1 : A, 15 : E, 10 : D, 3 : C)
  // Remove first item.
  linkedList.first.unlink();
  print(linkedList); // (15 : E, 10 : D, 3 : C)
  // Remove last item from list.
  linkedList.remove(linkedList.last);
  print(linkedList); // (15 : E, 10 : D)
  // Remove all items.
  linkedList.clear();
  print(linkedList.length); // 0
  print(linkedList.isEmpty); // true
}
```

## 构造函数

### new

```dart
LinkedList()
```

Constructs a new empty linked list.

## 实例方法

### add

```dart
void add(E entry)
```

Adds [entry] to the end of the linked list.

### addAll

```dart
void addAll(Iterable<E> entries)
```

Adds [entries] to the end of the linked list.

### addFirst

```dart
void addFirst(E entry)
```

Adds [entry] to the beginning of the linked list.

### clear

```dart
void clear()
```

Remove all elements from this linked list.

### contains

```dart
bool contains(Object? entry)
```

Whether [entry] is a [LinkedListEntry] belonging to this list.

The [entry] is considered as belonging to this list if its [LinkedListEntry.list] is this list.

### forEach

```dart
void forEach(void action(E entry))
```

Call [action] with each entry in this linked list.

It's an error if [action] modifies the linked list.

### remove

```dart
bool remove(E entry)
```

Removes [entry] from the linked list.

Returns false and does nothing if [entry] is not in this linked list.

This is equivalent to calling `entry.unlink()` if the entry is in this list.

