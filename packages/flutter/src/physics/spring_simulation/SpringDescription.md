---
title: SpringDescription
slug: SpringDescription-class
---

描述弹簧常数的结构体。

用于配置 [SpringSimulation]。

## 构造函数

### new

```dart
const SpringDescription({
  required double mass,
  required double stiffness,
  required double damping,
})
```

根据质量、刚度和阻尼系数创建一个弹簧。

各参数的单位请参阅 [mass]、[stiffness] 和 [damping]。

### withDampingRatio

```dart
SpringDescription.withDampingRatio({
  required double mass,
  required double stiffness,
  double ratio = 1.0,
})
```

根据质量（m）、刚度（k）和阻尼比（ζ）创建一个弹簧。阻尼比描述了弹簧振荡逐渐减弱的过程。通过阻尼比，可以定义振荡从一次弹跳到下一次弹跳衰减的速度。

阻尼比在确定要创建的弹簧类型时特别有用。比值为 1.0 时创建临界阻尼弹簧，大于 1.0 时创建过阻尼弹簧，小于 1.0 时创建欠阻尼弹簧。

这些参数的单位请参阅 [mass] 和 [stiffness]。阻尼比是无单位的。

### withDurationAndBounce

```dart
SpringDescription.withDurationAndBounce({
  Duration duration = const Duration(milliseconds: 500),
  double bounce = 0.0,
})
```

根据期望的动画时长和弹跳程度创建一个 [SpringDescription]。

这提供了一种直观的方式，可根据弹簧的视觉属性——[duration] 和 [bounce]——来定义弹簧。具体定义请查看这些属性的文档。

此构造函数产生的结果与 SwiftUI 的 `spring(duration:bounce:blendDuration:)` 动画相同。

{@tool snippet}

```dart
final SpringDescription spring = SpringDescription.withDurationAndBounce(
  duration: const Duration(milliseconds: 300),
  bounce: 0.3,
);
```

{@end-tool}

另请参阅：

- [SpringDescription]，通过显式提供物理参数来创建弹簧。
- [SpringDescription.withDampingRatio]，通过阻尼比及其他物理参数来创建弹簧。

## 实例属性

### bounce

no setter
[SpringDescription.withDurationAndBounce] 中使用的弹跳参数。

此值控制弹簧的弹跳程度：

- 值为 0 时，产生无振荡的临界阻尼弹簧。
- 值介于 0 和 1 之间时，产生欠阻尼效果，弹簧会振荡几次后才稳定下来。值为 1 时，代表一个无阻尼、会无限振荡的弹簧。
- 负值表示过阻尼，此时运动缓慢且具有阻滞感，就像在稠密流体中移动一样。

默认值为 0。

### damping

阻尼系数（c）。

这是一个没有物理意义的纯数字，用于描述系统受到扰动后的振荡与衰减情况。阻尼越大，弹性运动的振荡次数越少，振幅也越小。

不要将阻尼_系数_（c）与阻尼_比_（ζ）混淆。要创建带阻尼比的 [SpringDescription]，请使用 [SpringDescription.withDampingRatio] 构造函数。

阻尼系数的单位为 M/T，其中 M 为 [mass] 属性值所使用的质量单位，T 为驱动 [SpringSimulation] 所使用的时间单位。

### duration

no setter
[SpringDescription.withDurationAndBounce] 中使用的时长参数。

此值定义了弹簧在感知层面的时长，控制其整体节奏。它大致等于弹簧稳定下来所需的时间，但对于弹跳幅度很大的弹簧，它对应的则是振荡周期。

此时长并不代表弹簧停止运动的确切时间。例如，当 [bounce] 为 1 时，即使 [duration] 有一个有限的值，弹簧仍会无限振荡。要确定运动在给定容差范围内何时实际停止，请使用 [SpringSimulation.isDone]。

默认值为 0.5 秒。

### mass

弹簧的质量（m）。

单位是任意的，但系统中所有的弹簧都应使用相同的质量单位。

质量越大，振荡的振幅越大，返回平衡位置所需的时间也越长。

### stiffness

弹簧常数（k）。

刚度的单位为 M/T²，其中 M 为 [mass] 属性值所使用的质量单位，T 为驱动 [SpringSimulation] 所使用的时间单位。

刚度定义了弹簧常数，用于衡量弹簧的强度。对于偏离静止位置的某个偏差量，刚硬的弹簧会对与之相连的物体施加更大的力。
