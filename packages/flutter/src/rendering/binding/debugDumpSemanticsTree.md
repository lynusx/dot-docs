---
title: debugDumpSemanticsTree
slug: debugDumpSemanticsTree-function
---

```dart
void debugDumpSemanticsTree([
  DebugSemanticsDumpOrder childOrder = DebugSemanticsDumpOrder.traversalOrder,
])
```

打印语义树的文本表示形式。

{@macro flutter.rendering.debugDumpRenderTree}

语义树只有在启用了语义功能（参见 [SemanticsBinding.semanticsEnabled]）时才会被构建。如果没有可用的语义树，则会改为打印一条关于语义树缺失的提示信息。

[SemanticsNode] 的子节点打印顺序由 [childOrder] 参数控制。
