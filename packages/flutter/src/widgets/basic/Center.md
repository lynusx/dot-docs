---
title: Center
slug: Center-class
---

一个将子组件在自身范围内居中的组件。

如果该组件的尺寸受到约束，且 [widthFactor] 和 [heightFactor] 均为 null，那么它会尽可能地大。如果某个维度不受约束，且对应的尺寸因子为 null，那么该组件在该维度上会与子组件大小一致。如果某个尺寸因子不为 null，那么该组件在对应维度上的尺寸就是子组件该维度尺寸与该因子的乘积。例如，如果 widthFactor 为 2.0，那么该组件的宽度将始终是其子组件宽度的两倍。

另请参阅：

- [Align]，它可以让你在自身范围内任意定位子组件，而不仅仅是居中。
- [Row]，一个将其子组件在水平方向排列显示的组件。
- [Column]，一个将其子组件在垂直方向排列显示的组件。
- [Container]，一个组合了常见绘制、定位和调整大小功能的便捷组件。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const Center({
  Key? key,
  double? widthFactor,
  double? heightFactor,
  Widget? child,
})
```

创建一个将子组件居中的组件。
