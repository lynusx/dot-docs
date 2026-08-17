---
title: TweenSequenceItem
slug: TweenSequenceItem-class
---

用作 [TweenSequence] 中单个元素的简单容器。

## 构造函数

### new

```dart
const TweenSequenceItem({
  required Animatable<T> tween,
  required double weight,
})
```

构造一个 TweenSequenceItem。

[weight] 必须大于 0.0。

## 实例属性

### tween

定义 [TweenSequence] 在某个区间内的值，该区间由 [weight] 以及此项在项目列表中的位置共同决定，位于动画的总时长之内。

{@tool snippet}

可以通过将此项与 [CurveTween] 链接来对其值进行"曲线化"处理。例如要创建一个从 0.0 缓动到 10.0 的补间动画：

```dart
Tween<double>(begin: 0.0, end: 10.0)
  .chain(CurveTween(curve: Curves.ease))
```

{@end-tool}

### weight

一个任意值，用于指示 [TweenSequence] 动画总时长中使用 [tween] 的相对百分比。

单个项的百分比等于该项的权重除以所有项权重之和。
