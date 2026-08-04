---
title: RenderBlockSemantics
slug: RenderBlockSemantics-class
---

Causes the semantics of all earlier render objects below the same semantic boundary to be dropped.

This is useful in a stack where an opaque mask should prevent interactions with the render objects painted below the mask.

## 构造函数

### new

```dart
RenderBlockSemantics({RenderBox? child, bool blocking = true})
```

Create a render object that blocks semantics for nodes below it in paint order.

## 实例属性

### blocking
no setter
Whether this render object is blocking semantics of previously painted [RenderObject]s below a common semantics boundary from the semantic tree.

