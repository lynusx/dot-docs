---
title: RenderTreeRootElement
slug: RenderTreeRootElement-class
---

用于管理渲染树根节点的 [RenderObjectElement]。

与其他渲染对象元素不同，此元素不会尝试将其 [renderObject] 附加到最近的祖先 [RenderObjectElement]。相反，子类必须重写 [attachRenderObject] 和 [detachRenderObject]，将 [renderObject] 附加到／从任何管理渲染树的实例上分离（例如，通过将其赋值给 [PipelineOwner.rootNode]）。

## 构造函数

### new

```dart
RenderTreeRootElement(Widget widget)
```

创建一个以给定组件作为其配置的元素。
