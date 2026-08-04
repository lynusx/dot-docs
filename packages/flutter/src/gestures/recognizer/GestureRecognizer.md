---
title: GestureRecognizer
slug: GestureRecognizer-class
---

The base class that all gesture recognizers inherit from.

Provides a basic API that can be used by classes that work with gesture recognizers but don't care about the specific details of the gestures recognizers themselves.

See also:

- [GestureDetector], the widget that is used to detect built-in gestures.
- [RawGestureDetector], the widget that is used to detect custom gestures.
- [debugPrintRecognizerCallbacksTrace], a flag that can be set to help debug issues with gesture recognizers.

## 构造函数

### new

```dart
GestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter = _defaultButtonAcceptBehavior,
})
```

Initializes the gesture recognizer.

The argument is optional and is only used for debug purposes (e.g. in the [toString] serialization).

{@template flutter.gestures.GestureRecognizer.supportedDevices}
It's possible to limit this recognizer to a specific set of [PointerDeviceKind]s by providing the optional [supportedDevices] argument. If [supportedDevices] is null, the recognizer will accept pointer events from all device kinds.
{@endtemplate}

## 实例属性

### allowedButtonsFilter
{@template flutter.gestures.multidrag._allowedButtonsFilter}
Called when interaction starts. This limits the dragging behavior for custom clicks (such as scroll click). Its parameter comes from [PointerEvent.buttons].

Due to how [kPrimaryButton], [kSecondaryButton], etc., use integers, bitwise operations can help filter how buttons are pressed. For example, if someone simultaneously presses the primary and secondary buttons, the default behavior will return false. The following code accepts any button press with primary: `(int buttons) => buttons & kPrimaryButton != 0`.

When value is `(int buttons) => false`, allow no interactions. When value is `(int buttons) => true`, allow all interactions.

Defaults to all buttons.
{@endtemplate}

### debugDescription
no setter
Returns a very short pretty description of the gesture that the recognizer looks for, like 'tap' or 'horizontal drag'.

### debugOwner
The recognizer's owner.

This is used in the [toString] serialization to report the object for which this gesture recognizer was created, to aid in debugging.

### gestureSettings
Optional device specific configuration for device gestures that will take precedence over framework defaults.

### supportedDevices
The kind of devices that are allowed to be recognized as provided by `supportedDevices` in the constructor, or the currently deprecated `kind`. These cannot both be set. If both are null, events from all device kinds will be tracked and recognized.

## 实例方法

### addAllowedPointer

```dart
void addAllowedPointer(PointerDownEvent event)
```

Registers a new pointer that's been checked to be allowed by this gesture recognizer.

Subclasses of [GestureRecognizer] are supposed to override this method instead of [addPointer] because [addPointer] will be called for each pointer being added while [addAllowedPointer] is only called for pointers that are allowed by this recognizer.

### addAllowedPointerPanZoom

```dart
void addAllowedPointerPanZoom(PointerPanZoomStartEvent event)
```

Registers a new pointer pan/zoom that's been checked to be allowed by this gesture recognizer.

Subclasses of [GestureRecognizer] are supposed to override this method instead of [addPointerPanZoom] because [addPointerPanZoom] will be called for each pointer being added while [addAllowedPointerPanZoom] is only called for pointers that are allowed by this recognizer.

### addPointer

```dart
void addPointer(PointerDownEvent event)
```

Registers a new pointer that might be relevant to this gesture detector.

The owner of this gesture recognizer calls addPointer() with the PointerDownEvent of each pointer that should be considered for this gesture.

It's the GestureRecognizer's responsibility to then add itself to the global pointer router (see [PointerRouter]) to receive subsequent events for this pointer, and to add the pointer to the global gesture arena manager (see [GestureArenaManager]) to track that pointer.

This method is called for each and all pointers being added. In most cases, you want to override [addAllowedPointer] instead.

### addPointerPanZoom

```dart
void addPointerPanZoom(PointerPanZoomStartEvent event)
```

Registers a new pointer pan/zoom that might be relevant to this gesture detector.

A pointer pan/zoom is a stream of events that conveys data covering pan, zoom, and rotate data from a multi-finger trackpad gesture.

The owner of this gesture recognizer calls addPointerPanZoom() with the PointerPanZoomStartEvent of each pointer that should be considered for this gesture.

It's the GestureRecognizer's responsibility to then add itself to the global pointer router (see [PointerRouter]) to receive subsequent events for this pointer, and to add the pointer to the global gesture arena manager (see [GestureArenaManager]) to track that pointer.

This method is called for each and all pointers being added. In most cases, you want to override [addAllowedPointerPanZoom] instead.

### dispose

```dart
void dispose()
```

Releases any resources used by the object.

This method is called by the owner of this gesture recognizer when the object is no longer needed (e.g. when a gesture recognizer is being unregistered from a [GestureDetector], the GestureDetector widget calls this method).

### getButtonsForPointer

```dart
int getButtonsForPointer(int pointer)
```

For a given pointer ID, returns the buttons associated with it.

The pointer ID is expected to be valid, meaning an event related to it has been received.

### getKindForPointer

```dart
PointerDeviceKind getKindForPointer(int pointer)
```

For a given pointer ID, returns the device kind associated with it.

The pointer ID is expected to be a valid one i.e. an event was received with that pointer ID.

### handleNonAllowedPointer

```dart
void handleNonAllowedPointer(PointerDownEvent event)
```

Handles a pointer being added that's not allowed by this recognizer.

Subclasses can override this method and reject the gesture.

See:
- [OneSequenceGestureRecognizer.handleNonAllowedPointer].

### handleNonAllowedPointerPanZoom

```dart
void handleNonAllowedPointerPanZoom(PointerPanZoomStartEvent event)
```

Handles a pointer pan/zoom being added that's not allowed by this recognizer.

Subclasses can override this method and reject the gesture.

### invokeCallback

```dart
T? invokeCallback(
  String name,
  RecognizerCallback<T> callback, {
  String Function()? debugReport,
})
```

Invoke a callback provided by the application, catching and logging any exceptions.

The `name` argument is ignored except when reporting exceptions.

The `debugReport` argument is optional and is used when [debugPrintRecognizerCallbacksTrace] is true. If specified, it must be a callback that returns a string describing useful debugging information, e.g. the arguments passed to the callback.

### isPointerAllowed

```dart
bool isPointerAllowed(PointerDownEvent event)
```

Checks whether or not a pointer is allowed to be tracked by this recognizer.

### isPointerPanZoomAllowed

```dart
bool isPointerPanZoomAllowed(PointerPanZoomStartEvent event)
```

Checks whether or not a pointer pan/zoom is allowed to be tracked by this recognizer.

