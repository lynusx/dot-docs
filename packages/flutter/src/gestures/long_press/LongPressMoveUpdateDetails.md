---
title: LongPressMoveUpdateDetails
slug: LongPressMoveUpdateDetails-class
---

使用 [GestureLongPressMoveUpdateCallback] 的回调所对应的详情。

另请参阅：

- [LongPressGestureRecognizer.onLongPressMoveUpdate]，使用 [GestureLongPressMoveUpdateCallback]。
- [LongPressEndDetails]，[GestureLongPressEndCallback] 对应的详情
- [LongPressStartDetails]，[GestureLongPressStartCallback] 对应的详情。

## 构造函数

### new

```dart
const LongPressMoveUpdateDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
  Offset offsetFromOrigin = Offset.zero,
  Offset? localOffsetFromOrigin,
})
```

为 [GestureLongPressMoveUpdateCallback] 创建详情。

## 实例属性

### globalPosition

override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### localOffsetFromOrigin

当此回调触发时，从长按拖拽最初接触屏幕的位置到指针当前所在位置（即当前的 [localPosition]）之间的局部偏移量。

### localPosition

override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

### offsetFromOrigin

当此回调触发时，从长按拖拽最初接触屏幕的位置到指针当前所在位置（即当前的 [globalPosition]）之间的偏移量。
