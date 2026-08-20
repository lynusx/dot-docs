---
title: LinkedListEntry
slug: LinkedListEntry-class
---

一个可以作为 [LinkedList] 中元素的对象。

`LinkedList` 的所有元素都必须继承此类。此类提供了在 `LinkedList` 中将各元素相互链接起来的内部链接，以及指向该元素当前所属链表本身的引用。

一个条目同一时间最多只能属于一个链表。当一个条目位于某个链表中时，[list] 属性会指向该链表，否则 `list` 属性为 `null`。

条目在创建时不属于任何链表。

## 实例属性

### list

无 setter
包含此元素的链表。

如果此条目当前不在任何链表中，则该值为 `null`。

### next

无 setter
此元素在其所属链表中的后继元素。

如果该链表中没有后继元素，或此条目当前不在任何链表中，则该值为 `null`。

### previous

无 setter
此元素在其所属链表中的前驱元素。

如果该链表中没有前驱元素，或此条目当前不在任何链表中，则该值为 `null`。

## 实例方法

### insertAfter

```dart
void insertAfter(E entry)
```

在此元素所属链表中，将一个元素插入到此元素之后。

调用此方法时，此条目必须已在某个链表中。[entry] 不得已在某个链表中。

### insertBefore

```dart
void insertBefore(E entry)
```

在此元素所属链表中，将一个元素插入到此元素之前。

调用此方法时，此条目必须已在某个链表中。[entry] 不得已在某个链表中。

### unlink

```dart
void unlink()
```

将该元素从其所属链表中移除链接。

调用此方法时，该条目当前必须处于某个链表中。
