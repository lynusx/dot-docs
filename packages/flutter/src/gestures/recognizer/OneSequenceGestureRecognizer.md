---
title: OneSequenceGestureRecognizer
slug: OneSequenceGestureRecognizer-class
---

Base class for gesture recognizers that can only recognize one gesture at a time. For example, a single [TapGestureRecognizer] can never recognize two taps happening simultaneously, even if multiple pointers are placed on the same widget.

This is in contrast to, for instance, [MultiTapGestureRecognizer], which manages each pointer independently and can consider multiple simultaneous touches to each result in a separate tap.

## 构造函数

### new

```dart
OneSequenceGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter,
})
```

Initialize the object.

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例属性

### team
no setter
The team that this recognizer belongs to, if any.

If [team] is null, this recognizer competes directly in the [GestureArenaManager] to recognize a sequence of pointer events as a gesture. If [team] is non-null, this recognizer competes in the arena in a group with other recognizers on the same team.

A recognizer can be assigned to a team only when it is not participating in the arena. For example, a common time to assign a recognizer to a team is shortly after creating the recognizer.

### team
The [team] can only be set once.

## 实例方法

### didStopTrackingLastPointer

```dart
void didStopTrackingLastPointer(int pointer)
```

Called when the number of pointers this recognizer is tracking changes from one to zero.

The given pointer ID is the ID of the last pointer this recognizer was tracking.

### handleEvent

```dart
void handleEvent(PointerEvent event)
```

Called when a pointer event is routed to this recognizer.

This will be called for every pointer event while the pointer is being tracked. Typically, this recognizer will start tracking the pointer in [addAllowedPointer], which means that [handleEvent] will be called starting with the [PointerDownEvent] that was passed to [addAllowedPointer].

See also:

- [startTrackingPointer], which causes pointer events to be routed to this recognizer.
- [stopTrackingPointer], which stops events from being routed to this recognizer.
- [stopTrackingIfPointerNoLongerDown], which conditionally stops events from being routed to this recognizer.

### resolve

```dart
void resolve(GestureDisposition disposition)
```

Resolves this recognizer's participation in each gesture arena with the given disposition.

### resolvePointer

```dart
void resolvePointer(int pointer, GestureDisposition disposition)
```

Resolves this recognizer's participation in the given gesture arena with the given disposition.

### startTrackingPointer

```dart
void startTrackingPointer(int pointer, [Matrix4? transform])
```

Causes events related to the given pointer ID to be routed to this recognizer.

The pointer events are transformed according to `transform` and then delivered to [handleEvent]. The value for the `transform` argument is usually obtained from [PointerDownEvent.transform] to transform the events from the global coordinate space into the coordinate space of the event receiver. It may be null if no transformation is necessary.

Use [stopTrackingPointer] to remove the route added by this function.

This method also adds this recognizer (or its [team] if it's non-null) to the gesture arena for the specified pointer.

This is called by [OneSequenceGestureRecognizer.addAllowedPointer].

### stopTrackingIfPointerNoLongerDown

```dart
void stopTrackingIfPointerNoLongerDown(PointerEvent event)
```

Stops tracking the pointer associated with the given event if the event is a [PointerUpEvent] or a [PointerCancelEvent] event.

### stopTrackingPointer

```dart
void stopTrackingPointer(int pointer)
```

Stops events related to the given pointer ID from being routed to this recognizer.

If this function reduces the number of tracked pointers to zero, it will call [didStopTrackingLastPointer] synchronously.

Use [startTrackingPointer] to add the routes in the first place.

