---
title: Threshold
slug: Threshold-class
---

一条曲线，在达到阈值之前恒为 0.0，之后跳变为 1.0。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_threshold.mp4}

## 构造函数

### new

```dart
const Threshold(double threshold)
```

创建一条阈值曲线。

## 实例属性

### threshold
曲线取值为 0.0 与 1.0 的分界值。

当 t 恰好等于 [threshold] 时，曲线的值为 1.0。

