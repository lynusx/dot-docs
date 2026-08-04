---
title: ExcludeSemantics
slug: ExcludeSemantics-class
---

A widget that drops all the semantics of its descendants.

When [excluding] is true, this widget (and its subtree) is excluded from the semantics tree.

This can be used to hide descendant widgets that would otherwise be reported but that would only be confusing. For example, the material library's [Chip] widget hides the avatar since it is redundant with the chip label.

See also:

- [BlockSemantics] which drops semantics of widgets earlier in the tree.

## 构造函数

### new

```dart
const ExcludeSemantics({Key? key, bool excluding = true, Widget? child})
```

Creates a widget that drops all the semantics of its descendants.

## 实例属性

### excluding
Whether this widget is excluded in the semantics tree.

