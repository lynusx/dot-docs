---
title: ElasticInOutCurve
slug: ElasticInOutCurve-class
---

一条振荡曲线，其振幅先增大后减小，同时超出自身边界。

使用默认周期 0.4 的此类实例可通过 [Curves.elasticInOut] 获取。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_elastic_in_out.mp4}

## 构造函数

### new

```dart
const ElasticInOutCurve([double period = 0.4])
```

创建一条 elastic-in-out 曲线。

建议使用 [Curves.elasticInOut]，而不是创建新实例。

## 实例属性

### period

振荡的持续时间。
