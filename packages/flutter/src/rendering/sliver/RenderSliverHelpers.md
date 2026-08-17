---
title: RenderSliverHelpers
slug: RenderSliverHelpers-mixin
---

供 [RenderSliver] 子类混入的 mixin，提供了一些实用函数。

## 实例方法

### applyPaintTransformForBoxChild

```dart
void applyPaintTransformForBoxChild(
  RenderBox child,
  Matrix4 transform,
)
```

供 [applyPaintTransform] 使用的实用函数，用于子级是 [RenderBox] 组件的情况。

此函数将该子级对应的 [childMainAxisPosition] 和 [childCrossAxisPosition] 所返回的值转换为一次平移，然后将其应用到给定的矩阵上。

对不可见的子级调用此方法是无效的。

### hitTestBoxChild

```dart
bool hitTestBoxChild(
  BoxHitTestResult result,
  RenderBox child, {
  required double mainAxisPosition,
  required double crossAxisPosition,
})
```

供 [hitTestChildren] 使用的实用函数，用于子级是 [RenderBox] 组件的情况。

此函数负责将位置从 sliver 坐标系转换到 [RenderBox] 使用的笛卡尔坐标系。

此函数依赖 [childMainAxisPosition] 来确定该子级的位置。

对不可见的子级调用此方法是无效的。
