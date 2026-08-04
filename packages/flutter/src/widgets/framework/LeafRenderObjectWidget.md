---
title: LeafRenderObjectWidget
slug: LeafRenderObjectWidget-class
---

A superclass for [RenderObjectWidget]s that configure [RenderObject] subclasses that have no children.

Subclasses must implement [createRenderObject] and [updateRenderObject].

## 构造函数

### new

```dart
const LeafRenderObjectWidget({Key? key})
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

