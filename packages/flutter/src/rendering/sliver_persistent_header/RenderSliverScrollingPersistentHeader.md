---
title: RenderSliverScrollingPersistentHeader
slug: RenderSliverScrollingPersistentHeader-class
---

拥有一个 [RenderBox] 子组件的 sliver，该子组件正常滚动，但当它到达视口的前缘（通常是顶部）时，会先收缩至最小尺寸，然后再继续滚动。

此 sliver 不会主动避免与其他内容重叠。

## 构造函数

### new

```dart
RenderSliverScrollingPersistentHeader({
  RenderBox? child,
  OverScrollHeaderStretchConfiguration? stretchConfiguration,
})
```

创建一个 sliver，当它到达视口起始位置时收缩，随后滚出视口。

## 实例方法

### updateGeometry

```dart
double updateGeometry()
```

更新 [geometry]，并返回 [childMainAxisPosition] 的新值。

此方法由 [performLayout] 使用。
