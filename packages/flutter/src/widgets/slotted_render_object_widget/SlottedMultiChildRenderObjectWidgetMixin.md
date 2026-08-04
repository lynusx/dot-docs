---
title: SlottedMultiChildRenderObjectWidgetMixin
slug: SlottedMultiChildRenderObjectWidgetMixin-mixin
---

A mixin version of [SlottedMultiChildRenderObjectWidget].

This mixin provides the same logic as extending [SlottedMultiChildRenderObjectWidget] directly.

It was deprecated to simplify the process of creating slotted widgets.

## 实例属性

### slots
no setter
Returns a list of all available slots.

The list of slots must be static and must never change for a given class implementing this mixin.

Typically, an [Enum] is used to identify the different slots. In that case this getter can be implemented by returning what the `values` getter of the enum used returns.

## 实例方法

### childForSlot

```dart
Widget? childForSlot(SlotType slot)
```

Returns the widget that is currently occupying the provided `slot`.

The [RenderObject] configured by this class will be configured to have the [RenderObject] produced by the returned [Widget] in the provided `slot`.

