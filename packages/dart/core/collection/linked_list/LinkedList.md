---
title: LinkedList
slug: LinkedList-class
---

元素继承自 [LinkedListEntry] 的一种专用双向链表。

这不是一个通用数据结构。它只接受_继承_了 [LinkedListEntry] 类的元素。若需要支持在两端以常数时间添加和移除元素的通用集合，请参阅 [Queue] 的相关实现。

这不是一个 [List] 实现。尽管名称如此，此类并未实现 [List] 接口，不支持以常数时间按索引查找元素。

由于元素本身包含了此链表的链接信息，因此每个元素同一时间只能属于一个链表。要将某个元素添加到另一个链表，必须先将其从当前所属链表（如果有）中移除。出于同样的原因，即使 [LinkedListEntry] 选择重写了 [Object.==]，[remove] 和 [contains] 方法依然基于_身份_进行判断。

作为回报，每个元素都知道自己在链表中的位置，以及自己所属的链表。这使得只要持有该元素，就能以常数时间完成 [LinkedListEntry.insertAfter]、[LinkedListEntry.insertBefore] 和 [LinkedListEntry.unlink] 操作。

`LinkedList` 还支持在任意一端以常数时间添加和移除元素，并提供常数时间的 length 获取器。

示例：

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

构造一个新的空链表。

## 实例方法

### add

```dart
void add(E entry)
```

将 [entry] 添加到链表末尾。

### addAll

```dart
void addAll(Iterable<E> entries)
```

将 [entries] 添加到链表末尾。

### addFirst

```dart
void addFirst(E entry)
```

将 [entry] 添加到链表开头。

### clear

```dart
void clear()
```

从此链表中移除所有元素。

### contains

```dart
bool contains(Object? entry)
```

[entry] 是否为属于此链表的一个 [LinkedListEntry]。

如果 [entry] 的 [LinkedListEntry.list] 就是此链表，则认为该 [entry] 属于此链表。

### forEach

```dart
void forEach(void action(E entry))
```

对此链表中的每个条目调用 [action]。

如果 [action] 修改了该链表，则会发生错误。

### remove

```dart
bool remove(E entry)
```

从链表中移除 [entry]。

如果 [entry] 不在此链表中，返回 false 且不执行任何操作。

如果该条目在此链表中，这等价于调用 `entry.unlink()`。
