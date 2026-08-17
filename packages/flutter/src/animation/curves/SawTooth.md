---
title: SawTooth
slug: SawTooth-class
---

一条锯齿曲线，在单位区间内重复给定的次数。

曲线从 0.0 线性上升到 1.0，然后在每次迭代结束时不连续地跌回 0.0。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_sawtooth.mp4}

## 构造函数

### new

```dart
const SawTooth(int count)
```

创建一条锯齿曲线。

## 实例属性

### count

锯齿模式在单位区间内的重复次数。
