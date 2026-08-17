---
title: AnimationStatus
slug: AnimationStatus-enum
---

动画的状态。

## 枚举值

### dismissed

动画停止在起点。

### forward

动画正在从起点运行到终点。

### reverse

动画正在反向运行，从终点回到起点。

### completed

动画停止在终点。

## 实例属性

### isAnimating

no setter
动画当前是否正在朝任一方向运行。

### isCompleted

no setter
动画是否停止在终点。

### isDismissed

no setter
动画是否停止在起点。

### isForwardOrCompleted

no setter
{@template flutter.animation.AnimationStatus.isForwardOrCompleted}
动画当前的目标方向是否朝向完成。

具体来说，当状态为 [AnimationStatus.forward] 或 [AnimationStatus.completed] 时返回 `true`；当状态为 [AnimationStatus.reverse] 或 [AnimationStatus.dismissed] 时返回 `false`。
{@endtemplate}
</content>
