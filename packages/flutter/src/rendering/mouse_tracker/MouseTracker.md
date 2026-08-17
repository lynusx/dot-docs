---
title: MouseTracker
slug: MouseTracker-class
---

跟踪鼠标设备与标注（annotation）之间的关系，并据此触发鼠标事件和光标变化。

[MouseTracker] 跟踪鼠标设备与 [MouseTrackerAnnotation] 之间的关系，通过 [updateWithEvent] 和 [updateAllDevices] 获得通知。每次更新时，[MouseTracker] 会在适用的情况下触发以下变化：

- 分发与鼠标相关的指针事件（指针进入、悬停和退出）。
- 更改鼠标光标。
- 当 [mouseIsConnected] 发生变化时发出通知。

此类是一个 [ChangeNotifier]，当 [mouseIsConnected] 的值发生变化时会通知其监听器。

[MouseTracker] 的实例由全局单例 [RendererBinding] 持有。

## 构造函数

### new

```dart
MouseTracker(MouseTrackerHitTest hitTestInView)
```

创建一个鼠标跟踪器。

`hitTestInView` 用于在指定视图中查找给定位置上的渲染对象，通常由 [RendererBinding] 提供。

## 实例属性

### mouseIsConnected

无设置器
是否至少有一个鼠标已连接并产生过事件。

## 实例方法

### debugDeviceActiveCursor

```dart
MouseCursor? debugDeviceActiveCursor(int device)
```

返回某个设备当前生效的鼠标光标。

返回值是最后一个在此设备上被激活的 [MouseCursor]，即使该次激活失败也是如此。

此函数仅在启用断言时生效。在发布构建中，它始终返回 null。

### updateAllDevices

```dart
void updateAllDevices()
```

为所有已检测到的设备执行一次设备更新。

[updateAllDevices] 通常在帧后阶段被调用，表示一帧已经过去，所有对象都可能已经移动。对于每个已连接的设备，[updateAllDevices] 会在该设备最后已知的位置进行命中测试，并检查是否需要进行必要的更改。

[updateAllDevices] 是更新鼠标状态的两种方式之一，另一种是 [updateWithEvent]。

### updateWithEvent

```dart
void updateWithEvent(
  PointerEvent event,
  HitTestResult? hitTestResult,
)
```

根据给定的新事件，为某一个设备执行设备更新。

[updateWithEvent] 通常在处理指针事件时由 [RendererBinding] 调用。所有指针事件都应调用此方法，并由 [MouseTracker] 过滤出需要响应的事件。

`hitTestResult` 是一项可选的优化，指的是 [RendererBinding] 已为其他手势执行过的命中测试结果。它可以为 null；但当它不为 null 时，应与直接调用构造函数中给定的 `hitTestInView` 得到的结果完全一致（也就是说，对于 [PointerMoveEvent] 不应使用缓存结果）。

[updateWithEvent] 是更新鼠标状态的两种方式之一，另一种是 [updateAllDevices]。
