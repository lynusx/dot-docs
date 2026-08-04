---
title: RenderOpacity
slug: RenderOpacity-class
---

Makes its child partially transparent.

This class paints its child into an intermediate buffer and then blends the child back into the scene partially transparent.

For values of opacity other than 0.0 and 1.0, this class is relatively expensive because it requires painting the child into an intermediate buffer. For the value 0.0, the child is not painted at all. For the value 1.0, the child is painted immediately without an intermediate buffer.

## 构造函数

### new

```dart
RenderOpacity({
  double opacity = 1.0,
  bool alwaysIncludeSemantics = false,
  RenderBox? child,
})
```

Creates a partially transparent render object.

The [opacity] argument must be between 0.0 and 1.0, inclusive.

## 实例属性

### alwaysIncludeSemantics
no setter
Whether child semantics are included regardless of the opacity.

If false, semantics are excluded when [opacity] is 0.0.

Defaults to false.

### opacity
no setter
The fraction to scale the child's alpha value.

An opacity of 1.0 is fully opaque. An opacity of 0.0 is fully transparent (i.e., invisible).

Values 1.0 and 0.0 are painted with a fast path. Other values require painting the child into an intermediate buffer, which is expensive.

