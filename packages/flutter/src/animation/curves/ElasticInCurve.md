---
title: ElasticInCurve
slug: ElasticInCurve-class
---

An oscillating curve that grows in magnitude while overshooting its bounds.

An instance of this class using the default period of 0.4 is available as [Curves.elasticIn].

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_elastic_in.mp4}

## 构造函数

### new

```dart
const ElasticInCurve([double period = 0.4])
```

Creates an elastic-in curve.

Rather than creating a new instance, consider using [Curves.elasticIn].

## 实例属性

### period
The duration of the oscillation.

