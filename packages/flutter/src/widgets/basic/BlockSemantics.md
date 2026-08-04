---
title: BlockSemantics
slug: BlockSemantics-class
---

A widget that drops the semantics of all widget that were painted before it in the same semantic container.

This is useful to hide widgets from accessibility tools that are painted behind a certain widget, e.g. an alert should usually disallow interaction with any widget located "behind" the alert (even when they are still partially visible). Similarly, an open [Drawer] blocks interactions with any widget outside the drawer.

See also:

- [ExcludeSemantics] which drops all semantics of its descendants.

## 构造函数

### new

```dart
const BlockSemantics({Key? key, bool blocking = true, Widget? child})
```

Creates a widget that excludes the semantics of all widgets painted before it in the same semantic container.

## 实例属性

### blocking
Whether this widget is blocking semantics of all widget that were painted before it in the same semantic container.

