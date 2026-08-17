---
title: Interval
slug: Interval-class
---

一条曲线：在 [begin] 之前恒为 0.0，随后按 [curve] 从 [begin] 处的 0.0 变化到 [end] 处的 1.0，在 [end] 之后则保持为 1.0。

[Interval] 可用于延迟一段动画。例如，一段六秒的动画使用 [begin] 设为 0.5、[end] 设为 1.0 的 [Interval] 后，实际效果就相当于一段延迟三秒才开始的三秒动画。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_interval.mp4}

## 构造函数

### new

```dart
const Interval(double begin, double end, {Curve curve = Curves.linear})
```

创建一条区间曲线。

## 实例属性

### begin

此区间取值为 0.0 时的最大值。

从 t=0.0 到 t=[begin]，该区间的取值均为 0.0。

### curve

在 [begin] 和 [end] 之间应用的曲线。

### end

此区间取值为 1.0 时的最小值。

从 t=[end] 到 t=1.0，该区间的取值均为 1.0。
