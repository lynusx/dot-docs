---
title: ElasticInOutCurve
slug: ElasticInOutCurve-class
---

An oscillating curve that grows and then shrinks in magnitude while overshooting its bounds.

An instance of this class using the default period of 0.4 is available as [Curves.elasticInOut].

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_elastic_in_out.mp4}

## 构造函数

### new

```dart
const ElasticInOutCurve([double period = 0.4])
```

Creates an elastic-in-out curve.

Rather than creating a new instance, consider using [Curves.elasticInOut].

## 实例属性

### period
The duration of the oscillation.

