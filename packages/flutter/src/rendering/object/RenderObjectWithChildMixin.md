---
title: RenderObjectWithChildMixin
slug: RenderObjectWithChildMixin-mixin
---

用于带有单个子组件的渲染对象的通用 mixin。

为具有唯一子组件的渲染对象子类提供子组件模型，该子组件可通过 [child] 获取器访问。

此 mixin 通常用于实现在 [SingleChildRenderObjectWidget] 中创建的渲染对象。

## 实例属性

### child

no setter
该渲染对象的唯一子组件。

## 实例方法

### debugValidateChild

```dart
bool debugValidateChild(RenderObject child)
```

检查给定的渲染对象是否具有正确的 [runtimeType]，从而可以作为此渲染对象的子组件。

如果断言被禁用，则不执行任何操作。

始终返回 true。
