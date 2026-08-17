---
title: RenderPerformanceOverlay
slug: RenderPerformanceOverlay-class
---

显示性能统计信息。

叠加层显示两组时间序列。第一组显示在当前线程上生成每一帧所需的时间。第二组显示在光栅线程（raster thread，曾称为 GPU 线程）上生成每一帧所需的时间。理想情况下，这两个值都应小于应用运行所在硬件的总帧预算。例如，如果硬件屏幕以 60 Hz 刷新，那么理想情况下每个线程生成每一帧所花费的时间应小于 16 ms。这种理想状态由每个线程对应的绿色竖线表示，否则性能叠加层会显示红色竖线。

显示性能叠加层最简单的方式是将 [MaterialApp.showPerformanceOverlay] 或 [WidgetsApp.showPerformanceOverlay] 设置为 true。

## 构造函数

### new

```dart
RenderPerformanceOverlay({int optionsMask = 0})
```

创建一个性能叠加层渲染对象。

## 实例属性

### optionsMask

无设置器（setter）
此掩码（mask）的创建方式是将 1 左移要启用的特定 [PerformanceOverlayOption] 的索引位数。
