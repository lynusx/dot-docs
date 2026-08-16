---
title: DualTransitionBuilder
slug: DualTransitionBuilder-class
---

一个根据所提供的 [animation] 的 [AnimationStatus] 来为其 [child] 添加动画的过渡构建器。

该组件可用于为 [child] 指定不同的进入和退出过渡效果。

当 [animation] 正向播放时，[child] 会根据 [forwardBuilder] 添加动画；当 [animation] 反向播放时，则根据 [reverseBuilder] 添加动画。

使用此构建器可以通过嵌套进入和退出过渡来保持部件树的结构不变。这确保了在过渡开始或结束时，任何后代组件的状态信息都不会丢失。

## 构造函数

### new

```dart
const DualTransitionBuilder({
  Key? key,
  required Animation<double> animation,
  required AnimatedTransitionBuilder forwardBuilder,
  required AnimatedTransitionBuilder reverseBuilder,
  Widget? child,
})
```

创建一个 [DualTransitionBuilder]。

## 实例属性

### animation

驱动 [child] 过渡效果的动画。

当该动画正向播放时，[child] 会按照 [forwardBuilder] 指定的方式过渡；当它反向播放时，子组件会根据 [reverseBuilder] 过渡。

### child

部件树中此 [DualTransitionBuilder] 下方的组件。

该子组件会被 [forwardBuilder] 和 [reverseBuilder] 所构建的过渡效果包裹。

如果作为 [child] 提供了一个预先构建好的子树，它会被传递给 [reverseBuilder]，而该结果又会被传递给 [forwardBuilder]。这使得构建器能够纳入该子树，而无需在每一帧都重新构建它。

使用这种预先构建的子组件完全是可选的，但在某些情况下能显著提升性能，因此是一种良好实践。

### forwardBuilder

用于使 [child] 在屏幕上出现的过渡构建器。

当提供的 `animation` 达到 1.0 时，[child] 应完全可见。

当 [animation] 正向播放时，传递给此构建器的 `animation` 会从 0.0 正向运行到 1.0。当 [animation] 反向播放时，传入的 `animation` 会被设为 [kAlwaysCompleteAnimation]。

另请参阅：

- [reverseBuilder]，用于构建使 [child] 从屏幕上消失的过渡效果。

### reverseBuilder

用于使 [child] 从屏幕上消失的过渡构建器。

当提供的 `animation` 达到 1.0 时，[child] 应完全不可见。

当 [animation] 反向播放时，传递给此构建器的 `animation` 会从 0.0 正向运行到 1.0。当 [animation] 正向播放时，传入的 `animation` 会被设为 [kAlwaysDismissedAnimation]。

另请参阅：

- [forwardBuilder]，用于构建使 [child] 在屏幕上出现的过渡效果。
