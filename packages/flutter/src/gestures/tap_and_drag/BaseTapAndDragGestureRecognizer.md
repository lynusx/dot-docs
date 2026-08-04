---
title: BaseTapAndDragGestureRecognizer
slug: BaseTapAndDragGestureRecognizer-class
---

A base class for gesture recognizers that recognize taps and movements.

Takes on the responsibilities of [TapGestureRecognizer] and [DragGestureRecognizer] in one [GestureRecognizer].

### Gesture arena behavior

[BaseTapAndDragGestureRecognizer] competes on the pointer events of [kPrimaryButton] only when it has at least one non-null `onTap*` or `onDrag*` callback.

It will declare defeat if it determines that a gesture is not a tap (e.g. if the pointer is dragged too far while it's contacting the screen) or a drag (e.g. if the pointer was not dragged far enough to be considered a drag.

This recognizer will not immediately declare victory for every tap that it recognizes, but it declares victory for every drag.

The recognizer will declare victory when all other recognizer's in the arena have lost, if the timer of [kPressTimeout] elapses and a tap series greater than 1 is being tracked, or until the pointer has moved a sufficient global distance from the origin to be considered a drag.

If this recognizer loses the arena (either by declaring defeat or by another recognizer declaring victory) while the pointer is contacting the screen, it will fire [onCancel] instead of [onTapUp] or [onDragEnd].

### When competing with `TapGestureRecognizer` and `DragGestureRecognizer`

Similar to [TapGestureRecognizer] and [DragGestureRecognizer], [BaseTapAndDragGestureRecognizer] will not aggressively declare victory when it detects a tap, so when it is competing with those gesture recognizers and others it has a chance of losing. Similarly, when `eagerVictoryOnDrag` is set to `false`, this recognizer will not aggressively declare victory when it detects a drag. By default, `eagerVictoryOnDrag` is set to `true`, so this recognizer will aggressively declare victory when it detects a drag.

When competing against [TapGestureRecognizer], if the pointer does not move past the tap tolerance, then the recognizer that entered the arena first will win. In this case the gesture detected is a tap. If the pointer does travel past the tap tolerance then this recognizer will be declared winner by default. The gesture detected in this case is a drag.

When competing against [DragGestureRecognizer], if the pointer does not move a sufficient global distance to be considered a drag, the recognizers will tie in the arena. If the pointer does travel enough distance then the recognizer that entered the arena first will win. The gesture detected in this case is a drag.

{@tool dartpad}
This example shows how to use the [TapAndPanGestureRecognizer] along with a [RawGestureDetector] to scale a Widget.

** See code in examples/api/lib/gestures/tap_and_drag/tap_and_drag.0.dart **
{@end-tool}

{@tool snippet}

This example shows how to hook up [TapAndPanGestureRecognizer]s' to nested [RawGestureDetector]s'. It assumes that the code is being used inside a [State] object with a `_last` field that is then displayed as the child of the gesture detector.

In this example, if the pointer has moved past the drag threshold, then the the first [TapAndPanGestureRecognizer] instance to receive the [PointerEvent] will win the arena because the recognizer will immediately declare victory.

The first one to receive the event in the example will depend on where on both containers the pointer lands first. If your pointer begins in the overlapping area of both containers, then the inner-most widget will receive the event first. If your pointer begins in the yellow container then it will be the first to receive the event.

If the pointer has not moved past the drag threshold, then the first recognizer to enter the arena will win (i.e. they both tie and the gesture arena will call [GestureArenaManager.sweep] so the first member of the arena will win).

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

Creates a tap and drag gesture recognizer.

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例属性

### dragStartBehavior
Configure the behavior of offsets passed to [onDragStart].

If set to [DragStartBehavior.start], the [onDragStart] callback will be called with the position of the pointer at the time this gesture recognizer won the arena. If [DragStartBehavior.down], [onDragStart] will be called with the position of the first detected down event for the pointer. When there are no other gestures competing with this gesture in the arena, there's no difference in behavior between the two settings.

For more information about the gesture arena: https://flutter.dev/to/gesture-disambiguation

By default, the drag start behavior is [DragStartBehavior.start].

See also:

- [DragGestureRecognizer.dragStartBehavior], which includes more details and an example.

### dragUpdateThrottleFrequency
The frequency at which the [onDragUpdate] callback is called.

The value defaults to null, meaning there is no delay for [onDragUpdate] callback.

### eagerVictoryOnDrag
Whether this recognizer eagerly declares victory when it has detected a drag.

When this value is `false`, this recognizer will wait until it is the last recognizer in the gesture arena before declaring victory on a drag.

Defaults to `true`.

### maxConsecutiveTap
override
An upper bound for the amount of taps that can belong to one tap series.

When this limit is reached the series of taps being tracked by this recognizer will be reset.

### onCancel
The pointer that previously triggered [onTapDown] did not complete.

This is called when a [PointerCancelEvent] is tracked when the [onTapDown] callback was previously called.

It may also be called if a [PointerUpEvent] is tracked after the pointer has moved past the tap tolerance but not past the drag tolerance, and the recognizer has not yet won the arena.

See also:

- [kPrimaryButton], the button this callback responds to.

### onDragEnd
{@macro flutter.gestures.monodrag.DragGestureRecognizer.onEnd}

The velocity is provided in the callback's `details` argument, which is a [TapDragEndDetails] object.

{@macro flutter.gestures.selectionrecognizers.BaseTapAndDragGestureRecognizer.tapStatusTrackerData}

See also:

- [kPrimaryButton], the button this callback responds to.
- [TapDragEndDetails], which is passed as an argument to this callback.

### onDragStart
{@macro flutter.gestures.monodrag.DragGestureRecognizer.onStart}

The position of the pointer is provided in the callback's `details` argument, which is a [TapDragStartDetails] object. The [dragStartBehavior] determines this position.

{@macro flutter.gestures.selectionrecognizers.BaseTapAndDragGestureRecognizer.tapStatusTrackerData}

See also:

- [kPrimaryButton], the button this callback responds to.
- [TapDragStartDetails], which is passed as an argument to this callback.

### onDragUpdate
{@macro flutter.gestures.monodrag.DragGestureRecognizer.onUpdate}

The distance traveled by the pointer since the last update is provided in the callback's `details` argument, which is a [TapDragUpdateDetails] object.

{@macro flutter.gestures.selectionrecognizers.BaseTapAndDragGestureRecognizer.tapStatusTrackerData}

See also:

- [kPrimaryButton], the button this callback responds to.
- [TapDragUpdateDetails], which is passed as an argument to this callback.

### onTapDown
{@macro flutter.gestures.tap.TapGestureRecognizer.onTapDown}

This triggers after the down event, once a short timeout ([kPressTimeout]) has elapsed, or once the gestures has won the arena, whichever comes first.

The position of the pointer is provided in the callback's `details` argument, which is a [TapDragDownDetails] object.

{@template flutter.gestures.selectionrecognizers.BaseTapAndDragGestureRecognizer.tapStatusTrackerData}
The number of consecutive taps, and the keys that were pressed on tap down are also provided in the callback's `details` argument.
{@endtemplate}

See also:

- [kPrimaryButton], the button this callback responds to.
- [TapDragDownDetails], which is passed as an argument to this callback.

### onTapUp
{@macro flutter.gestures.tap.TapGestureRecognizer.onTapUp}

This triggers on the up event, if the recognizer wins the arena with it or has previously won.

The position of the pointer is provided in the callback's `details` argument, which is a [TapDragUpDetails] object.

{@macro flutter.gestures.selectionrecognizers.BaseTapAndDragGestureRecognizer.tapStatusTrackerData}

See also:

- [kPrimaryButton], the button this callback responds to.
- [TapDragUpDetails], which is passed as an argument to this callback.

