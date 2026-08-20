---
title: collection
slug: collection-library
---

对 dart:core 中集合支持的补充类和工具。

要在代码中使用此库：

```dart
import 'dart:collection';
```

## Map

一种从唯一的键到其关联值的有限映射。它支持高效查找某个键（若存在）关联的值，也支持遍历映射中各个键和值。[Map] 接口有多种实现，包括：

- [HashMap] 是无序的，不保证遍历顺序。
- [LinkedHashMap] 按键的插入顺序遍历。
- [SplayTreeMap] 按排序后的顺序遍历键。
- [UnmodifiableMapView] 是一个包装器，是另一个 `Map` 的不可修改 [Map] 视图。

## Set

一种对象集合，其中每个对象只能出现一次。[Set] 接口有多种实现，包括：

- [HashSet] 不保证遍历时对象的顺序。
- [LinkedHashSet] 按对象的插入顺序遍历。
- [SplayTreeSet] 按排序后的顺序遍历对象。
- [UnmodifiableSetView] 是一个包装器，是另一个 `Set` 的不可修改 [Set] 视图。

## Queue

队列是一个元素序列，只能在两端进行添加或删除元素的操作。Dart 的队列是 _双端_ 队列，这意味着两端都可以被同等地访问，因此既可以实现栈行为，也可以实现队列行为。

- [Queue] 是队列的通用接口。
- [ListQueue] 是基于列表实现的队列，是 [Queue] 的默认实现。
- [DoubleLinkedQueue] 是基于双向链表实现的队列。

## List

一个可索引的对象序列。对象可以通过其在序列中的位置（索引）来访问。[List] 在其他编程语言中也称为"数组"。

- [UnmodifiableListView] 是一个包装器，是另一个 `List` 的不可修改 [List] 视图。

## LinkedList

[LinkedList] 是一种特殊的双向链表，其元素扩展自 [LinkedListEntry]。每个元素都知道自己在链表中的位置，以及自己所属的链表。
{@category Core}
