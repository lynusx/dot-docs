---
title: ScrollDragController
slug: ScrollDragController-class
---

随用户手指在屏幕上拖动而滚动某个滚动视图。

另请参阅：

- [DragScrollActivity]：拖动进行期间滚动视图所处的活动状态。

## 构造函数

### new

```dart
ScrollDragController({
  required ScrollActivityDelegate delegate,
  required DragStartDetails details,
  VoidCallback? onDragCanceled,
  double? carriedVelocity,
  double? motionStartDistanceThreshold,
})
```

创建一个随用户手指在屏幕上拖动而滚动某个滚动视图的对象。

## 静态属性

### momentumRetainStationaryDurationThreshold

拖动过程中，指针更新事件连续保持静止状态的最长时间间隔，超过该间隔就会丢失来自先前滚动活动所携带的动量。

### momentumRetainVelocityThresholdFactor

在拖动结束时应用 [carriedVelocity] 所需的最小速度，以系数形式表示。例如 [carriedVelocity] 为 2000 时，需要至少 1000 的速度才能同时应用该 [carriedVelocity]。如果速度未达到该阈值，[carriedVelocity] 将被丢弃。该值是通过 scroll_overlay 平台测试目测确定的。

### motionStoppedDurationThreshold

拖动过程中，指针更新事件连续保持静止状态的最长时间间隔，超过该间隔就需要突破 [motionStartDistanceThreshold] 才能重新开始运动。

## 实例属性

### carriedVelocity

该拖动开始时，来自先前 [ScrollActivity] 所携带的速度。

### delegate

无 setter
在用户拖动时驱动滚动视图的对象。

### lastDetails

无 setter
最近观测到的 [DragStartDetails]、[DragUpdateDetails] 或 [DragEndDetails] 对象。

### motionStartDistanceThreshold

每次滚动停止后，拖动需要在任一方向上移动多少像素才能重新开始滚动运动。

### onDragCanceled

在调用 [dispose] 时被调用。

## 实例方法

### dispose

```dart
void dispose()
```

当 delegate 不再向该对象发送事件时调用。

### updateDelegate

```dart
void updateDelegate(ScrollActivityDelegate value)
```

更新该控制器与 [ScrollActivityDelegate] 的关联。

只应在某个控制器从一个失效（或即将失效）的 [ScrollActivityDelegate] 对象转移到新对象时调用此方法。
