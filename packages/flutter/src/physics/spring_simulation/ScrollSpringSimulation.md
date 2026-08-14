---
title: ScrollSpringSimulation
slug: ScrollSpringSimulation-class
---

一个 [SpringSimulation]，保证当模拟 [isDone] 时，[x] 的值精确等于结束值。

## 构造函数

### new

```dart
ScrollSpringSimulation(
  SpringDescription spring,
  double start,
  double end,
  double velocity, {
  Tolerance tolerance,
})
```

根据提供的弹簧描述、起始距离、结束距离和初始速度创建一个弹簧模拟。

关于各参数单位的说明，请参阅父类上的 [SpringSimulation.new] 构造函数。
