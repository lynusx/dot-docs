---
title: MultiTapGestureRecognizer
slug: MultiTapGestureRecognizer-class
---

Recognizes taps on a per-pointer basis.

[MultiTapGestureRecognizer] considers each sequence of pointer events that could constitute a tap independently of other pointers: For example, down-1, down-2, up-1, up-2 produces two taps, on up-1 and up-2.

See also:

- [TapGestureRecognizer]

## 构造函数

### new

```dart
MultiTapGestureRecognizer({
  Duration longTapDelay = Duration.zero,
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter,
})
```

Creates a multi-tap gesture recognizer.

The [longTapDelay] defaults to [Duration.zero], which means [onLongTapDown] is called immediately after [onTapDown].

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例属性

### longTapDelay
The amount of time between [onTapDown] and [onLongTapDown].

### onLongTapDown
A pointer that might cause a tap is still in contact with the screen at a particular location after [longTapDelay].

### onTap
A tap has occurred.

### onTapCancel
The pointer that previously triggered [onTapDown] will not end up causing a tap.

### onTapDown
A pointer that might cause a tap has contacted the screen at a particular location.

### onTapUp
A pointer that will trigger a tap has stopped contacting the screen at a particular location.

