---
title: PerformanceOverlayLayer
slug: PerformanceOverlayLayer-class
---

一个向合成器指示应在其中显示某些性能统计信息的图层。

性能叠加层始终是图层树中的叶子节点。

## 构造函数

### new

```dart
PerformanceOverlayLayer({
  required Rect overlayRect,
  required int optionsMask,
})
```

创建一个显示性能叠加层的图层。

## 实例属性

### optionsMask

该掩码是通过将 1 左移指定 [PerformanceOverlayOption] 的索引位数来创建的，以启用对应选项。

### overlayRect

no setter
该叠加层在此图层坐标系中应占据的矩形。

此属性发生变化后，必须显式地重新合成场景（如 [Layer] 中所述）。
