---
title: positionDependentBox
slug: positionDependentBox-function
---

```dart
Offset positionDependentBox({
  required Size size,
  required Size childSize,
  required Offset target,
  required bool preferBelow,
  double verticalOffset = 0.0,
  double margin = 10.0,
})
```

在一个容器盒子内，将子盒子定位于目标点的上方或下方。

容器的尺寸由 `size` 描述。

目标点由 `target` 指定，作为相对于容器左上角的偏移量。

子盒子的尺寸由 `childSize` 给出。

返回值是建议的偏移量，即从容器盒子左上角到子盒子左上角的建议距离。

如果 `preferBelow` 为 false，建议的位置将在目标点上方；如果为 true，则在目标点下方——除非该偏好方向放不下，而另一侧放得下。

建议的位置会使子盒子距目标点最近的一侧与目标点相距 `verticalOffset`（即便在该约束下无法放下也是如此）。

建议的位置至少会与容器边缘保持 `margin` 的距离。如果可能，子盒子会被定位为其中心与目标点对齐；如果在给定 margin 的情况下子盒子无法在水平方向上容纳于容器内，则子盒子会在容器内居中显示。

[Tooltip] 使用此函数来相对于其父组件定位提示框。
</content>
