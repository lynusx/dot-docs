---
title: LongPressStartDetails
slug: LongPressStartDetails-class
---

使用 [GestureLongPressStartCallback] 的回调所对应的详情。

另请参阅：

- [LongPressGestureRecognizer.onLongPressStart]，使用 [GestureLongPressStartCallback]。
- [LongPressMoveUpdateDetails]，[GestureLongPressMoveUpdateCallback] 对应的详情
- [LongPressEndDetails]，[GestureLongPressEndCallback] 对应的详情。

## 构造函数

### new

```dart
const LongPressStartDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
})
```

为 [GestureLongPressStartCallback] 创建详情。

## 实例属性

### globalPosition

override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### localPosition

override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}
