---
title: FramePhase
slug: FramePhase-enum
---

一帧生命周期中的几个重要时间点。

[FrameTiming] 会为性能分析记录每个阶段的时间戳。

## 枚举值

### vsyncStart

操作系统给出的 vsync 信号的时间戳。

另请参阅 [FrameTiming.vsyncOverhead]。

### buildStart

UI 线程开始构建一帧的时间。

另请参阅 [FrameTiming.buildDuration]。

### buildFinish

UI 线程完成构建一帧的时间。

另请参阅 [FrameTiming.buildDuration]。

### rasterStart

光栅线程开始对一帧进行栅格化的时间。

另请参阅 [FrameTiming.rasterDuration]。

### rasterFinish

光栅线程完成对一帧栅格化的时间。

另请参阅 [FrameTiming.rasterDuration]。

### rasterFinishWallTime

光栅线程以真实时间（wall-time）表示完成一帧栅格化的时间。

这有助于将栅格化完成时间与系统时钟对应起来，以便与其他性能分析工具集成。
