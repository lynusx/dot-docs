---
title: LongPressEndDetails
slug: LongPressEndDetails-class
---

使用 [GestureLongPressEndCallback] 的回调所对应的详情。

另请参阅：

- [LongPressGestureRecognizer.onLongPressEnd]，使用 [GestureLongPressEndCallback]。
- [LongPressMoveUpdateDetails]，[GestureLongPressMoveUpdateCallback] 对应的详情。
- [LongPressStartDetails]，[GestureLongPressStartCallback] 对应的详情。

## 构造函数

### new

```dart
const LongPressEndDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
  Velocity velocity = Velocity.zero,
})
```

为 [GestureLongPressEndCallback] 创建详情。

## 实例属性

### globalPosition

override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### localPosition

override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

### velocity

指针停止接触屏幕时的速度。

如果构造函数中未指定，则默认为零。
