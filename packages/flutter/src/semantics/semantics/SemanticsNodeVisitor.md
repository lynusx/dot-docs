---
title: SemanticsNodeVisitor
slug: SemanticsNodeVisitor-typedef
---

```dart
typedef SemanticsNodeVisitor = bool Function(SemanticsNode node)
```

针对每个 [SemanticsNode] 调用的函数签名。

返回 false 以停止访问节点。

由 [SemanticsNode.visitChildren] 使用。

