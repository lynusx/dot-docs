---
title: RotationTransition
slug: RotationTransition-class
---

对组件的旋转做动画。

下图展示了 [RotationTransition] 组件的效果，其 [turns] 由设置为 [Curves.elasticOut] 的 [CurvedAnimation] 驱动：
{@animation 300 378 https://flutter.github.io/assets-for-api-docs/assets/widgets/rotation_transition.mp4}

{@tool dartpad}
以下代码实现了上面视频中展示的 [RotationTransition]：

** See code in examples/api/lib/widgets/transitions/rotation_transition.0.dart **
{@end-tool}

另请参阅：

- [ScaleTransition]：对经过变换的组件的缩放做动画的组件。
- [SizeTransition]：对自身尺寸做动画，并对子组件进行裁剪和对齐的组件。

## 构造函数

### new

```dart
const RotationTransition({
  Key? key,
  required Animation<double> turns,
  Alignment alignment = Alignment.center,
  FilterQuality? filterQuality,
  Widget? child,
})
```

创建一个旋转过渡效果。

## 实例属性

### turns

无 setter
控制子组件旋转的动画。
