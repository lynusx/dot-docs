---
title: SerialTapUpDetails
slug: SerialTapUpDetails-class
---

[GestureSerialTapUpCallback] 的详情，例如该系列中的点击次数。

另请参阅：

- [SerialTapGestureRecognizer]，将此信息传递给其 [SerialTapGestureRecognizer.onSerialTapUp] 回调。

## 构造函数

### new

```dart
SerialTapUpDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
  PointerDeviceKind? kind,
  int count = 1,
})
```

为 [GestureSerialTapUpCallback] 创建详情。

`count` 参数必须大于零。

## 实例属性

### count

此次点击所代表的连续点击次数。

此值始终大于零。当可能构成系列的第一个指针完成点击时，此值为 `1`；双击中的第二次点击时为 `2`，依此类推。

如果判定某次点击与之前的点击不属于同一系列（例如两次点击之间间隔时间过长，或两次点击间距过大），则此次数会重置为 `1`，并开始一个新的系列。

### globalPosition

override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### kind

引发该事件的设备种类。

### localPosition

override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}
