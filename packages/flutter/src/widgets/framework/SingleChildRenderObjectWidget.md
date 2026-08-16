---
title: SingleChildRenderObjectWidget
slug: SingleChildRenderObjectWidget-class
---

为拥有单个子槽位的 [RenderObject] 子类进行配置的 [RenderObjectWidget] 的超类。

赋给此组件的渲染对象应当利用 [RenderObjectWithChildMixin] 来实现单子模型。该混入暴露了一个 [RenderObjectWithChildMixin.child] 属性，用于获取属于 [child] 组件的渲染对象。

子类必须实现 [createRenderObject] 和 [updateRenderObject]。

## 构造函数

### new

```dart
const SingleChildRenderObjectWidget({Key? key, Widget? child})
```

抽象的 const 构造函数。这个构造函数使子类能够提供 const 构造函数，以便在 const 表达式中使用。

## 实例属性

### child

树中位于此组件之下的组件。

{@macro flutter.widgets.ProxyWidget.child}
