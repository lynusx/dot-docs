---
title: TapMoveDetails
slug: TapMoveDetails-class
---

使用 [GestureTapMoveCallback] 的回调所对应的详情对象。

另请参阅：

- [GestureDetector.onTapMove]，接收此信息。
- [TapGestureRecognizer]，将此信息传递给其某个回调。

## 构造函数

### new

```dart
TapMoveDetails({
  required PointerDeviceKind kind,
  Offset globalPosition = Offset.zero,
  Offset delta = Offset.zero,
  Offset? localPosition,
})
```

创建一个 [TapMoveDetails] 数据对象。

## 实例属性

### delta

自上次更新以来，指针在事件接收者的坐标空间中移动的量。

### globalPosition

指针接触屏幕的全局位置。

### kind

触发该事件的设备类型。

### localPosition

指针接触屏幕的本地位置。
