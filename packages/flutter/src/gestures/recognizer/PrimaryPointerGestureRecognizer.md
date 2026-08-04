---
title: PrimaryPointerGestureRecognizer
slug: PrimaryPointerGestureRecognizer-class
---

A base class for gesture recognizers that track a single primary pointer.

Gestures based on this class will stop tracking the gesture if the primary pointer travels beyond [preAcceptSlopTolerance] or [postAcceptSlopTolerance] pixels from the original contact point of the gesture.

If the [preAcceptSlopTolerance] was breached before the gesture was accepted in the gesture arena, the gesture will be rejected.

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

Initializes the [deadline] field during construction of subclasses.

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例属性

### deadline
If non-null, the recognizer will call [didExceedDeadline] after this amount of time has elapsed since starting to track the primary pointer.

The [didExceedDeadline] will not be called if the primary pointer is accepted, rejected, or all pointers are up or canceled before [deadline].

### initialPosition
no setter
The location at which the primary pointer contacted the screen.

This will only be non-null while this recognizer is tracking at least one pointer.

### postAcceptSlopTolerance
no setter
The maximum distance in logical pixels the gesture is allowed to drift after the gesture has been accepted.

Drifting past the allowed slop amount causes the gesture to stop tracking and signaling subsequent callbacks.

Can be null to indicate that the gesture can drift for any distance. Defaults to gestureSettings.touchSlop with a fallback of 18 logical pixels.

### preAcceptSlopTolerance
no setter
The maximum distance in logical pixels the gesture is allowed to drift from the initial touch down position before the gesture is accepted.

Drifting past the allowed slop amount causes the gesture to be rejected.

Can be null to indicate that the gesture can drift for any distance. Defaults to gestureSettings.touchSlop with a fallback of 18 logical pixels.

### primaryPointer
no setter
The ID of the primary pointer this recognizer is tracking.

If this recognizer is no longer tracking any pointers, this field holds the ID of the primary pointer this recognizer was most recently tracking. This enables the recognizer to know which pointer it was most recently tracking when [acceptGesture] or [rejectGesture] is called (which may be called after the recognizer is no longer tracking a pointer if, e.g. [GestureArenaManager.hold] has been called, or if there are other recognizers keeping the arena open).

### state
no setter
The current state of the recognizer.

See [GestureRecognizerState] for a description of the states.

## 实例方法

### didExceedDeadline

```dart
void didExceedDeadline()
```

Override to be notified when [deadline] is exceeded.

You must override this method or [didExceedDeadlineWithEvent] if you supply a [deadline]. Subclasses that override this method must _not_ call `super.didExceedDeadline()`.

### didExceedDeadlineWithEvent

```dart
void didExceedDeadlineWithEvent(PointerDownEvent event)
```

Same as [didExceedDeadline] but receives the [event] that initiated the gesture.

You must override this method or [didExceedDeadline] if you supply a [deadline]. Subclasses that override this method must _not_ call `super.didExceedDeadlineWithEvent(event)`.

### handlePrimaryPointer

```dart
void handlePrimaryPointer(PointerEvent event)
```

Override to provide behavior for the primary pointer when the gesture is still possible.

