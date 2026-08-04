---
title: AndroidMotionEvent
slug: AndroidMotionEvent-class
---

A Dart version of Android's [MotionEvent](https://developer.android.com/reference/android/view/MotionEvent).

This is used by [AndroidViewController] to describe pointer events that are forwarded to a platform view when Flutter receives an event that it determines is to be handled by that platform view rather than by another Flutter widget.

See also:

- [AndroidViewController.sendMotionEvent], which can be used to send an [AndroidMotionEvent] explicitly.

## 构造函数

### new

```dart
AndroidMotionEvent({
  required int downTime,
  required int eventTime,
  required int action,
  required int pointerCount,
  required List<AndroidPointerProperties> pointerProperties,
  required List<AndroidPointerCoords> pointerCoords,
  required int metaState,
  required int buttonState,
  required double xPrecision,
  required double yPrecision,
  required int deviceId,
  required int edgeFlags,
  required int source,
  required int flags,
  required int motionEventId,
})
```

Creates an AndroidMotionEvent.

## 实例属性

### action
A value representing the kind of action being performed.

See Android's [MotionEvent#getAction](https://developer.android.com/reference/android/view/MotionEvent.html#getAction()).

### buttonState
The state of all buttons that are pressed such as a mouse or stylus button.

See Android's [MotionEvent#getButtonState](https://developer.android.com/reference/android/view/MotionEvent.html#getButtonState()).

### deviceId
See Android's [MotionEvent#getDeviceId](https://developer.android.com/reference/android/view/MotionEvent.html#getDeviceId()).

### downTime
The time (in ms) when the user originally pressed down to start a stream of position events, relative to an arbitrary timeline.

See Android's [MotionEvent#getDownTime](https://developer.android.com/reference/android/view/MotionEvent.html#getDownTime()).

### edgeFlags
A bit field indicating which edges, if any, were touched by this MotionEvent.

See Android's [MotionEvent#getEdgeFlags](https://developer.android.com/reference/android/view/MotionEvent.html#getEdgeFlags()).

### eventTime
The time this event occurred, relative to an arbitrary timeline.

See Android's [MotionEvent#getEventTime](https://developer.android.com/reference/android/view/MotionEvent.html#getEventTime()).

### flags
See Android's [MotionEvent#getFlags](https://developer.android.com/reference/android/view/MotionEvent.html#getFlags()).

### metaState
The state of any meta / modifier keys that were in effect when the event was generated.

See Android's [MotionEvent#getMetaState](https://developer.android.com/reference/android/view/MotionEvent.html#getMetaState()).

### motionEventId
Used to identify this [MotionEvent](https://developer.android.com/reference/android/view/MotionEvent.html) uniquely in the Flutter Engine.

### pointerCoords
List of [AndroidPointerCoords] for each pointer that is part of this event.

### pointerCount
The number of pointers that are part of this event. This must be equivalent to the length of `pointerProperties` and `pointerCoords`.

See Android's [MotionEvent#getPointerCount](https://developer.android.com/reference/android/view/MotionEvent.html#getPointerCount()).

### pointerProperties
List of [AndroidPointerProperties] for each pointer that is part of this event.

### source
The source of this event (e.g a touchpad or stylus).

See Android's [MotionEvent#getSource](https://developer.android.com/reference/android/view/MotionEvent.html#getSource()).

### xPrecision
The precision of the X coordinates being reported, in physical pixels.

See Android's [MotionEvent#getXPrecision](https://developer.android.com/reference/android/view/MotionEvent.html#getXPrecision()).

### yPrecision
The precision of the Y coordinates being reported, in physical pixels.

See Android's [MotionEvent#getYPrecision](https://developer.android.com/reference/android/view/MotionEvent.html#getYPrecision()).

