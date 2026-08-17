---
title: RenderConstraintsTransformBox
slug: RenderConstraintsTransformBox-class
---

一个 [RenderBox]，它对自身的约束应用任意变换，并使用变换后得到的 [BoxConstraints] 调整子组件的尺寸，可选择裁剪，或将溢出视为错误。

此 [RenderBox] 使用通过对该 [RenderBox] 自身的 [constraints] 应用 [constraintsTransform] 所创建的 [BoxConstraints] 来调整子组件的尺寸。此后，该盒子会在自身约束的限制范围内尝试采用相同的尺寸。如果最终尺寸不同，它会根据 [alignment] 对齐子组件。如果该盒子无法扩展到足以容纳整个子组件的尺寸，并且 [clipBehavior] 不为 [Clip.none]，则子组件会被裁剪。

在调试模式下，如果 [clipBehavior] 为 [Clip.none] 且子组件溢出容器，控制台会打印一条警告，并且在发生溢出的位置会出现黑黄相间的条纹区域。

当 [child] 为 null 时，此 [RenderBox] 会采用尽可能小的尺寸，且永远不会溢出。

此 [RenderBox] 可用于确保遵循 [child] 的部分自然尺寸，否则会在开发过程中及早发出警告。例如，如果 [child] 需要一个最小高度才能完整显示其内容，可以将 [constraintsTransform] 设置为一个函数，用于从传入的 [BoxConstraints] 中移除 `maxHeight` 约束，这样一来，如果父级 [RenderObject] 未能提供足够的垂直空间，调试模式下就会显示警告，同时仍允许 [child] 在垂直方向上增长。

另请参阅：

- [ConstraintsTransformBox]，使用此 [RenderObject] 并公开相同功能的组件。
- [RenderConstrainedBox]，渲染一个对其子组件施加约束的盒子。
- [RenderConstrainedOverflowBox]，渲染一个盒子，它对子组件施加的约束不同于从父级获得的约束，可能允许子组件溢出父级。
- [RenderConstraintsTransformBox]，一个渲染对象，它会先对约束应用任意变换，再用新约束调整子组件的尺寸，并将任何溢出视为错误。

## 构造函数

### new

```dart
RenderConstraintsTransformBox({
  required AlignmentGeometry alignment,
  required TextDirection? textDirection,
  required BoxConstraintsTransform constraintsTransform,
  RenderBox? child,
  Clip clipBehavior = Clip.none,
})
```

创建一个 [RenderBox]，它将自身尺寸调整为与子组件一致，并在将 [constraints] 向下传递给该子组件之前对其进行修改。

## 实例属性

### clipBehavior

无设置器（setter）
{@macro flutter.material.Material.clipBehavior}

{@macro flutter.widgets.ConstraintsTransformBox.clipBehavior}

默认值为 [Clip.none]。

### constraintsTransform

无设置器（setter）
{@macro flutter.widgets.constraintsTransform}
