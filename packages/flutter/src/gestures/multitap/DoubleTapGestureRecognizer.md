---
title: DoubleTapGestureRecognizer
slug: DoubleTapGestureRecognizer-class
---

识别用户在同一位置快速连续点击两次屏幕的手势。

只要存在非空回调，[DoubleTapGestureRecognizer] 就会参与指针事件的竞争。如果没有任何回调，则不执行任何操作。

## 构造函数

### new

```dart
DoubleTapGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter = _defaultButtonAcceptBehavior,
})
```

创建一个用于双击的手势识别器。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例属性

### onDoubleTap

当用户使用主按钮在同一位置快速连续点击两次屏幕时调用。

此回调在第二次点击后指针不再接触设备时触发。

另请参阅：

- [allowedButtonsFilter]，决定允许哪个按钮。
- [GestureDetector.onDoubleTap]，暴露此回调。

### onDoubleTapCancel

此前触发过 [onDoubleTapDown] 的指针最终不会导致双击。

如果此前已触发过 [onDoubleTapDown]，则该手势在竞技场中落败后即会触发此回调。

如果此识别器在竞技场中胜出，则改为调用 [onDoubleTap]。

另请参阅：

- [allowedButtonsFilter]，决定允许哪个按钮。
- [GestureDetector.onDoubleTapCancel]，暴露此回调。

### onDoubleTapDown

指针使用主按钮在同一位置快速连续接触屏幕两次，这可能是双击的开始。

此回调在第二次点击的按下事件之后立即触发。

如果此识别器未能在竞技场中胜出，接下来会调用 [onDoubleTapCancel]；否则接下来会调用 [onDoubleTap]。

另请参阅：

- [allowedButtonsFilter]，决定允许哪个按钮。
- [TapDownDetails]，作为参数传递给此回调。
- [GestureDetector.onDoubleTapDown]，暴露此回调。
