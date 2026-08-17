---
title: lerpDouble
slug: lerpDouble-function
---

```dart
double? lerpDouble(num? a, num? b, double t)
```

按外插系数 `t`，在两个数 `a` 和 `b` 之间进行线性插值。

当 `a` 和 `b` 相等，或两者都是 NaN 时，返回 `a`。否则，`a`、`b`、`t` 必须都是有限值或 `null`，并返回 `a + (b - a) * t` 的计算结果，其中 `null` 按 0.0 处理。
