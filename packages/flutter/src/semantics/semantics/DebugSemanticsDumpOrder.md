---
title: DebugSemanticsDumpOrder
slug: DebugSemanticsDumpOrder-enum
---

由 [debugDumpSemanticsTree] 使用，用于指定子节点的打印顺序。

## 枚举值

### inverseHitTest

按反向命中测试顺序打印节点。

在反向命中测试顺序下，会先询问 [SemanticsNode] 的最后一个子节点是否要响应用户交互，然后是倒数第二个，依此类推，直到找到愿意响应的节点为止。

### traversalOrder

按语义遍历顺序打印节点。

这是用户使用"下一个"和"上一个"手势浏览 UI 时的顺序。
