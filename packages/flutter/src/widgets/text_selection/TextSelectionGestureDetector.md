---
title: TextSelectionGestureDetector
slug: TextSelectionGestureDetector-class
---

用于响应文本框非互斥事件链的手势检测器。

一个配置为处理点按和双击等事件的普通 [GestureDetector] 只会识别其中一种。该组件能同时检测两者：先识别第一次点按，再识别在此后限定时间内发生的任何后续点按。

另请参阅：

- [TextField]，使用此手势检测器的 Material 文本框。
- [CupertinoTextField]，使用此手势检测器的 Cupertino 文本框。

## 构造函数

### new

```dart
const TextSelectionGestureDetector({
  Key? key,
  VoidCallback? onTapTrackStart,
  VoidCallback? onTapTrackReset,
  GestureTapDragDownCallback? onTapDown,
  GestureForcePressStartCallback? onForcePressStart,
  GestureForcePressEndCallback? onForcePressEnd,
  GestureTapCallback? onSecondaryTap,
  GestureTapDownCallback? onSecondaryTapDown,
  GestureTapDragUpCallback? onSingleTapUp,
  GestureCancelCallback? onSingleTapCancel,
  GestureTapCallback? onUserTap,
  GestureLongPressStartCallback? onSingleLongTapStart,
  GestureLongPressMoveUpdateCallback? onSingleLongTapMoveUpdate,
  GestureLongPressEndCallback? onSingleLongTapEnd,
  GestureLongPressCancelCallback? onSingleLongTapCancel,
  GestureTapDragDownCallback? onDoubleTapDown,
  GestureTapDragDownCallback? onTripleTapDown,
  GestureTapDragStartCallback? onDragSelectionStart,
  GestureTapDragUpdateCallback? onDragSelectionUpdate,
  GestureTapDragEndCallback? onDragSelectionEnd,
  bool onUserTapAlwaysCalled = false,
  HitTestBehavior? behavior,
  required Widget child,
})
```

创建一个 [TextSelectionGestureDetector]。

同一次输入手势序列可能会调用多个回调。

## 实例属性

### behavior

该手势检测器在命中测试期间的行为方式。

默认值为 [HitTestBehavior.deferToChild]。

### child

该组件下方的子组件。

### onDoubleTapDown

在与前一次短促点按在空间和时间上都相近（处于 [kDoubleTapTimeout] 之内）的短暂停留或短促点按之后调用。

### onDragSelectionEnd

在此前正在拖动的鼠标释放时调用。

### onDragSelectionStart

在鼠标开始拖动以选择文本时调用。

### onDragSelectionUpdate

在鼠标拖动过程中反复调用。

### onForcePressEnd

在此前触发过 [onForcePressStart] 的指针从屏幕上抬起时调用。

### onForcePressStart

在指针按下且其力度刚超过 [ForcePressGestureRecognizer.startPressure] 时调用。

### onSecondaryTap

在鼠标次要按钮的点按事件发生时调用。

### onSecondaryTapDown

在鼠标次要按钮的按下事件发生时调用。

### onSingleLongTapCancel

在 [onSingleLongTapStart] 之后，指针被取消时调用。

### onSingleLongTapEnd

在 [onSingleLongTapStart] 之后，指针被抬起时调用。

### onSingleLongTapMoveUpdate

在 [onSingleLongTapStart] 之后，指针被拖动时调用。

### onSingleLongTapStart

在单次长按持续时间超过 [kLongPressTimeout]（但不一定已抬起）时调用。对于双击并按住的情况不会调用此回调，而是改为调用 [onDoubleTapDown]。

### onSingleTapCancel

在某次触摸被识别为非短促点按的手势（如长按或拖动）时，针对该触摸调用。此回调会在该次触摸的另一种手势被识别的那一刻调用。

### onSingleTapUp

在一系列点按中的第一次点按时调用，连续的点按不会调用该方法。

例如，如果检测器同时配置了 [onTapDown] 和 [onDoubleTapDown]，那么快速的三次点按将被识别为：一次点按按下，随后一次点按抬起，接着是一次双击按下，最后是一次单击按下。

### onTapDown

在每次点按按下时调用，包括属于双击或长按一部分的每次按下，但不包括移动幅度足以不被视为点按的触摸（例如平移和快速滑动）。

### onTapTrackReset

{@template flutter.gestures.selectionrecognizers.TextSelectionGestureDetector.onTapTrackReset}
用于表明点按跟踪已被重置的回调，该重置发生在两次点按之间的计时器超时后的下一个 [PointerDownEvent]、识别器在竞技场中落败、手势被取消，或识别器被释放时。
{@endtemplate}

### onTapTrackStart

{@template flutter.gestures.selectionrecognizers.TextSelectionGestureDetector.onTapTrackStart}
用于表明点按跟踪已在某个 [PointerDownEvent] 上开始的回调。
{@endtemplate}

### onTripleTapDown

在与前一次双击在空间和时间上都相近（处于 [kDoubleTapTimeout] 之内）的短暂停留或短促点按之后调用。

### onUserTap

在 [onUserTapAlwaysCalled] 被禁用（默认行为）时，针对一系列点按中的第一次点按调用。

当 [onUserTapAlwaysCalled] 被启用时，该回调会针对每一次点按调用，包括连续的点按。

### onUserTapAlwaysCalled

[onUserTap] 是否会针对包括连续点按在内的所有点按调用。

默认值为 false，因此 [onUserTap] 只会针对每一次独立的点按调用。
