---
title: DebugSemanticsDumpOrder
slug: DebugSemanticsDumpOrder-enum
---

Used by [debugDumpSemanticsTree] to specify the order in which child nodes are printed.

## 枚举值

### inverseHitTest
Print nodes in inverse hit test order.

In inverse hit test order, the last child of a [SemanticsNode] will be asked first if it wants to respond to a user's interaction, followed by the second last, etc. until a taker is found.

### traversalOrder
Print nodes in semantic traversal order.

This is the order in which a user would navigate the UI using the "next" and "previous" gestures.

