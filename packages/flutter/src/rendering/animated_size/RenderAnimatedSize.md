---
title: RenderAnimatedSize
slug: RenderAnimatedSize-class
---

一个渲染对象，在给定的 [duration]（时长）和给定的 [curve]（曲线）下，将自身尺寸动画过渡到其子级的尺寸。如果子级自身的尺寸也在动画变化（即连续两帧尺寸都在变化，而不是在某一帧内突然改变尺寸、随后各帧保持该尺寸），此渲染对象会直接调整自身尺寸以适应子级，而不再对自身进行动画处理。

当子级溢出此渲染对象当前动画尺寸时，会被裁剪。

## 构造函数

### new

```dart
RenderAnimatedSize({
  required TickerProvider vsync,
  required Duration duration,
  Duration? reverseDuration,
  Curve curve = Curves.linear,
  AlignmentGeometry alignment,
  TextDirection? textDirection,
  RenderBox? child,
  Clip clipBehavior = Clip.hardEdge,
  VoidCallback? onEnd,
})
```

创建一个渲染对象，将其尺寸动画调整为与子级一致。[duration] 和 [curve] 参数定义了该动画。

[alignment] 参数用于在父级尺寸与子级尺寸尚不一致时对齐子级。

[duration] 是必需的。

[vsync] 应为动画控制器指定一个 [TickerProvider]。

[duration]、[curve]、[alignment] 和 [vsync] 这几个参数不能为 null。

## 实例属性

### clipBehavior

无 setter
{@macro flutter.material.Material.clipBehavior}

默认值为 [Clip.hardEdge]。

### curve

无 setter
动画的曲线。

### debugAnimation

无 setter
当断言已启用时，返回驱动此次尺寸调整的动画。

否则，返回 null。

此 getter 仅用于框架单元测试。应用程序不应依赖其值。

### debugController

无 setter
当断言已启用时，返回用于驱动此次尺寸调整的动画控制器。

否则，返回 null。

此 getter 仅用于框架单元测试。应用程序不应依赖其值。

### duration

无 setter
动画的时长。

### isAnimating

无 setter
尺寸当前是否正在朝子级的尺寸进行动画调整。

有关可能不进行尺寸动画的情况，请参阅 [RenderAnimatedSizeState]。

### onEnd

无 setter
每次动画完成时调用。

这可用于在当前动画结束时触发其他操作（例如另一个动画）。

### reverseDuration

无 setter
动画反向运行时的时长。

### state

无 setter
此尺寸动画所处的状态。

有关可能的状态，请参阅 [RenderAnimatedSizeState]。

### vsync

无 setter
运行该动画的 [AnimationController] 所使用的 [TickerProvider]。
</content>
