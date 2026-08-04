---
title: ElasticOutCurve
slug: ElasticOutCurve-class
---

An oscillating curve that shrinks in magnitude while overshooting its bounds.

An instance of this class using the default period of 0.4 is available as [Curves.elasticOut].

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_elastic_out.mp4}

## 构造函数

### new

```dart
const ElasticOutCurve([double period = 0.4])
```

Creates an elastic-out curve.

Rather than creating a new instance, consider using [Curves.elasticOut].

## 实例属性

### period
The duration of the oscillation.

