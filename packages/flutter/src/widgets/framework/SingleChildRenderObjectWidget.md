---
title: SingleChildRenderObjectWidget
slug: SingleChildRenderObjectWidget-class
---

A superclass for [RenderObjectWidget]s that configure [RenderObject] subclasses that have a single child slot.

The render object assigned to this widget should make use of [RenderObjectWithChildMixin] to implement a single-child model. The mixin exposes a [RenderObjectWithChildMixin.child] property that allows retrieving the render object belonging to the [child] widget.

Subclasses must implement [createRenderObject] and [updateRenderObject].

## 构造函数

### new

```dart
const SingleChildRenderObjectWidget({Key? key, Widget? child})
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例属性

### child
The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

