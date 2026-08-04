---
title: RenderExcludeSemantics
slug: RenderExcludeSemantics-class
---

Excludes this subtree from the semantic tree.

When [excluding] is true, this render object (and its subtree) is excluded from the semantic tree.

Useful e.g. for hiding text that is redundant with other text next to it (e.g. text included only for the visual effect).

## 构造函数

### new

```dart
RenderExcludeSemantics({RenderBox? child, bool excluding = true})
```

Creates a render object that ignores the semantics of its subtree.

## 实例属性

### excluding
no setter
Whether this render object is excluded from the semantic tree.

