---
title: FractionallySizedBox
slug: FractionallySizedBox-class
---

一个将子组件调整为总可用空间某一比例的组件。关于布局算法的更多细节，请参阅 [RenderFractionallySizedOverflowBox]。

{@youtube 560 315 https://www.youtube.com/watch?v=PEsY654EGZ0}

{@tool dartpad}
本示例展示了一个 [FractionallySizedBox]，其唯一的子组件根据 width 和 height 因子参数占该盒子大小的 50%，并通过 alignment 参数在该盒子内居中。

** See code in examples/api/lib/widgets/basic/fractionally_sized_box.0.dart **
{@end-tool}

另请参阅：

- [Align]，它根据子组件的大小调整自身大小，并根据 [Alignment] 值定位子组件。
- [OverflowBox]，一个为其子组件施加与父组件不同的约束、从而可能允许子组件溢出父组件的组件。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const FractionallySizedBox({
  Key? key,
  AlignmentGeometry alignment = Alignment.center,
  double? widthFactor,
  double? heightFactor,
  Widget? child,
})
```

创建一个将子组件调整为总可用空间某一比例的组件。

如果 [widthFactor] 和 [heightFactor] 参数非 null，则必须为非负数。

## 实例属性

### alignment

{@template flutter.widgets.basic.fractionallySizedBox.alignment}
如何对齐子组件。

alignment 的 x 和 y 值分别控制水平和垂直方向的对齐方式。x 值为 -1.0 表示子组件的左边缘与父组件的左边缘对齐，而 x 值为 1.0 表示子组件的右边缘与父组件的右边缘对齐。其他值按线性方式进行插值（和外插）。例如，值为 0.0 表示子组件的中心与父组件的中心对齐。

默认为 [Alignment.center]。

另请参阅：

- [Alignment]，一个包含便捷常量、通常用于指定 [AlignmentGeometry] 的类。
- [AlignmentDirectional]，类似于 [Alignment]，用于指定相对于文本方向的对齐方式。
  {@endtemplate}

### heightFactor

{@template flutter.widgets.basic.fractionallySizedBox.heightFactor}
如果非 null，表示分配给子组件的传入高度所占的比例。

如果非 null，子组件会被赋予一个紧约束的高度，其值为传入的最大高度约束乘以该因子。

如果为 null，传入的高度约束会原样传递给子组件。
{@endtemplate}

### widthFactor

{@template flutter.widgets.basic.fractionallySizedBox.widthFactor}
如果非 null，表示分配给子组件的传入宽度所占的比例。

如果非 null，子组件会被赋予一个紧约束的宽度，其值为传入的最大宽度约束乘以该因子。

如果为 null，传入的宽度约束会原样传递给子组件。
{@endtemplate}
