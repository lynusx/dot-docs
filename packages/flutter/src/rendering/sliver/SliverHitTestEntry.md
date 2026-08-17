---
title: SliverHitTestEntry
slug: SliverHitTestEntry-class
---

供 [RenderSliver] 使用的命中测试条目。

此命中测试条目所使用的坐标系相对于目标 sliver 的 [AxisDirection]。

## 构造函数

### new

```dart
SliverHitTestEntry(
  T target, {
  required double mainAxisPosition,
  required double crossAxisPosition,
})
```

创建一个 sliver 命中测试条目。

## 实例属性

### crossAxisPosition

到命中点在与 [SliverConstraints.axis] 相反的轴上的距离。

如果交叉轴是水平方向（即 [SliverConstraints.axisDirection] 为 [AxisDirection.down] 或 [AxisDirection.up]），那么 [crossAxisPosition] 是从该 sliver 左边缘算起的距离。如果交叉轴是垂直方向（即 [SliverConstraints.axisDirection] 为 [AxisDirection.right] 或 [AxisDirection.left]），那么 [crossAxisPosition] 是从该 sliver 顶边缘算起的距离。

此值始终是从父级左侧或顶部算起的距离，而不是从右侧或底部算起的距离。

### mainAxisPosition

沿 [AxisDirection] 方向，从该 sliver 已绘制区域边缘（由 [SliverConstraints.scrollOffset] 给出）到命中点的距离。这个方向可能不太符合直觉，例如在 [AxisDirection.up] 的情况下，这是从该 sliver 已绘制区域 _底部_ 算起的距离。
