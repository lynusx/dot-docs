---
title: PredictiveBackEvent
slug: PredictiveBackEvent-class
---

用于在 Android 上上报手势返回进度的对象。

保存了触摸事件、滑动方向以及预测式返回动画应遵循的动画进度等信息。

## 构造函数

### _

```dart
const PredictiveBackEvent._({
  required Offset? touchOffset,
  required double progress,
  required SwipeEdge swipeEdge,
})
```

创建一个新的 [PredictiveBackEvent] 实例。

### fromMap

```dart
PredictiveBackEvent.fromMap(Map<String?, Object?> map)
```

从一个 Map 创建 [PredictiveBackEvent]，通常用于转换从平台通道接收到的数据。

## 实例属性

### isButtonEvent

无设置器
指示该事件是否由系统返回按钮的按下触发。

对于预测式返回手势，返回 false。

### progress

返回一个介于 0.0 到 1.0 之间的值，表示返回手势已经进行到什么程度。

此值由触摸点的水平位置驱动，应作为预测式返回动画的定位分数使用。具体来说：

- 当触摸位于屏幕起始边缘（左侧或右侧）时，进度值为 0.0，动画应定位到其起始状态。
- 当触摸位于屏幕相对的一侧时，进度值约为 1.0，动画应定位到其结束状态。确切的结束值可能因屏幕尺寸而异。

手势被取消后，进度值会继续更新，逐渐动画回到 0.0，直到取消动画完成为止。

中间位置根据距起始边缘的水平距离进行线性插值，当该距离超过系统级阈值时，会平滑地钳制到 1.0。

### swipeEdge

滑动手势开始的屏幕边缘。

### touchOffset

触摸点的全局位置，类型为 `Offset`；如果事件由按钮按下触发，则为 `null`。

此属性表示触发或参与该返回手势的触摸位置。当为 `null` 时，表示该手势并非由触摸事件启动，例如在带硬件按钮的设备上按下返回按钮的情况。
