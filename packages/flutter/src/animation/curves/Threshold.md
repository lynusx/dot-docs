---
title: Threshold
slug: Threshold-class
---

A curve that is 0.0 until it hits the threshold, then it jumps to 1.0.

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_threshold.mp4}

## 构造函数

### new

```dart
const Threshold(double threshold)
```

Creates a threshold curve.

## 实例属性

### threshold
The value before which the curve is 0.0 and after which the curve is 1.0.

When t is exactly [threshold], the curve has the value 1.0.

