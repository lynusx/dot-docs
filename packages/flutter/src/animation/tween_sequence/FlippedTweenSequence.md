---
title: FlippedTweenSequence
slug: FlippedTweenSequence-class
---

用于创建一个翻转的 [Animation]，其值由一系列 [Tween] 定义。

这会创建一个 [TweenSequence]，其求值结果会在水平和垂直两个方向上翻转该补间动画。

此补间动画序列假定求值结果必须是介于 0.0 和 1.0 之间的 double 值。

## 构造函数

### new

```dart
FlippedTweenSequence(List<TweenSequenceItem<T>> items)
```

创建一个翻转的 [TweenSequence]。

[items] 参数必须是一个或多个 [TweenSequenceItem] 组成的列表。

构建一个 `TweenSequence` 会有一定的开销，因此在可能的情况下最好复用同一个实例，而不是在每一帧都重新构建。

