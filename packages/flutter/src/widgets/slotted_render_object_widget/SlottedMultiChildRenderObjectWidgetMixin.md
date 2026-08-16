---
title: SlottedMultiChildRenderObjectWidgetMixin
slug: SlottedMultiChildRenderObjectWidgetMixin-mixin
---

[SlottedMultiChildRenderObjectWidget] 的 mixin 版本。

此 mixin 提供的逻辑与直接继承 [SlottedMultiChildRenderObjectWidget] 相同。

它已被弃用，以简化创建插槽式组件的流程。

## 实例属性

### slots

无 setter
返回所有可用插槽的列表。

对于实现此 mixin 的给定类，插槽列表必须是静态的，且绝不能改变。

通常会使用 [Enum] 来标识不同的插槽。在这种情况下，此 getter 可以通过返回所用枚举的 `values` getter 的返回值来实现。

## 实例方法

### childForSlot

```dart
Widget? childForSlot(SlotType slot)
```

返回当前占据指定 `slot` 的组件。

由此类配置的 [RenderObject] 将被配置为在给定的 `slot` 中拥有返回的 [Widget] 所产生的 [RenderObject]。
