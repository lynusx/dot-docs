---
title: SlottedMultiChildRenderObjectWidget
slug: SlottedMultiChildRenderObjectWidget-class
---

为 [RenderObjectWidget] 提供的一个超类，用于配置将子项组织在不同插槽中的 [RenderObject] 子类。

该 mixin 的实现者必须通过重写 [slots] 来提供可用插槽的列表。对于实现此 mixin 的给定类，插槽列表绝不能改变。通常情况下，会使用 [Enum] 的值作为插槽，[slots] 一般通过返回该枚举 `values` getter 的值来实现。

此外，还必须实现 [childForSlot]，以返回给定插槽当前的组件配置。

由 [createRenderObject] 返回并由 [updateRenderObject] 更新的 [RenderObject] 必须实现 [SlottedContainerRenderObjectMixin]。

类型参数 `SlotType` 是该 [RenderObjectWidget] 及其所配置 [RenderObject] 所使用插槽的类型。通常情况下，`SlotType` 是一个 [Enum] 类型。

类型参数 `ChildType` 是用于 [RenderObject] 子项的类型（例如 [RenderBox] 或 [RenderSliver]）。通常情况下，`ChildType` 是 [RenderBox]。此类不支持不同插槽使用不同类型的子项。

{@tool dartpad}
本示例结合使用 [SlottedMultiChildRenderObjectWidget] 与 [SlottedContainerRenderObjectMixin]，实现了一个提供两个插槽（topLeft 和 bottomRight）的组件。该组件将这两个插槽中的子项沿对角线排列。

** See code in examples/api/lib/widgets/slotted_render_object_widget/slotted_multi_child_render_object_widget_mixin.0.dart **
{@end-tool}

另请参阅：

- [MultiChildRenderObjectWidget]，它使用单个子项列表来配置 [RenderObject]。
- [ListTile]，它在其内部（私有）实现中使用了 [SlottedMultiChildRenderObjectWidget]。

## 构造函数

### new

```dart
const SlottedMultiChildRenderObjectWidget({Key? key})
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。
