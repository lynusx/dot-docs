---
title: TweenSequence
slug: TweenSequence-class
---

用于创建一个 [Animation]，其值由一系列 [Tween] 定义。

每个 [TweenSequenceItem] 都有一个权重，用于定义其在动画总时长中所占的百分比。每个补间动画在其权重所对应的区间内定义动画的值。

{@tool snippet}
此示例定义了一个动画：在动画的前 40% 时间内使用缓动曲线在 5.0 和 10.0 之间进行插值，接下来的 20% 时间保持在 10.0，最后 40% 的时间再返回到 5.0。

```dart
final Animation<double> animation = TweenSequence<double>(
  <TweenSequenceItem<double>>[
    TweenSequenceItem<double>(
      tween: Tween<double>(begin: 5.0, end: 10.0)
        .chain(CurveTween(curve: Curves.ease)),
      weight: 40.0,
    ),
    TweenSequenceItem<double>(
      tween: ConstantTween<double>(10.0),
      weight: 20.0,
    ),
    TweenSequenceItem<double>(
      tween: Tween<double>(begin: 10.0, end: 5.0)
        .chain(CurveTween(curve: Curves.ease)),
      weight: 40.0,
    ),
  ],
).animate(myAnimationController);
```
{@end-tool}

## 构造函数

### new

```dart
TweenSequence(List<TweenSequenceItem<T>> items)
```

构造一个 TweenSequence。

[items] 参数必须是一个或多个 [TweenSequenceItem] 组成的列表。

构建一个 [TweenSequence] 会有一定的开销，因此在可能的情况下最好复用同一个实例，而不是在每一帧都重新构建。

