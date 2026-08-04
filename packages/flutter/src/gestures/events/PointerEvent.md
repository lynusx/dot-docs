---
title: PointerEvent
slug: PointerEvent-class
---

Base class for touch, stylus, or mouse events.

Pointer events operate in the coordinate space of the screen, scaled to logical pixels. Logical pixels approximate a grid with about 38 pixels per centimeter, or 96 pixels per inch.

This allows gestures to be recognized independent of the precise hardware characteristics of the device. In particular, features such as touch slop (see [kTouchSlop]) can be defined in terms of roughly physical lengths so that the user can shift their finger by the same distance on a high-density display as on a low-resolution device.

For similar reasons, pointer events are not affected by any transforms in the rendering layer. This means that deltas may need to be scaled before being applied to movement within the rendering. For example, if a scrolling list is shown scaled by 2x, the pointer deltas will have to be scaled by the inverse amount if the list is to appear to scroll with the user's finger.

See also:

- [dart:ui.FlutterView.devicePixelRatio], which defines the device's current resolution.
- [Listener], a widget that calls callbacks in response to common pointer events.

## 构造函数

### new

```dart
const PointerEvent({
  int viewId = 0,
  int embedderId = 0,
  Duration timeStamp = Duration.zero,
  int pointer = 0,
  PointerDeviceKind kind = PointerDeviceKind.touch,
  int device = 0,
  Offset position = Offset.zero,
  Offset delta = Offset.zero,
  int buttons = 0,
  bool down = false,
  bool obscured = false,
  double pressure = 1.0,
  double pressureMin = 1.0,
  double pressureMax = 1.0,
  double distance = 0.0,
  double distanceMax = 0.0,
  double size = 0.0,
  double radiusMajor = 0.0,
  double radiusMinor = 0.0,
  double radiusMin = 0.0,
  double radiusMax = 0.0,
  double orientation = 0.0,
  double tilt = 0.0,
  int platformData = 0,
  bool synthesized = false,
  Matrix4? transform,
  PointerEvent? original,
})
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 静态方法

### removePerspectiveTransform

```dart
Matrix4 removePerspectiveTransform(Matrix4 transform)
```

Removes the "perspective" component from `transform`.

When applying the resulting transform matrix to a point with a z-coordinate of zero (which is generally assumed for all points represented by an [Offset]), the other coordinates will get transformed as before, but the new z-coordinate is going to be zero again. This is achieved by setting the third column and third row of the matrix to "0, 0, 1, 0".

### transformDeltaViaPositions

```dart
Offset transformDeltaViaPositions({
  required Offset untransformedEndPosition,
  Offset? transformedEndPosition,
  required Offset untransformedDelta,
  required Matrix4? transform,
})
```

Transforms `untransformedDelta` into the coordinate system described by `transform`.

It uses the provided `untransformedEndPosition` and `transformedEndPosition` of the provided delta to increase accuracy.

If `transform` is null, `untransformedDelta` is returned.

### transformPosition

```dart
Offset transformPosition(Matrix4? transform, Offset position)
```

Returns the transformation of `position` into the coordinate system described by `transform`.

The z-value of `position` is assumed to be 0.0. If `transform` is null, `position` is returned as-is.

## 实例属性

### buttons
Bit field using the *Button constants such as [kPrimaryMouseButton], [kSecondaryStylusButton], etc.

For example, if this has the value 6 and the [kind] is [PointerDeviceKind.invertedStylus], then this indicates an upside-down stylus with both its primary and secondary buttons pressed.

### delta
Distance in logical pixels that the pointer moved since the last [PointerMoveEvent] or [PointerHoverEvent].

This value is always 0.0 for down, up, and cancel events.

See also:

- [localDelta], which is the [delta] transformed into the local coordinate space of the event receiver.

### device
Unique identifier for the pointing device, reused across interactions.

### distance
The distance of the detected object from the input surface.

For instance, this value could be the distance of a stylus or finger from a touch screen, in arbitrary units on an arbitrary (not necessarily linear) scale. If the pointer is down, this is 0.0 by definition.

### distanceMax
The maximum value that [distance] can return for this pointer.

If this input device cannot detect "hover touch" input events, then this will be 0.0.

### distanceMin
no setter
The minimum value that [distance] can return for this pointer.

This value is always 0.0.

### down
Set if the pointer is currently down.

For touch and stylus pointers, this means the object (finger, pen) is in contact with the input surface. For mice, it means a button is pressed.

### embedderId
Unique identifier that ties the [PointerEvent] to the embedder event that created it.

No two pointer events can have the same [embedderId] on platforms that set it. This is different from [pointer] identifier - used for hit-testing, whereas [embedderId] is used to identify the platform event.

On Android this is ID of the underlying [MotionEvent](https://developer.android.com/reference/android/view/MotionEvent).

### kind
The kind of input device for which the event was generated.

### localDelta
no setter
The [delta] transformed into the event receiver's local coordinate system according to [transform].

If this event has not been transformed, [delta] is returned as-is.

See also:

- [delta], which is the distance the pointer moved in the global coordinate system of the screen.

### localPosition
no setter
The [position] transformed into the event receiver's local coordinate system according to [transform].

If this event has not been transformed, [position] is returned as-is. See also:

- [position], which is the position in the global coordinate system of the screen.

### obscured
Set if an application from a different security domain is in any way obscuring this application's window.

This is not currently implemented.

### orientation
The orientation angle of the detected object, in radians.

For [PointerDeviceKind.touch] events:

The angle of the contact ellipse, in radians in the range:

-pi/2 < orientation <= pi/2

...giving the angle of the major axis of the ellipse with the y-axis (negative angles indicating an orientation along the top-left / bottom-right diagonal, positive angles indicating an orientation along the top-right / bottom-left diagonal, and zero indicating an orientation parallel with the y-axis).

For [PointerDeviceKind.stylus] and [PointerDeviceKind.invertedStylus] events:

The angle of the stylus, in radians in the range:

-pi < orientation <= pi

...giving the angle of the axis of the stylus projected onto the input surface, relative to the positive y-axis of that surface (thus 0.0 indicates the stylus, if projected onto that surface, would go from the contact point vertically up in the positive y-axis direction, pi would indicate that the stylus would go down in the negative y-axis direction; pi/4 would indicate that the stylus goes up and to the right, -pi/2 would indicate that the stylus goes to the left, etc).

### original
The original un-transformed [PointerEvent] before any [transform]s were applied.

If [transform] is null or the identity transformation this may be null.

When multiple event receivers in different coordinate spaces receive an event, they all receive the event transformed to their local coordinate space. The [original] property can be used to determine if all those transformed events actually originated from the same pointer interaction.

### platformData
Opaque platform-specific data associated with the event.

### pointer
Unique identifier for the pointer, not reused. Changes for each new pointer down event.

### position
Coordinate of the position of the pointer, in logical pixels in the global coordinate space.

See also:

- [localPosition], which is the [position] transformed into the local coordinate system of the event receiver.

### pressure
The pressure of the touch.

This value is a number ranging from 0.0, indicating a touch with no discernible pressure, to 1.0, indicating a touch with "normal" pressure, and possibly beyond, indicating a stronger touch. For devices that do not detect pressure (e.g. mice), returns 1.0.

### pressureMax
The maximum value that [pressure] can return for this pointer.

For devices that do not detect pressure (e.g. mice), returns 1.0. This will always be a greater than or equal to 1.0.

### pressureMin
The minimum value that [pressure] can return for this pointer.

For devices that do not detect pressure (e.g. mice), returns 1.0. This will always be a number less than or equal to 1.0.

### radiusMajor
The radius of the contact ellipse along the major axis, in logical pixels.

### radiusMax
The maximum value that could be reported for [radiusMajor] and [radiusMinor] for this pointer, in logical pixels.

### radiusMin
The minimum value that could be reported for [radiusMajor] and [radiusMinor] for this pointer, in logical pixels.

### radiusMinor
The radius of the contact ellipse along the minor axis, in logical pixels.

### size
The area of the screen being pressed.

This value is scaled to a range between 0 and 1. It can be used to determine fat touch events. This value is only set on Android and is a device specific approximation within the range of detectable values. So, for example, the value of 0.1 could mean a touch with the tip of the finger, 0.2 a touch with full finger, and 0.3 the full palm.

Because this value uses device-specific range and is uncalibrated, it is of limited use and is primarily retained in order to be able to reconstruct original pointer events for [AndroidView].

### synthesized
Set if the event was synthesized by Flutter.

We occasionally synthesize PointerEvents that aren't exact translations of [PointerData] from the engine to cover small cross-OS discrepancies in pointer behaviors.

For instance, on end events, Android always drops any location changes that happened between its reporting intervals when emitting the end events.

On iOS, minor incorrect location changes from the previous move events can be reported on end events. We synthesize a [PointerEvent] to cover the difference between the 2 events in that case.

### tilt
The tilt angle of the detected object, in radians.

For [PointerDeviceKind.stylus] and [PointerDeviceKind.invertedStylus] events:

The angle of the stylus, in radians in the range:

0 <= tilt <= pi/2

...giving the angle of the axis of the stylus, relative to the axis perpendicular to the input surface (thus 0.0 indicates the stylus is orthogonal to the plane of the input surface, while pi/2 indicates that the stylus is flat on that surface).

### timeStamp
Time of event dispatch, relative to an arbitrary timeline.

### transform
The transformation used to transform this event from the global coordinate space into the coordinate space of the event receiver.

This value affects what is returned by [localPosition] and [localDelta]. If this value is null, it is treated as the identity transformation.

Unlike a paint transform, this transform usually does not contain any "perspective" components, meaning that the third row and the third column of the matrix should be equal to "0, 0, 1, 0". This ensures that [localPosition] describes the point in the local coordinate system of the event receiver at which the user is actually touching the screen.

See also:

- [transformed], which transforms this event into a different coordinate space.

### viewId
The ID of the [FlutterView] which this event originated from.

## 实例方法

### copyWith

```dart
PointerEvent copyWith({
  int? viewId,
  Duration? timeStamp,
  int? pointer,
  PointerDeviceKind? kind,
  int? device,
  Offset? position,
  Offset? delta,
  int? buttons,
  bool? obscured,
  double? pressure,
  double? pressureMin,
  double? pressureMax,
  double? distance,
  double? distanceMax,
  double? size,
  double? radiusMajor,
  double? radiusMinor,
  double? radiusMin,
  double? radiusMax,
  double? orientation,
  double? tilt,
  bool? synthesized,
  int? embedderId,
})
```

Creates a copy of event with the specified properties replaced.

Calling this method on a transformed event will return a new transformed event based on the current [transform] and the provided properties.

### transformed

```dart
PointerEvent transformed(Matrix4? transform)
```

Transforms the event from the global coordinate space into the coordinate space of an event receiver.

The coordinate space of the event receiver is described by `transform`. A null value for `transform` is treated as the identity transformation.

The resulting event will store the base event as [original], delegates most properties to [original], except for [localPosition] and [localDelta], which are calculated based on [transform] on first use and cached.

The method may return the same object instance if for example the transformation has no effect on the event. Otherwise, the resulting event will be a subclass of, but not exactly, the original event class (e.g. [PointerDownEvent.transformed] may return a subclass of [PointerDownEvent]).

Transforms are not commutative, and are based on [original] events. If this method is called on a transformed event, the provided `transform` will override (instead of multiplied onto) the existing [transform] and used to calculate the new [localPosition] and [localDelta].

