---
title: AnimatedSize
slug: AnimatedSize-class
---

一个动画组件，每当给定子组件的大小发生变化时，会在给定的时长内自动过渡到新的大小。

{@tool dartpad}
此示例定义了一个组件，使用 [AnimatedSize] 在点击时改变 [SizedBox] 的大小。

** See code in examples/api/lib/widgets/animated_size/animated_size.0.dart **
{@end-tool}

另请参阅：

- [SizeTransition]，它根据一个 [Animation] 来改变自身大小。

## 构造函数

### new

```dart
const AnimatedSize({
  Key? key,
  Widget? child,
  AlignmentGeometry alignment = Alignment.center,
  Curve curve = Curves.linear,
  required Duration duration,
  Duration? reverseDuration,
  Clip clipBehavior = Clip.hardEdge,
  VoidCallback? onEnd,
})
```

创建一个组件，使其大小以动画方式过渡到与其子组件相匹配。

## 实例属性

### alignment

当父组件与子组件的大小尚未一致时，子组件在父组件内的对齐方式。

对齐方式的 x 值和 y 值分别控制水平方向和垂直方向的对齐。x 值为 -1.0 表示子组件的左边缘与父组件的左边缘对齐，而 x 值为 1.0 表示子组件的右边缘与父组件的右边缘对齐。其他数值则线性插值（或外推）。例如，值为 0.0 表示子组件的中心与父组件的中心对齐。

默认值为 [Alignment.center]。

另请参阅：

- [Alignment]，一个包含若干便捷常量的类，通常用于指定 [AlignmentGeometry]。
- [AlignmentDirectional]，与 [Alignment] 类似，但用于指定相对于文字方向的对齐方式。

### child

树中位于该组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认值为 [Clip.hardEdge]。

### curve

将该组件的大小过渡到匹配子组件大小时所使用的动画曲线。

### duration

将该组件的大小过渡到匹配子组件大小所需的时长。

### onEnd

每次动画完成时调用。

这在需要于当前动画结束时触发额外操作（例如另一个动画）时会很有用。

### reverseDuration

在反向过渡（将该组件的大小过渡回与子组件大小匹配）时所需的时长。

如果未指定，默认使用 [duration]。
