---
title: IndexedSlot
slug: IndexedSlot-class
---

A value for [Element.slot] used for children of [MultiChildRenderObjectElement]s.

A slot for a [MultiChildRenderObjectElement] consists of an [index] identifying where the child occupying this slot is located in the [MultiChildRenderObjectElement]'s child list and an arbitrary [value] that can further define where the child occupying this slot fits in its parent's child list.

See also:

- [RenderObjectElement.updateChildren], which discusses why this class is used as slot values for the children of a [MultiChildRenderObjectElement].

## 构造函数

### new

```dart
const IndexedSlot(int index, T value)
```

Creates an [IndexedSlot] with the provided [index] and slot [value].

## 实例属性

### index
The index of this slot in the parent's child list.

### value
Information to define where the child occupying this slot fits in its parent's child list.

