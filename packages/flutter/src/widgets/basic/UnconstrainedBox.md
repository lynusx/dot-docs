---
title: UnconstrainedBox
slug: UnconstrainedBox-class
---

一个不对其子组件施加任何约束、使其能以"自然"尺寸渲染的组件。

这使得子组件能够以它单独处于一个没有任何约束的无限画布上时所呈现的尺寸进行渲染。该容器随后会尝试在自身约束的限制范围内采用相同的尺寸。如果最终尺寸不同，它会根据 [alignment] 对齐子组件。如果盒子无法扩展到足以容纳整个子组件，子组件会被裁剪。

在调试模式下，如果子组件溢出了容器，控制台会打印一条警告，溢出发生的区域会出现黑黄相间的条纹。

另请参阅：

- [ConstrainedBox]，一个对其子组件施加约束的盒子。
- [Align]，放松传给子组件的约束，而不是完全移除约束。
- [Container]，一个组合了常见绘制、定位和尺寸调整功能的便捷组件。
- [OverflowBox]，一个对子组件施加与父组件传下来的约束不同的组件，可能允许子组件溢出父组件。
- [ConstraintsTransformBox]，一个使用变换后的 [BoxConstraints] 来设置子组件尺寸的组件，在调试模式下如果子组件溢出会显示警告。

## 构造函数

### new

```dart
const UnconstrainedBox({
  Key? key,
  Widget? child,
  TextDirection? textDirection,
  AlignmentGeometry alignment = Alignment.center,
  Axis? constrainedAxis,
  Clip clipBehavior = Clip.none,
})
```

创建一个不对其子组件施加任何约束、使其能以"自然"尺寸渲染的组件。如果子组件溢出了父组件的约束，调试模式下会给出警告。

## 实例属性

### alignment

布局子组件时使用的对齐方式。

如果该值是 [AlignmentDirectional]，那么 [textDirection] 不能为空。

另请参阅：

- [Alignment]，用于非 [Directionality] 感知的对齐方式。
- [AlignmentDirectional]，用于 [Directionality] 感知的对齐方式。

### child

组件树中位于该组件之下的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.none]。

### constrainedAxis

需要保留约束的轴（如果有的话）。

如果未设置，或设为 null（默认值），则两个轴都不会保留约束。如果设为 [Axis.vertical]，则垂直方向的约束会被保留；如果设为 [Axis.horizontal]，则水平方向的约束会被保留。

### textDirection

当 [alignment] 是 [AlignmentDirectional] 时，用于解析该 alignment 的文本方向。
