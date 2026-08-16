---
title: ScaleGestureRecognizer
slug: ScaleGestureRecognizer-class
---

识别缩放手势。

[ScaleGestureRecognizer] 追踪接触屏幕的指针，并计算它们的焦点、指示的缩放比例和旋转角度。当焦点建立后，该识别器会调用 [onStart]。随着焦点、缩放比例和旋转角度发生变化，该识别器会调用 [onUpdate]。当指针不再接触屏幕时，该识别器会调用 [onEnd]。

## 构造函数

### new

```dart
ScaleGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter,
  DragStartBehavior dragStartBehavior = DragStartBehavior.down,
  bool trackpadScrollCausesScale = false,
  Offset trackpadScrollToScaleFactor = kDefaultTrackpadScrollToScaleFactor,
})
```

为旨在缩放内容的交互创建一个手势识别器。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例属性

### dragStartBehavior

决定在涉及该手势的所有计算中，使用哪个点作为起始点。

若设置为 [DragStartBehavior.down]，则缩放比例从指针首次接触屏幕的位置开始计算。

若设置为 [DragStartBehavior.start]，则缩放比例从该缩放手势开始的位置开始计算。如果有多个监听者竞争该手势，则该缩放手势的开始时间可能晚于指针首次接触屏幕的时间。在这种情况下，手势竞技场会先判断该手势是否为缩放手势，然后再将其交给此 GestureRecognizer 处理，例如在嵌套 GestureDetector 的情况下就会发生这种情况。

默认值为 [DragStartBehavior.down]。

另请参阅：

- https://flutter.dev/to/gesture-disambiguation，其中提供了有关手势竞技场的更多信息。

### onEnd

指针不再接触屏幕。

### onStart

接触屏幕的指针已建立一个焦点，且初始缩放比例为 1.0。

在手势竞技场判定此 GestureRecognizer 赢得该手势之前，此回调不会被调用。

另请参阅：

- https://flutter.dev/to/gesture-disambiguation，其中提供了有关手势竞技场的更多信息。

### onUpdate

接触屏幕的指针指示出了新的焦点和（或）缩放比例。

### pointerCount

无设置器
该手势识别器正在追踪的指针数量。

通常是使用该手势识别器平移组件时所使用的手指数量。

### trackpadScrollCausesScale

{@template flutter.gestures.scale.trackpadScrollCausesScale}
在触控板上上下滚动是否应该触发缩放，而不是平移。

默认为 false。
{@endtemplate}

### trackpadScrollToScaleFactor

{@template flutter.gestures.scale.trackpadScrollToScaleFactor}
用于控制触控板滚动转换为缩放时的方向和幅度的系数。

传入的触控板平移偏移量会除以该系数以得到缩放值。增大此值会减少固定量的触控板滚动所引起的缩放幅度。

默认值为 [kDefaultTrackpadScrollToScaleFactor]。
{@endtemplate}
