---
title: SlottedContainerRenderObjectMixin
slug: SlottedContainerRenderObjectMixin-mixin
---

Mixin for a [RenderObject] configured by a [SlottedMultiChildRenderObjectWidget].

The [RenderObject] child currently occupying a given slot can be obtained by calling [childForSlot].

Implementers may consider overriding [children] to return the children of this render object in a consistent order (e.g. hit test order).

The type parameter `SlotType` is the type for the slots to be used by this [RenderObject] and the [SlottedMultiChildRenderObjectWidget] it was configured by. In the typical case, `SlotType` is an [Enum] type.

The type parameter `ChildType` is the type of [RenderObject] used for the children (e.g. [RenderBox] or [RenderSliver]). In the typical case, `ChildType` is [RenderBox]. This mixin does not support having different kinds of children for different slots.

See [SlottedMultiChildRenderObjectWidget] for example code showcasing how this mixin is used in combination with [SlottedMultiChildRenderObjectWidget].

See also:

- [ContainerRenderObjectMixin], which organizes its children in a single list.

## 实例属性

### children
no setter
Returns an [Iterable] of all non-null children.

This getter is used by the default implementation of [attach], [detach], [redepthChildren], [visitChildren], and [debugDescribeChildren] to iterate over the children of this [RenderObject]. The base implementation makes no guarantee about the order in which the children are returned. Subclasses for which the child order is important should override this getter and return the children in the desired order.

## 实例方法

### childForSlot

```dart
ChildType? childForSlot(SlotType slot)
```

Returns the [RenderObject] child that is currently occupying the provided `slot`.

Returns null if no [RenderObject] is configured for the given slot.

### debugNameForSlot

```dart
String debugNameForSlot(SlotType slot)
```

Returns the debug name for a given `slot`.

This method is called by [debugDescribeChildren] for each slot that is currently occupied by a child to obtain a name for that slot for debug outputs.

The default implementation calls [EnumName.name] on `slot` if it is an [Enum] value and `toString` if it is not.

