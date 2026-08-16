---
title: SlottedContainerRenderObjectMixin
slug: SlottedContainerRenderObjectMixin-mixin
---

用于配置由 [SlottedMultiChildRenderObjectWidget] 配置的 [RenderObject] 的 mixin。

可以通过调用 [childForSlot] 获取当前占据给定插槽的 [RenderObject] 子项。

实现者可以考虑重写 [children]，以按一致的顺序（例如命中测试顺序）返回该渲染对象的子项。

类型参数 `SlotType` 是该 [RenderObject] 及配置它的 [SlottedMultiChildRenderObjectWidget] 所使用插槽的类型。通常情况下，`SlotType` 是一个 [Enum] 类型。

类型参数 `ChildType` 是用于子项的 [RenderObject] 类型（例如 [RenderBox] 或 [RenderSliver]）。通常情况下，`ChildType` 是 [RenderBox]。此 mixin 不支持不同插槽使用不同类型的子项。

有关此 mixin 如何与 [SlottedMultiChildRenderObjectWidget] 结合使用的示例代码，请参见 [SlottedMultiChildRenderObjectWidget]。

另请参阅：

- [ContainerRenderObjectMixin]，它将子项组织在单个列表中。

## 实例属性

### children

无 setter
返回所有非空子项的 [Iterable]。

[attach]、[detach]、[redepthChildren]、[visitChildren] 和 [debugDescribeChildren] 的默认实现使用此 getter 来遍历该 [RenderObject] 的子项。基础实现不保证子项返回的顺序。对于子项顺序很重要的子类，应当重写此 getter，并以所需的顺序返回子项。

## 实例方法

### childForSlot

```dart
ChildType? childForSlot(SlotType slot)
```

返回当前占据指定 `slot` 的 [RenderObject] 子项。

如果给定插槽没有配置任何 [RenderObject]，则返回 null。

### debugNameForSlot

```dart
String debugNameForSlot(SlotType slot)
```

返回给定 `slot` 的调试名称。

[debugDescribeChildren] 会针对当前被子项占据的每个插槽调用此方法，以获取该插槽在调试输出中使用的名称。

默认实现中，如果 `slot` 是一个 [Enum] 值，则调用其 [EnumName.name]；否则调用 `toString`。
