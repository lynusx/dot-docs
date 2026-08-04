---
title: SawTooth
slug: SawTooth-class
---

A sawtooth curve that repeats a given number of times over the unit interval.

The curve rises linearly from 0.0 to 1.0 and then falls discontinuously back to 0.0 each iteration.

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_sawtooth.mp4}

## 构造函数

### new

```dart
const SawTooth(int count)
```

Creates a sawtooth curve.

## 实例属性

### count
The number of repetitions of the sawtooth pattern in the unit interval.

