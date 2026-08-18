---
title: LinkedListEntry
slug: LinkedListEntry-class
---

An object that can be an element in a [LinkedList].

All elements of a `LinkedList` must extend this class. The class provides the internal links that link elements together in the `LinkedList`, and a reference to the linked list itself that an element is currently part of.

An entry can be in at most one linked list at a time. While an entry is in a linked list, the [list] property points to that linked list, and otherwise the `list` property is `null`.

When created, an entry is not in any linked list.

## 实例属性

### list

no setter
The linked list containing this element.

The value is `null` if this entry is not currently in any list.

### next

no setter
The successor of this element in its linked list.

The value is `null` if there is no successor in the linked list, or if this entry is not currently in any list.

### previous

no setter
The predecessor of this element in its linked list.

The value is `null` if there is no predecessor in the linked list, or if this entry is not currently in any list.

## 实例方法

### insertAfter

```dart
void insertAfter(E entry)
```

Insert an element after this element in this element's linked list.

This entry must be in a linked list when this method is called. The [entry] must not be in a linked list.

### insertBefore

```dart
void insertBefore(E entry)
```

Insert an element before this element in this element's linked list.

This entry must be in a linked list when this method is called. The [entry] must not be in a linked list.

### unlink

```dart
void unlink()
```

Unlink the element from its linked list.

The entry must currently be in a linked list when this method is called.
