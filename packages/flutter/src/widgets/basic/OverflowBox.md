---
title: OverflowBox
slug: OverflowBox-class
---

一个为其子组件施加不同于父组件传入约束的组件，可能允许子组件溢出父组件。

{@tool dartpad}
本示例展示了如何使用 [OverflowBox]，以及它的效果。

** See code in examples/api/lib/widgets/basic/overflowbox.0.dart **
{@end-tool}

另请参阅：

- 关于 [OverflowBox] 渲染方式的细节，请参阅 [RenderConstrainedOverflowBox]。
- [SizedOverflowBox]，一个具有特定大小、但会将其原始约束传递给子组件（子组件因此可能溢出）的组件。
- [ConstrainedBox]，一个为其子组件施加额外约束的组件。
- [UnconstrainedBox]，一个尝试让其子组件在不受约束的情况下绘制的容器。
- [SizedBox]，一个具有指定大小的盒子。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const OverflowBox({
  Key? key,
  AlignmentGeometry alignment = Alignment.center,
  double? minWidth,
  double? maxWidth,
  double? minHeight,
  double? maxHeight,
  OverflowBoxFit fit = OverflowBoxFit.max,
  Widget? child,
})
```

创建一个允许其子组件溢出自身的组件。

## 实例属性

### alignment

如何对齐子组件。

alignment 的 x 和 y 值分别控制水平和垂直方向的对齐方式。x 值为 -1.0 表示子组件的左边缘与父组件的左边缘对齐，而 x 值为 1.0 表示子组件的右边缘与父组件的右边缘对齐。其他值按线性方式进行插值（和外插）。例如，值为 0.0 表示子组件的中心与父组件的中心对齐。

默认为 [Alignment.center]。

另请参阅：

- [Alignment]，一个包含便捷常量、通常用于指定 [AlignmentGeometry] 的类。
- [AlignmentDirectional]，类似于 [Alignment]，用于指定相对于文本方向的对齐方式。

### fit

调整渲染对象大小的方式。

这仅在子组件实际未溢出的场景下才会产生影响。如果设为 [OverflowBoxFit.deferToChild]，渲染对象会在父组件约束范围内将自身调整为与子组件大小一致；如果没有设置子组件，则会尽可能小（在父组件允许的范围内）。如果设为 [OverflowBoxFit.max]（默认值），渲染对象会调整为父组件允许的最大尺寸。

### maxHeight

给子组件的最大高度约束。将其设为 null（默认值）则改为使用父组件的约束。

### maxWidth

给子组件的最大宽度约束。将其设为 null（默认值）则改为使用父组件的约束。

### minHeight

给子组件的最小高度约束。将其设为 null（默认值）则改为使用父组件的约束。

### minWidth

给子组件的最小宽度约束。将其设为 null（默认值）则改为使用父组件的约束。
