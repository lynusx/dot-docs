---
title: AccessibilityFocusBlockType
slug: AccessibilityFocusBlockType-enum
---

控制无障碍焦点的阻止方式。

通常用于阻止屏幕阅读器聚焦到 UI 的某些部分。

设置该属性还会阻止上报该语义节点的键盘可聚焦性，但不会影响由 [FocusNode] 处理的实际键盘焦点。

## 枚举值

### none

无障碍焦点**不会被阻止**。

### blockSubtree

阻止整个子树的无障碍焦点。

### blockNode

仅阻止**当前节点**的无障碍焦点，其后代节点仍可能是可聚焦的。
