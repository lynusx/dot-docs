---
title: AnimationMean
slug: AnimationMean-class
---

追踪另外两个动画平均值的 [double] 动画。

此动画的 [status] 在 `right` 动画正在运行时为其状态，否则为 `left` 动画的状态。

此动画的 [value] 是一个 [double]，表示 `left` 和 `right` 动画的值的平均值。

## 构造函数

### new

```dart
AnimationMean({
  required Animation<double> left,
  required Animation<double> right,
})
```

创建一个追踪另外两个动画平均值的动画。
