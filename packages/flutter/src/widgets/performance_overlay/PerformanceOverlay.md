---
title: PerformanceOverlay
slug: PerformanceOverlay-class
---

显示性能统计信息。

该浮层展示两组时间序列。第一组展示的是本线程生成每一帧所需的时间。第二组展示的是光栅化线程（raster thread，即以前所称的 GPU 线程）生成每一帧所需的时间。理想情况下，这两个数值都应小于应用运行所在硬件的总帧预算。例如，如果硬件屏幕的刷新率为 60 Hz，那么每个线程理想情况下生成每一帧应耗时少于 16 毫秒。这种理想状态由每个线程对应的绿色竖线表示；否则，性能浮层会显示一条红色竖线。

显示性能浮层最简单的方式，是将 [MaterialApp.showPerformanceOverlay] 或 [WidgetsApp.showPerformanceOverlay] 设为 true。

## 构造函数

### new

```dart
const PerformanceOverlay({Key? key, int optionsMask = 0})
```

创建一个只显示特定统计信息的性能浮层。该掩码（mask）通过将 1 左移要启用的特定 [PerformanceOverlayOption] 的索引位数得到。

### allEnabled

```dart
PerformanceOverlay.allEnabled({Key? key})
```

创建一个显示所有可用统计信息的性能浮层。

## 实例属性

### optionsMask

该掩码通过将 1 左移要启用的特定 [PerformanceOverlayOption] 的索引位数得到。
