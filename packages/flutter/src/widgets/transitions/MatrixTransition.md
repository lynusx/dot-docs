---
title: MatrixTransition
slug: MatrixTransition-class
---

对经过变换的组件的 [Matrix4] 做动画。

[onTransform] 回调根据动画值计算出 [Matrix4]，每当 [animation] 的值发生变化时都会被调用。

{@tool dartpad}
以下示例实现了一个 [MatrixTransition]，效果为绕 Y 轴旋转，并带有 3D 透视倾斜。

** See code in examples/api/lib/widgets/transitions/matrix_transition.0.dart **
{@end-tool}

另请参阅：

- [ScaleTransition]：通过提供一个沿 X、Y 轴缩放的矩阵，对组件的缩放做动画。
- [RotationTransition]：通过提供一个沿 Z 轴旋转的矩阵，对组件的旋转做动画。

## 构造函数

### new

```dart
const MatrixTransition({
  Key? key,
  required Animation<double> animation,
  required TransformCallback onTransform,
  Alignment alignment = Alignment.center,
  FilterQuality? filterQuality,
  Widget? child,
})
```

创建一个矩阵过渡效果。

[alignment] 参数默认为 [Alignment.center]。

## 实例属性

### alignment

变换所在坐标系原点相对于盒子尺寸的对齐方式。

例如，要将变换的原点设置为底部居中，可以使用对齐值 (0.0, 1.0)。

### animation

无 setter
控制子组件矩阵的动画。

该矩阵会通过 [onTransform] 回调根据动画值计算得出。

### child

该组件在组件树中的下级组件。

{@macro flutter.widgets.ProxyWidget.child}

### filterQuality

以位图操作方式应用该变换时所使用的过滤质量。

当动画停止时（处于 [AnimationStatus.dismissed] 或 [AnimationStatus.completed] 状态），过滤质量参数会被忽略。

{@macro flutter.widgets.Transform.optional.FilterQuality}

### onTransform

根据 [animation] 计算 [Matrix4] 的回调。每当 [animation] 的值发生变化时都会被调用。
