---
title: MultiChildRenderObjectElement
slug: MultiChildRenderObjectElement-class
---

以 [MultiChildRenderObjectWidget] 作为其配置的 [Element]。

这个元素子类可用于 [RenderObject] 使用了 [ContainerRenderObjectMixin] 混入、且父数据类型实现了 [ContainerParentDataMixin<RenderObject>] 的 [RenderObjectWidget]。这类组件应当继承自 [MultiChildRenderObjectWidget]。

另请参阅：

- [IndexedSlot]：被用作 [MultiChildRenderObjectElement] 子元素的 [Element.slot]。
- [RenderObjectElement.updateChildren]：讨论了为什么子元素的槽位使用 [IndexedSlot]。

## 构造函数

### new

```dart
MultiChildRenderObjectElement(Widget widget)
```

创建一个以给定组件作为其配置的元素。

## 实例属性

### children

无设置方法
此元素当前的子元素列表。

这个列表经过过滤，隐藏了已经被遗忘（通过 [forgetChild]）的元素。
