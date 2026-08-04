---
title: ScaleGestureRecognizer
slug: ScaleGestureRecognizer-class
---

Recognizes a scale gesture.

[ScaleGestureRecognizer] tracks the pointers in contact with the screen and calculates their focal point, indicated scale, and rotation. When a focal point is established, the recognizer calls [onStart]. As the focal point, scale, and rotation change, the recognizer calls [onUpdate]. When the pointers are no longer in contact with the screen, the recognizer calls [onEnd].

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

Create a gesture recognizer for interactions intended for scaling content.

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例属性

### dragStartBehavior
Determines what point is used as the starting point in all calculations involving this gesture.

When set to [DragStartBehavior.down], the scale is calculated starting from the position where the pointer first contacted the screen.

When set to [DragStartBehavior.start], the scale is calculated starting from the position where the scale gesture began. The scale gesture may begin after the time that the pointer first contacted the screen if there are multiple listeners competing for the gesture. In that case, the gesture arena waits to determine whether or not the gesture is a scale gesture before giving the gesture to this GestureRecognizer. This happens in the case of nested GestureDetectors, for example.

Defaults to [DragStartBehavior.down].

See also:

- https://flutter.dev/to/gesture-disambiguation, which provides more information about the gesture arena.

### onEnd
The pointers are no longer in contact with the screen.

### onStart
The pointers in contact with the screen have established a focal point and initial scale of 1.0.

This won't be called until the gesture arena has determined that this GestureRecognizer has won the gesture.

See also:

- https://flutter.dev/to/gesture-disambiguation, which provides more information about the gesture arena.

### onUpdate
The pointers in contact with the screen have indicated a new focal point and/or scale.

### pointerCount
no setter
The number of pointers being tracked by the gesture recognizer.

Typically this is the number of fingers being used to pan the widget using the gesture recognizer.

### trackpadScrollCausesScale
{@template flutter.gestures.scale.trackpadScrollCausesScale}
Whether scrolling up/down on a trackpad should cause scaling instead of panning.

Defaults to false.
{@endtemplate}

### trackpadScrollToScaleFactor
{@template flutter.gestures.scale.trackpadScrollToScaleFactor}
A factor to control the direction and magnitude of scale when converting trackpad scrolling.

Incoming trackpad pan offsets will be divided by this factor to get scale values. Increasing this offset will reduce the amount of scaling caused by a fixed amount of trackpad scrolling.

Defaults to [kDefaultTrackpadScrollToScaleFactor].
{@endtemplate}

