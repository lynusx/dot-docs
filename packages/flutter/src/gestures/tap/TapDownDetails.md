---
title: TapDownDetails
slug: TapDownDetails-class
---

[GestureTapDownCallback] 的详情，例如位置信息。

另请参阅：

- [GestureDetector.onTapDown]，接收此信息。
- [TapGestureRecognizer]，将此信息传递给其某个回调。

## 构造函数

### new

```dart
TapDownDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
  PointerDeviceKind? kind,
})
```

为 [GestureTapDownCallback] 创建详情。

## 实例属性

### globalPosition

重写
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### kind

触发该事件的设备类型。

### localPosition

重写
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}
