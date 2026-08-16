---
title: PositionedGestureDetails
slug: PositionedGestureDetails-class
---

一个抽象接口，表示包含位置信息的手势详情。

此类作为涉及位置数据的手势详情（如拖拽和点击）的公共接口。它使多种手势类型可以共用同一套处理逻辑，从而简化手势处理——用户可以创建一个方法，借助该位置信息统一处理某一手势的详情。例如：

```dart
void handlePositionedGestures(PositionedGestureDetails details) {
  // Handle the positional information of the gesture details.
}
```

## 构造函数

### new

```dart
const PositionedGestureDetails({
  required Offset globalPosition,
  required Offset localPosition,
})
```

创建带有位置信息的详情。

## 实例属性

### globalPosition

{@template flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}
指针与屏幕交互时所处的全局位置。

另请参阅：

- [localPosition]，即 [globalPosition] 转换到事件接收者坐标空间后的位置。
  {@endtemplate}

### localPosition

{@template flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}
指针与屏幕交互时，在事件接收者坐标系中的局部位置。

另请参阅：

- [globalPosition]，即指针与屏幕交互时所处的全局位置。
  {@endtemplate}
