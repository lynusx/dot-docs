---
title: NestedScrollViewViewport
slug: NestedScrollViewViewport-class
---

[NestedScrollView] 所使用的 [Viewport] 变体。

该视口持有一个 [SliverOverlapAbsorberHandle]，并会在每次需要重新计算布局时（例如被滚动时）通知它。

## 构造函数

### new

```dart
NestedScrollViewViewport({
  Key? key,
  AxisDirection axisDirection,
  AxisDirection? crossAxisDirection,
  double anchor,
  required ViewportOffset offset,
  Key? center,
  List<Widget> slivers,
  required SliverOverlapAbsorberHandle handle,
  Clip clipBehavior,
})
```

创建一个带有 [SliverOverlapAbsorberHandle] 的 [Viewport] 变体。

## 实例属性

### handle

提供给该 injector 数据的 [SliverOverlapAbsorber] 所对应的 handle。
