---
title: RenderExcludeSemantics
slug: RenderExcludeSemantics-class
---

将此子树从语义树中排除。

当 [excluding] 为 true 时，此渲染对象（及其子树）会从语义树中排除。

适用于隐藏与旁边文本重复的文本等场景（例如仅为视觉效果而添加的文本）。

## 构造函数

### new

```dart
RenderExcludeSemantics({RenderBox? child, bool excluding = true})
```

创建一个忽略其子树语义信息的渲染对象。

## 实例属性

### excluding

无设置器
此渲染对象是否从语义树中排除。
