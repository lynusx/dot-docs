---
title: MaskFilter
slug: MaskFilter-class
---

A mask filter to apply to shapes as they are painted. A mask filter is a function that takes a bitmap of color pixels, and returns another bitmap of color pixels.

Instances of this class are used with [Paint.maskFilter] on [Paint] objects.

## 构造函数

### blur

```dart
const MaskFilter.blur(BlurStyle _style, double _sigma)
```

Creates a mask filter that takes the shape being drawn and blurs it.

This is commonly used to approximate shadows.

The `style` argument controls the kind of effect to draw; see [BlurStyle].

The `sigma` argument controls the size of the effect. It is the standard deviation of the Gaussian blur to apply. The value must be greater than zero. The sigma corresponds to very roughly half the radius of the effect in pixels.

A blur is an expensive operation and should therefore be used sparingly.

The arguments must not be null.

See also:

- [Canvas.drawShadow], which is a more efficient way to draw shadows.

