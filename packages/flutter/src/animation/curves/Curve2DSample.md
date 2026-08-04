---
title: Curve2DSample
slug: Curve2DSample-class
---

A class that holds a sample of a 2D parametric curve, containing the [value] (the X, Y coordinates) of the curve at the parametric value [t].

See also:

- [Curve2D.generateSamples], which generates samples of this type.
- [Curve2D], a parametric curve that maps a double parameter to a 2D location.

## 构造函数

### new

```dart
const Curve2DSample(double t, Offset value)
```

Creates an object that holds a sample; used with [Curve2D] subclasses.

## 实例属性

### t
The parametric location of this sample point along the curve.

### value
The value (the X, Y coordinates) of the curve at parametric value [t].

