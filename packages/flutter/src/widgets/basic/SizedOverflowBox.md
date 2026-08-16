---
title: SizedOverflowBox
slug: SizedOverflowBox-class
---

一个尺寸固定，但会将原始约束原样传递给子组件的组件，子组件因此可能会溢出。

另请参阅：

- [OverflowBox]，一个对子组件施加与父组件传下来的约束不同的组件，可能允许子组件溢出父组件。
- [ConstrainedBox]，一个对子组件施加额外约束的组件。
- [UnconstrainedBox]，一个尝试让子组件不受约束进行绘制的容器。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const SizedOverflowBox({
  Key? key,
  required Size size,
  AlignmentGeometry alignment = Alignment.center,
  Widget? child,
})
```

创建一个具有给定尺寸、且允许子组件溢出的组件。

## 实例属性

### alignment

如何对齐子组件。

alignment 的 x 值和 y 值分别控制水平和垂直方向的对齐。x 值为 -1.0 表示子组件的左边缘与父组件的左边缘对齐，而 x 值为 1.0 表示子组件的右边缘与父组件的右边缘对齐。其他值会线性插值（以及外推）。例如，值为 0.0 表示子组件的中心与父组件的中心对齐。

默认为 [Alignment.center]。

另请参阅：

- [Alignment]，一个提供便捷常量的类，通常用于指定 [AlignmentGeometry]。
- [AlignmentDirectional]，与 [Alignment] 类似，但用于指定相对文本方向的对齐方式。

### size

该组件尝试达到的尺寸。
