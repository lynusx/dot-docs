---
title: AccessibilityFocusBlockType
slug: AccessibilityFocusBlockType-enum
---

Controls how accessibility focus is blocked.

This is typically used to prevent screen readers from focusing on parts of the UI.

Setting this property also blocks the reporting of keyboard focusability for the semantics node, but it does not affect the actual keyboard focus handled by [FocusNode].

## 枚举值

### none
Accessibility focus is **not blocked**.

### blockSubtree
Blocks accessibility focus for the entire subtree.

### blockNode
Blocks accessibility focus for the **current node only**. Its descendants may still be focusable.

