---
title: RenderAnimatedOpacityMixin
slug: RenderAnimatedOpacityMixin-mixin
---

Implementation of [RenderAnimatedOpacity] and [RenderSliverAnimatedOpacity].

This mixin allows the logic of animating opacity to be used with different layout models, e.g. the way that [RenderAnimatedOpacity] uses it for [RenderBox] and [RenderSliverAnimatedOpacity] uses it for [RenderSliver].

## 实例属性

### alwaysIncludeSemantics
no setter
Whether child semantics are included regardless of the opacity.

If false, semantics are excluded when [opacity] is 0.0.

Defaults to false.

This getter cannot be read until the value has been set. It should be set by the constructor of the class in which this mixin is included.

### opacity
no setter
The animation that drives this render object's opacity.

An opacity of 1.0 is fully opaque. An opacity of 0.0 is fully transparent (i.e., invisible).

To change the opacity of a child in a static manner, not animated, consider [RenderOpacity] instead.

This getter cannot be read until the value has been set. It should be set by the constructor of the class in which this mixin is included.

