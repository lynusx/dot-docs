---
title: RenderNestedScrollViewViewport
slug: RenderNestedScrollViewViewport-class
---

[NestedScrollView] 所使用的 [RenderViewport] 变体。

该视口持有一个 [SliverOverlapAbsorberHandle]，并会在每次需要重新计算布局时（例如被滚动时）通知它。

## 构造函数

### new

```dart
RenderNestedScrollViewViewport({
  AxisDirection axisDirection,
  required AxisDirection crossAxisDirection,
  required ViewportOffset offset,
  double anchor,
  List<RenderSliver>? children,
  RenderSliver? center,
  required SliverOverlapAbsorberHandle handle,
  Clip clipBehavior,
})
```

创建一个带有 [SliverOverlapAbsorberHandle] 的 [RenderViewport] 变体。

## 实例属性

### handle

无 setter
调用 [markNeedsLayout] 时需要通知的对象。

### handle

设置该属性会触发对新对象的通知。
