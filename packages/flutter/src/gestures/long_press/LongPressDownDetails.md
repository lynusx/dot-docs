---
title: LongPressDownDetails
slug: LongPressDownDetails-class
---

使用 [GestureLongPressDownCallback] 的回调所对应的详情。

另请参阅：

- [LongPressGestureRecognizer.onLongPressDown]，其回调会传递此详情。
- [LongPressGestureRecognizer.onSecondaryLongPressDown]，其回调会传递此详情。
- [LongPressGestureRecognizer.onTertiaryLongPressDown]，其回调会传递此详情。

## 构造函数

### new

```dart
const LongPressDownDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
  PointerDeviceKind? kind,
})
```

为 [GestureLongPressDownCallback] 创建详情。

如果未指定 `localPosition` 参数，则默认为全局位置。

## 实例属性

### globalPosition

override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### kind

引发该事件的设备种类。

### localPosition

override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}
