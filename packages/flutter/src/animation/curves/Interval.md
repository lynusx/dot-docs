---
title: Interval
slug: Interval-class
---

A curve that is 0.0 until [begin], then curved (according to [curve]) from 0.0 at [begin] to 1.0 at [end], then remains 1.0 past [end].

An [Interval] can be used to delay an animation. For example, a six second animation that uses an [Interval] with its [begin] set to 0.5 and its [end] set to 1.0 will essentially become a three-second animation that starts three seconds later.

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_interval.mp4}

## 构造函数

### new

```dart
const Interval(double begin, double end, {Curve curve = Curves.linear})
```

Creates an interval curve.

## 实例属性

### begin
The largest value for which this interval is 0.0.

From t=0.0 to t=[begin], the interval's value is 0.0.

### curve
The curve to apply between [begin] and [end].

### end
The smallest value for which this interval is 1.0.

From t=[end] to t=1.0, the interval's value is 1.0.

