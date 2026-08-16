---
title: IndexedSlot
slug: IndexedSlot-class
---

供 [MultiChildRenderObjectElement] 的子元素使用的 [Element.slot] 值。

[MultiChildRenderObjectElement] 的一个槽位（slot）由一个 [index] 和一个任意的 [value] 组成：[index] 标识占据此槽位的子元素在 [MultiChildRenderObjectElement] 子列表中的位置，[value] 则可以进一步定义占据此槽位的子元素在其父级子列表中的具体位置。

另请参阅：

- [RenderObjectElement.updateChildren]：讨论了为什么这个类被用作 [MultiChildRenderObjectElement] 子元素的槽位值。

## 构造函数

### new

```dart
const IndexedSlot(int index, T value)
```

使用给定的 [index] 和槽位 [value] 创建一个 [IndexedSlot]。

## 实例属性

### index

该槽位在父级子列表中的索引。

### value

用于定义占据此槽位的子元素在其父级子列表中位置的信息。
