---
title: RenderMergeSemantics
slug: RenderMergeSemantics-class
---

将所有后代的语义信息合并到此节点，使整个子树在语义树中成为单个叶子节点。

适用于合并多个渲染对象的语义信息，这些渲染对象共同构成一个概念上单一的组件，例如复选框、标签以及与它们配套的手势检测器。

## 构造函数

### new

```dart
RenderMergeSemantics({RenderBox? child})
```

创建一个渲染对象，合并其后代的语义信息。
