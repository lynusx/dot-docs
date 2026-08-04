---
title: GradientTransform
slug: GradientTransform-class
---

Base class for transforming gradient shaders without applying the same transform to the entire canvas.

For example, a [SweepGradient] normally starts its gradation at 3 o'clock and draws clockwise. To have the sweep appear to start at 6 o'clock, supply a [GradientRotation] of `pi/4` radians (i.e. 45 degrees).

## 构造函数

### new

```dart
const GradientTransform()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例方法

### transform

```dart
Matrix4? transform(Rect bounds, {TextDirection? textDirection})
```

When a [Gradient] creates its [Shader], it will call this method to determine what transform to apply to the shader for the given [Rect] and [TextDirection].

Implementers may return null from this method, which achieves the same final effect as returning [Matrix4.identity].

