---
title: FittedBox
slug: FittedBox-class
---

根据 [fit] 在自身范围内缩放并定位其子组件。

{@youtube 560 315 https://www.youtube.com/watch?v=T4Uehk3_wlY}

{@tool dartpad}
在这个示例中，[Placeholder] 被拉伸以填满整个 [Container]。尝试改变 fit 类型，看看它对 [Placeholder] 布局的影响。

** See code in examples/api/lib/widgets/basic/fitted_box.0.dart **
{@end-tool}

另请参阅：

- [Transform]，它会在绘制时为其子组件应用任意的变换。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const FittedBox({
  Key? key,
  BoxFit fit = BoxFit.contain,
  AlignmentGeometry alignment = Alignment.center,
  Clip clipBehavior = Clip.none,
  Widget? child,
})
```

创建一个根据 [fit] 在自身范围内缩放并定位其子组件的组件。

## 实例属性

### alignment

如何在父组件的边界内对齐子组件。

对齐值为 (-1.0, -1.0) 时，子组件对齐到父组件边界的左上角。对齐值为 (1.0, 0.0) 时，子组件对齐到父组件边界右边缘的中点。

默认为 [Alignment.center]。

另请参阅：

- [Alignment]，一个包含便捷常量、通常用于指定 [AlignmentGeometry] 的类。
- [AlignmentDirectional]，类似于 [Alignment]，用于指定相对于文本方向的对齐方式。

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.none]。

### fit

如何将子组件内接到布局期间分配的空间中。
