---
title: PerformanceOverlayOption
slug: PerformanceOverlayOption-enum
---

这些选项用于控制性能叠加层是否显示合成器（compositor）的某些方面信息。

## 枚举值

### displayRasterizerStatistics

显示上一帧渲染所用的帧时间和 FPS。此字段每帧都会更新。

这是光栅化器（rasterizer）尝试将从组件获取的层树（layer tree）转换为 OpenGL 命令，并尝试将其刷新到屏幕上所花费的时间。当此步骤所花费的总时间超过帧时间片时，就会丢帧。

### visualizeRasterizerStatistics

以图表形式显示光栅化器帧时间随一段时间的变化情况。图表的 y 轴表示光栅化器所花费的总时间占总帧时间片的比例。当柱状条变红时，表示丢帧。

### displayEngineStatistics

显示界面为光栅化器（其行为如上所述）构建可供其消费的层树所需的帧时间和 FPS。

这包括所有布局、动画等操作。当此步骤所花费的总时间超过帧时间片时，就会丢帧。

### visualizeEngineStatistics

以图表形式显示引擎帧时间随一段时间的变化情况。图表的 y 轴表示引擎所花费的总时间占总帧时间片的比例。当柱状条变红时，表示丢帧。
