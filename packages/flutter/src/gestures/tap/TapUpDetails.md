---
title: TapUpDetails
slug: TapUpDetails-class
---

[GestureTapUpCallback] 的详情，例如位置信息。

另请参阅：

- [GestureDetector.onTapUp]，接收此信息。
- [TapGestureRecognizer]，将此信息传递给其某个回调。

## 构造函数

### new

```dart
TapUpDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
  required PointerDeviceKind kind,
})
```

创建一个 [TapUpDetails] 数据对象。

## 实例属性

### globalPosition

重写
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### kind

触发该事件的设备类型。

### localPosition

重写
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}
