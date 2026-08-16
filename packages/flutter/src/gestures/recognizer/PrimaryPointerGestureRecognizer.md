---
title: PrimaryPointerGestureRecognizer
slug: PrimaryPointerGestureRecognizer-class
---

跟踪单个主指针的手势识别器的基类。

如果主指针偏离手势最初接触点的距离超过 [preAcceptSlopTolerance] 或 [postAcceptSlopTolerance] 像素，基于此类的手势将停止跟踪该手势。

如果在该手势被手势竞技场接受之前就突破了 [preAcceptSlopTolerance]，此手势将被拒绝。

## 构造函数

### new

```dart
PrimaryPointerGestureRecognizer({
  Duration? deadline,
  double? preAcceptSlopTolerance = _unsetTouchSlop,
  double? postAcceptSlopTolerance = _unsetTouchSlop,
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter,
})
```

在子类构造期间初始化 [deadline] 字段。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例属性

### deadline

如果非 null，识别器会在开始跟踪主指针后经过这段时间时调用 [didExceedDeadline]。

如果在 [deadline] 之前，主指针已被接受、被拒绝，或所有指针都已抬起或取消，则不会调用 [didExceedDeadline]。

### initialPosition

无 setter
主指针接触屏幕时的位置。

只有在此识别器正在跟踪至少一个指针时，此值才非 null。

### postAcceptSlopTolerance

无 setter
手势被接受之后，允许其漂移的最大距离，单位为逻辑像素。

漂移超过允许的容差量，会导致该手势停止跟踪，并停止触发后续回调。

可以为 null，表示手势可以漂移任意距离。默认值为 gestureSettings.touchSlop，回退值为 18 逻辑像素。

### preAcceptSlopTolerance

无 setter
在手势被接受之前，允许其相对于初始触摸按下位置漂移的最大距离，单位为逻辑像素。

漂移超过允许的容差量，会导致该手势被拒绝。

可以为 null，表示手势可以漂移任意距离。默认值为 gestureSettings.touchSlop，回退值为 18 逻辑像素。

### primaryPointer

无 setter
此识别器正在跟踪的主指针的 ID。

如果此识别器已不再跟踪任何指针，此字段保存的是该识别器最近一次跟踪的主指针的 ID。这使得识别器在调用 [acceptGesture] 或 [rejectGesture] 时，能够知道自己最近跟踪的是哪个指针（如果例如调用了 [GestureArenaManager.hold]，或存在其他识别器使竞技场保持开放，这些回调可能会在识别器已不再跟踪任何指针之后才被调用）。

### state

无 setter
识别器的当前状态。

关于各状态的说明，请参阅 [GestureRecognizerState]。

## 实例方法

### didExceedDeadline

```dart
void didExceedDeadline()
```

重写此方法，以便在超过 [deadline] 时收到通知。

如果提供了 [deadline]，必须重写此方法或 [didExceedDeadlineWithEvent]。重写此方法的子类**不得**调用 `super.didExceedDeadline()`。

### didExceedDeadlineWithEvent

```dart
void didExceedDeadlineWithEvent(PointerDownEvent event)
```

与 [didExceedDeadline] 相同，但会接收到触发该手势的 [event]。

如果提供了 [deadline]，必须重写此方法或 [didExceedDeadline]。重写此方法的子类**不得**调用 `super.didExceedDeadlineWithEvent(event)`。

### handlePrimaryPointer

```dart
void handlePrimaryPointer(PointerEvent event)
```

重写此方法，以便在手势仍有可能成立时，为主指针提供相应的行为。
