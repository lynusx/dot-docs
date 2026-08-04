---
title: MultiChildRenderObjectElement
slug: MultiChildRenderObjectElement-class
---

An [Element] that uses a [MultiChildRenderObjectWidget] as its configuration.

This element subclass can be used for [RenderObjectWidget]s whose [RenderObject]s use the [ContainerRenderObjectMixin] mixin with a parent data type that implements [ContainerParentDataMixin<RenderObject>]. Such widgets are expected to inherit from [MultiChildRenderObjectWidget].

See also:

- [IndexedSlot], which is used as [Element.slot]s for the children of a [MultiChildRenderObjectElement].
- [RenderObjectElement.updateChildren], which discusses why [IndexedSlot] is used for the slots of the children.

## 构造函数

### new

```dart
MultiChildRenderObjectElement(Widget widget)
```

Creates an element that uses the given widget as its configuration.

## 实例属性

### children
no setter
The current list of children of this element.

This list is filtered to hide elements that have been forgotten (using [forgetChild]).

