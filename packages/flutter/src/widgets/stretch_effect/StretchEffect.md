---
title: StretchEffect
slug: StretchEffect-class
---

一个对其子组件应用拉伸视觉效果的组件。

当支持基于着色器的效果时，该效果会复现原生 Android 的拉伸过度滚动效果；否则，会使用矩阵变换提供一种近似效果。

由 [StretchingOverscrollIndicator] 组件使用。

## 构造函数

### new

```dart
const StretchEffect({
  Key? key,
  double stretchStrength = 0.0,
  required Axis axis,
  required Widget child,
})
```

创建一个 [StretchEffect] 组件，当用户水平或垂直方向过度滚动时应用拉伸效果。

[stretchStrength] 控制拉伸效果的强度，取值必须介于 -1.0 到 1.0 之间。

## 实例属性

### axis

应用拉伸过度滚动效果所沿的轴。

决定了拉伸的方向，是水平还是垂直。

### child

拉伸过度滚动效果所应用的子组件。

### stretchStrength

拉伸效果所应用的过度滚动强度。

取值应介于 -1.0 到 1.0 之间（含边界值）。

对于水平轴：

- 正值表示从左向右施加拉力/拉伸，1.0 表示向右的最大拉伸幅度。
- 负值表示从右向左施加拉力/拉伸，-1.0 表示向左的最大拉伸幅度。

对于垂直轴：

- 正值表示从上向下施加拉力/拉伸，1.0 表示向下的最大拉伸幅度。
- 负值表示从下向上施加拉力/拉伸，-1.0 表示向上的最大拉伸幅度。

{@tool snippet}
本示例展示了如何设置水平拉伸强度以实现向右拉伸。

```dart
const StretchEffect(
  stretchStrength: 0.5,
  axis: Axis.horizontal,
  child: Text('Hello, World!'),
);
```

{@end-tool}
