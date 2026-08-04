---
title: ContainerParentDataMixin
slug: ContainerParentDataMixin-mixin
---

Parent data to support a doubly-linked list of children.

The children can be traversed using [nextSibling] or [previousSibling], which can be called on the parent data of the render objects obtained via [ContainerRenderObjectMixin.firstChild] or [ContainerRenderObjectMixin.lastChild].

## 实例属性

### nextSibling
The next sibling in the parent's child list.

### previousSibling
The previous sibling in the parent's child list.

## 实例方法

### detach

```dart
void detach()
```

override
Clear the sibling pointers.

