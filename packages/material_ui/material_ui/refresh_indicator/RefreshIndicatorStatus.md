---
title: RefreshIndicatorStatus
slug: RefreshIndicatorStatus-enum
---

表示 Material `RefreshIndicator` 的当前状态。

## 枚举值

### drag

指针已按下。

### armed

已拖动到足够远的距离，抬起事件将触发运行 onRefresh 回调。

### snap

正在动画过渡到指示器最终的 "displacement" 位置。

### refresh

正在运行刷新回调。

### done

刷新完成后，正在执行指示器的淡出动画。

### canceled

未触发（arm）时，正在执行指示器的淡出动画。
