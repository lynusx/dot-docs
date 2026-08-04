---
title: RenderMergeSemantics
slug: RenderMergeSemantics-class
---

Causes the semantics of all descendants to be merged into this node such that the entire subtree becomes a single leaf in the semantics tree.

Useful for combining the semantics of multiple render objects that form part of a single conceptual widget, e.g. a checkbox, a label, and the gesture detector that goes with them.

## 构造函数

### new

```dart
RenderMergeSemantics({RenderBox? child})
```

Creates a render object that merges the semantics from its descendants.

