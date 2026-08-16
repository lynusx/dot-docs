---
title: BaseTapAndDragGestureRecognizer
slug: BaseTapAndDragGestureRecognizer-class
---

识别点击和移动手势的手势识别器的基类。

在单个 [GestureRecognizer] 中承担了 [TapGestureRecognizer] 和 [DragGestureRecognizer] 的职责。

### 手势竞技场行为

只有在至少存在一个非空的 `onTap*` 或 `onDrag*` 回调时，[BaseTapAndDragGestureRecognizer] 才会参与 [kPrimaryButton] 指针事件的竞争。

如果它判定某个手势不是点击（例如指针在接触屏幕期间拖动得太远），或不是拖动（例如指针拖动的距离不足以被视为拖动），就会宣告失败。

该识别器不会在识别出每次点击时立即宣告获胜，但会在识别出每次拖动时宣告获胜。

当竞技场中所有其他识别器都已失败时，或者 [kPressTimeout] 计时器超时且正在追踪一个长度大于 1 的点击序列时，或者指针相对原点已移动了足够的全局距离而被视为拖动时，该识别器就会宣告获胜。

如果该识别器在指针仍接触屏幕期间在竞技场中失利（无论是自己宣告失败，还是被其他识别器宣告获胜），它会触发 [onCancel]，而不是 [onTapUp] 或 [onDragEnd]。

### 与 `TapGestureRecognizer` 和 `DragGestureRecognizer` 竞争时

与 [TapGestureRecognizer] 和 [DragGestureRecognizer] 类似，[BaseTapAndDragGestureRecognizer] 在检测到点击时不会激进地宣告获胜，因此当它与这些手势识别器以及其他识别器竞争时，有可能会失利。类似地，当 `eagerVictoryOnDrag` 设置为 `false` 时，此识别器在检测到拖动时也不会激进地宣告获胜。默认情况下，`eagerVictoryOnDrag` 为 `true`，因此该识别器检测到拖动时会激进地宣告获胜。

在与 [TapGestureRecognizer] 竞争时，如果指针的移动没有超出点击容差，则先进入竞技场的识别器会获胜，此时检测到的手势为点击。如果指针的移动超出了点击容差，则默认由该识别器宣告获胜，此时检测到的手势为拖动。

在与 [DragGestureRecognizer] 竞争时，如果指针移动的全局距离不足以被视为拖动，两个识别器会在竞技场中打平。如果指针移动的距离足够，则先进入竞技场的识别器会获胜，此时检测到的手势为拖动。

{@tool dartpad}
此示例展示了如何将 [TapAndPanGestureRecognizer] 与 [RawGestureDetector] 结合使用，以缩放一个组件。

** 请参阅 examples/api/lib/gestures/tap_and_drag/tap_and_drag.0.dart 中的代码 **
{@end-tool}

{@tool snippet}

此示例展示了如何将多个 [TapAndPanGestureRecognizer] 接入嵌套的多个 [RawGestureDetector]。假定该代码用于一个 [State] 对象中，其中有一个 `_last` 字段，会作为手势检测器的子组件显示出来。

在此示例中，如果指针已移动超出拖动阈值，则最先收到 [PointerEvent] 的 [TapAndPanGestureRecognizer] 实例会赢得竞技场，因为该识别器会立即宣告获胜。

示例中哪一个实例最先收到事件，取决于指针最先落在两个容器中的哪一处。如果指针起始于两个容器的重叠区域，则最内层的组件会最先收到事件。如果指针起始于黄色容器，则该容器会最先收到事件。

如果指针没有移动超出拖动阈值，则最先进入竞技场的识别器会获胜（即两者打平，手势竞技场会调用 [GestureArenaManager.sweep]，因此竞技场中的第一个成员会获胜）。

```dart
RawGestureDetector(
  gestures: <Type, GestureRecognizerFactory>{
    TapAndPanGestureRecognizer: GestureRecognizerFactoryWithHandlers<TapAndPanGestureRecognizer>(
      () => TapAndPanGestureRecognizer(),
      (TapAndPanGestureRecognizer instance) {
        instance
          ..onTapDown = (TapDragDownDetails details) { setState(() { _last = 'down_a'; }); }
          ..onDragStart = (TapDragStartDetails details) { setState(() { _last = 'drag_start_a'; }); }
          ..onDragUpdate = (TapDragUpdateDetails details) { setState(() { _last = 'drag_update_a'; }); }
          ..onDragEnd = (TapDragEndDetails details) { setState(() { _last = 'drag_end_a'; }); }
          ..onTapUp = (TapDragUpDetails details) { setState(() { _last = 'up_a'; }); }
          ..onCancel = () { setState(() { _last = 'cancel_a'; }); };
      },
    ),
  },
  child: Container(
    width: 300.0,
    height: 300.0,
    color: Colors.yellow,
    alignment: Alignment.center,
    child: RawGestureDetector(
      gestures: <Type, GestureRecognizerFactory>{
        TapAndPanGestureRecognizer: GestureRecognizerFactoryWithHandlers<TapAndPanGestureRecognizer>(
          () => TapAndPanGestureRecognizer(),
          (TapAndPanGestureRecognizer instance) {
            instance
              ..onTapDown = (TapDragDownDetails details) { setState(() { _last = 'down_b'; }); }
              ..onDragStart = (TapDragStartDetails details) { setState(() { _last = 'drag_start_b'; }); }
              ..onDragUpdate = (TapDragUpdateDetails details) { setState(() { _last = 'drag_update_b'; }); }
              ..onDragEnd = (TapDragEndDetails details) { setState(() { _last = 'drag_end_b'; }); }
              ..onTapUp = (TapDragUpDetails details) { setState(() { _last = 'up_b'; }); }
              ..onCancel = () { setState(() { _last = 'cancel_b'; }); };
          },
        ),
      },
      child: Container(
        width: 150.0,
        height: 150.0,
        color: Colors.blue,
        child: Text(_last),
      ),
    ),
  ),
)
```

{@end-tool}

## 构造函数

### new

```dart
BaseTapAndDragGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter,
  bool eagerVictoryOnDrag = true,
})
```

创建一个点击与拖动手势识别器。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例属性

### dragStartBehavior

配置传递给 [onDragStart] 的偏移量的行为。

若设置为 [DragStartBehavior.start]，则在该手势识别器赢得竞技场的那一刻，[onDragStart] 回调会以该时刻指针的位置被调用。若设置为 [DragStartBehavior.down]，[onDragStart] 会以该指针第一次检测到按下事件时的位置被调用。当竞技场中没有其他手势与此手势竞争时，这两种设置的行为没有区别。

关于手势竞技场的更多信息，请参阅：https://flutter.dev/to/gesture-disambiguation

默认情况下，拖动起始行为为 [DragStartBehavior.start]。

另请参阅：

- [DragGestureRecognizer.dragStartBehavior]，其中包含更多细节和一个示例。

### dragUpdateThrottleFrequency

调用 [onDragUpdate] 回调的频率。

该值默认为 null，表示 [onDragUpdate] 回调不会有延迟。

### eagerVictoryOnDrag

该识别器在检测到拖动时是否会激进地宣告获胜。

当此值为 `false` 时，该识别器会等到自己成为手势竞技场中最后一个识别器时，才会针对拖动宣告获胜。

默认为 `true`。

### maxConsecutiveTap

重写
一个点击序列中所能包含的点击次数的上限。

达到此上限后，该识别器正在追踪的这一系列点击会被重置。

### onCancel

先前触发 [onTapDown] 的指针未能完成手势。

当先前已调用过 [onTapDown] 回调、随后又追踪到一个 [PointerCancelEvent] 时，会调用此方法。

如果指针的移动已超出点击容差但未超出拖动容差，并且该识别器尚未赢得竞技场，此时若追踪到一个 [PointerUpEvent]，也可能会调用此方法。

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。

### onDragEnd

{@macro flutter.gestures.monodrag.DragGestureRecognizer.onEnd}

速度会通过回调的 `details` 参数提供，该参数是一个 [TapDragEndDetails] 对象。

{@macro flutter.gestures.selectionrecognizers.BaseTapAndDragGestureRecognizer.tapStatusTrackerData}

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。
- [TapDragEndDetails]，作为该回调的参数被传入。

### onDragStart

{@macro flutter.gestures.monodrag.DragGestureRecognizer.onStart}

指针的位置会通过回调的 `details` 参数提供，该参数是一个 [TapDragStartDetails] 对象。此位置由 [dragStartBehavior] 决定。

{@macro flutter.gestures.selectionrecognizers.BaseTapAndDragGestureRecognizer.tapStatusTrackerData}

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。
- [TapDragStartDetails]，作为该回调的参数被传入。

### onDragUpdate

{@macro flutter.gestures.monodrag.DragGestureRecognizer.onUpdate}

自上次更新以来指针移动的距离会通过回调的 `details` 参数提供，该参数是一个 [TapDragUpdateDetails] 对象。

{@macro flutter.gestures.selectionrecognizers.BaseTapAndDragGestureRecognizer.tapStatusTrackerData}

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。
- [TapDragUpdateDetails]，作为该回调的参数被传入。

### onTapDown

{@macro flutter.gestures.tap.TapGestureRecognizer.onTapDown}

此回调会在按下事件之后触发，触发时机为短暂超时（[kPressTimeout]）结束、或该手势已赢得竞技场，以两者中先发生的为准。

指针的位置会通过回调的 `details` 参数提供，该参数是一个 [TapDragDownDetails] 对象。

{@template flutter.gestures.selectionrecognizers.BaseTapAndDragGestureRecognizer.tapStatusTrackerData}
回调的 `details` 参数中还会提供连续点击的次数，以及按下时按住的按键。
{@endtemplate}

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。
- [TapDragDownDetails]，作为该回调的参数被传入。

### onTapUp

{@macro flutter.gestures.tap.TapGestureRecognizer.onTapUp}

如果该识别器凭此抬起事件赢得竞技场，或此前已经赢得竞技场，则会在抬起事件发生时触发此回调。

指针的位置会通过回调的 `details` 参数提供，该参数是一个 [TapDragUpDetails] 对象。

{@macro flutter.gestures.selectionrecognizers.BaseTapAndDragGestureRecognizer.tapStatusTrackerData}

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。
- [TapDragUpDetails]，作为该回调的参数被传入。
