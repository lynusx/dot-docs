---
title: debugDumpSemanticsTree
slug: debugDumpSemanticsTree-function
---

```dart
void debugDumpSemanticsTree([
  DebugSemanticsDumpOrder childOrder = DebugSemanticsDumpOrder.traversalOrder,
])
```

Prints a textual representation of the semantics trees.

{@macro flutter.rendering.debugDumpRenderTree}

Semantics trees are only constructed when semantics are enabled (see [SemanticsBinding.semanticsEnabled]). If a semantics tree is not available, a notice about the missing semantics tree is printed instead.

The order in which the children of a [SemanticsNode] will be printed is controlled by the [childOrder] parameter.

