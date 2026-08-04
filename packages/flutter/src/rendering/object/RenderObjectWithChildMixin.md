---
title: RenderObjectWithChildMixin
slug: RenderObjectWithChildMixin-mixin
---

Generic mixin for render objects with one child.

Provides a child model for a render object subclass that has a unique child, which is accessible via the [child] getter.

This mixin is typically used to implement render objects created in a [SingleChildRenderObjectWidget].

## 实例属性

### child
no setter
The render object's unique child.

## 实例方法

### debugValidateChild

```dart
bool debugValidateChild(RenderObject child)
```

Checks whether the given render object has the correct [runtimeType] to be a child of this render object.

Does nothing if assertions are disabled.

Always returns true.

