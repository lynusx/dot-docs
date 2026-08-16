---
title: DiagonalDragBehavior
slug: DiagonalDragBehavior-enum
---

指定如何配置 [TwoDimensionalScrollable] 的 [DragGestureRecognizer]。

## 枚举值

### none

此行为不允许任何对角线滚动。

沿某一方向的拖拽手势会锁定输入轴，直到该手势结束。

### weightedEvent

此行为仅允许按每次手势事件的加权比例进行对角线滚动。

也就是说，在首次评估拖拽手势之后，基于 [kTouchSlop] 得出的加权结果会一直保持有效，直到该手势结束。

### weightedContinuous

此行为仅允许按整个手势事件过程中持续评估得出的加权比例进行对角线滚动。

也就是说，在拖拽手势的每次更新中，只要超过 [kTouchSlop]，就允许沿该滚动轴进行对角线滚动。

### free

此行为在拖拽时允许朝任意方向自由移动。
