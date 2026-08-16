---
title: MultiDragGestureRecognizer
slug: MultiDragGestureRecognizer-class
---

以每个指针为单位识别移动手势。

与 [DragGestureRecognizer] 不同，[MultiDragGestureRecognizer] 会分别监听每个指针，这意味着如果屏幕上有多个指针接触，可以同时识别多个拖动手势。

[MultiDragGestureRecognizer] 不应直接使用。请改用其子类之一来识别特定类型的拖动手势。

另请参阅：

- [ImmediateMultiDragGestureRecognizer]，多指针拖动手势识别器中最直接的一种变体。
- [HorizontalMultiDragGestureRecognizer]，只识别从水平方向开始的拖动。
- [VerticalMultiDragGestureRecognizer]，只识别从垂直方向开始的拖动。
- [DelayedMultiDragGestureRecognizer]，只识别在长按手势之后才开始的拖动。

## 构造函数

### new

```dart
MultiDragGestureRecognizer({
  required Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter? allowedButtonsFilter,
})
```

初始化该对象。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例属性

### onStart

当此类识别出拖动手势开始时被调用。

该拖动手势后续的通知会被传递给此回调返回的 [Drag] 对象。

## 实例方法

### createNewPointerState

```dart
MultiDragPointerState createNewPointerState(PointerDownEvent event)
```

子类应重写此方法，以创建每个指针各自的状态对象，用于追踪与给定事件关联的指针。
