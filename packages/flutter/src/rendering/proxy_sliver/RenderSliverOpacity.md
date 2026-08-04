---
title: RenderSliverOpacity
slug: RenderSliverOpacity-class
---

Makes its sliver child partially transparent.

This class paints its sliver child into an intermediate buffer and then blends the sliver child back into the scene, partially transparent.

For values of opacity other than 0.0 and 1.0, this class is relatively expensive, because it requires painting the sliver child into an intermediate buffer. For the value 0.0, the sliver child is not painted at all. For the value 1.0, the sliver child is painted immediately without an intermediate buffer.

## 构造函数

### new

```dart
RenderSliverOpacity({
  double opacity = 1.0,
  bool alwaysIncludeSemantics = false,
  RenderSliver? sliver,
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

An opacity of one is fully opaque. An opacity of zero is fully transparent (i.e. invisible).

Values one and zero are painted with a fast path. Other values require painting the child into an intermediate buffer, which is expensive.

