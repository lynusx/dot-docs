---
title: RenderObjectToWidgetElement
slug: RenderObjectToWidgetElement-class
---

由 [RenderObject] 承载的 element 树的根。

该 element 类是 [RenderObjectToWidgetAdapter] 组件的实例化产物。它只能用作 [Element] 树的根（不能被挂载到另一个 [Element] 中；其父级必须为 null）。

在典型用法中，它会为 container 为 [RenderView] 的 [RenderObjectToWidgetAdapter] 而实例化。

## 构造函数

### new

```dart
RenderObjectToWidgetElement(Widget widget)
```

创建一个由 [RenderObject] 承载的 element。

该 element 创建的 [RenderObject] 不会自动被设为承载它的 [RenderObject] 的子级。要将该 element 实际附加到 render 树，请调用 [RenderObjectToWidgetAdapter.attachToRenderTree]。
