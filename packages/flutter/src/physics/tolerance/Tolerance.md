---
title: Tolerance
slug: Tolerance-class
---

用于指定距离、时长和速度差异被视为相等时所允许的最大幅度的结构体。

## 构造函数

### new

```dart
const Tolerance({
  double distance = _epsilonDefault,
  double time = _epsilonDefault,
  double velocity = _epsilonDefault,
})
```

创建一个 [Tolerance] 对象。默认情况下，距离、时间和速度的容差均为 ±0.001；构造函数的参数可覆盖此默认值。

这些参数都应为正数。

## 静态属性

### defaultTolerance

三个值均默认为 0.001 的容差。

## 实例属性

### distance

两点之间被视为在容差范围内时，所允许的最大距离幅度。

距离容差的单位必须与要与此容差比较的距离所使用的单位相同。

### time

两个时间点之间被视为在容差范围内时，所允许的最大时长幅度。

时间容差的单位必须与要与此容差比较的时间所使用的单位相同。

### velocity

两个速度之间被视为在容差范围内时，所允许的最大差异幅度。

速度容差的单位必须与要与此容差比较的速度所使用的单位相同。
