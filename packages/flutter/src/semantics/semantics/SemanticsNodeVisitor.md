---
title: SemanticsNodeVisitor
slug: SemanticsNodeVisitor-typedef
---

```dart
typedef SemanticsNodeVisitor = bool Function(SemanticsNode node)
```

Signature for a function that is called for each [SemanticsNode].

Return false to stop visiting nodes.

Used by [SemanticsNode.visitChildren].

