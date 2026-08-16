---
title: MultiDragPointerState
slug: MultiDragPointerState-class
---

[MultiDragGestureRecognizer] 中每个指针各自的状态。

[MultiDragGestureRecognizer] 分别追踪每个指针。每个指针的状态都是 [MultiDragPointerState] 的一个子类。

## 构造函数

### new

```dart
MultiDragPointerState(
  Offset initialPosition,
  PointerDeviceKind kind,
  DeviceGestureSettings? gestureSettings,
)
```

为 [MultiDragGestureRecognizer] 创建每个指针各自的状态。

## 实例属性

### gestureSettings

设备特定的手势配置，应优先于框架常量使用。

这些设置通常从 [MediaQuery] 获取。

### initialPosition

指针接触屏幕那一刻的全局坐标。

### kind

执行该多指拖动手势的指针类型。

子类可用它来确定合适的命中容差（hit slop）等内容。

### pendingDelta

无设置器
指针相对于上次报告给客户端的位置的偏移量。

指针接触屏幕后，可能会先移动一段距离，之后这段移动才会被识别为拖动。此字段会累积这段移动量，以便在拖动开始后将其报告给客户端。

## 实例方法

### accepted

```dart
void accepted(GestureMultiDragStartCallback starter)
```

当该手势被接受时调用。

可以立即调用，也可以在该手势被释放之前的某个未来时刻调用 starter()，并传入 initialPosition，以启动拖动。

### checkForResolutionAfterMove

```dart
void checkForResolutionAfterMove()
```

重写此方法，在拖动应被接受或拒绝时调用 resolve()。此方法会在收到指针移动事件时被调用，但仅在该手势尚未被裁定时才会调用。

### dispose

```dart
void dispose()
```

释放该对象使用的所有资源。

### rejected

```dart
void rejected()
```

当该手势被拒绝时调用。

紧随其后会立即调用 [dispose] 方法。

### resolve

```dart
void resolve(GestureDisposition disposition)
```

以给定的裁定结果，解析该指针在 [GestureArenaManager] 中的条目。
