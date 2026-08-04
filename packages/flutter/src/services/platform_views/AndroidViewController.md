---
title: AndroidViewController
slug: AndroidViewController-class
---

Controls an Android view that is composed using a GL texture.

Typically created with [PlatformViewsService.initAndroidView].

## 静态属性

### kActionCancel
Action code for when a motion event has been canceled.

Android's [MotionEvent.ACTION_CANCEL](https://developer.android.com/reference/android/view/MotionEvent#ACTION_CANCEL)

### kActionDown
Action code for when a primary pointer touched the screen.

Android's [MotionEvent.ACTION_DOWN](https://developer.android.com/reference/android/view/MotionEvent#ACTION_DOWN)

### kActionMove
Action code for when the event only includes information about pointer movement.

Android's [MotionEvent.ACTION_MOVE](https://developer.android.com/reference/android/view/MotionEvent#ACTION_MOVE)

### kActionPointerDown
Action code for when a secondary pointer touched the screen.

Android's [MotionEvent.ACTION_POINTER_DOWN](https://developer.android.com/reference/android/view/MotionEvent#ACTION_POINTER_DOWN)

### kActionPointerUp
Action code for when a secondary pointer stopped touching the screen.

Android's [MotionEvent.ACTION_POINTER_UP](https://developer.android.com/reference/android/view/MotionEvent#ACTION_POINTER_UP)

### kActionUp
Action code for when a primary pointer stopped touching the screen.

Android's [MotionEvent.ACTION_UP](https://developer.android.com/reference/android/view/MotionEvent#ACTION_UP)

### kAndroidLayoutDirectionLtr
Android's [View.LAYOUT_DIRECTION_LTR](https://developer.android.com/reference/android/view/View.html#LAYOUT_DIRECTION_LTR) value.

### kAndroidLayoutDirectionRtl
Android's [View.LAYOUT_DIRECTION_RTL](https://developer.android.com/reference/android/view/View.html#LAYOUT_DIRECTION_RTL) value.

### kInputDeviceSourceMouse
Android's [InputDevice.SOURCE_MOUSE](https://developer.android.com/reference/android/view/InputDevice#SOURCE_MOUSE)

### kInputDeviceSourceStylus
Android's [InputDevice.SOURCE_STYLUS](https://developer.android.com/reference/android/view/InputDevice#SOURCE_STYLUS)

### kInputDeviceSourceTouchPad
Android's [InputDevice.SOURCE_TOUCHPAD](https://developer.android.com/reference/android/view/InputDevice#SOURCE_TOUCHPAD)

### kInputDeviceSourceTouchScreen
Android's [InputDevice.SOURCE_TOUCHSCREEN](https://developer.android.com/reference/android/view/InputDevice#SOURCE_TOUCHSCREEN)

### kInputDeviceSourceUnknown
Android's [InputDevice.SOURCE_UNKNOWN](https://developer.android.com/reference/android/view/InputDevice#SOURCE_UNKNOWN)

## 静态方法

### pointerAction

```dart
int pointerAction(int pointerId, int action)
```

Creates a masked Android MotionEvent action value for an indexed pointer.

## 实例属性

### createdCallbacks
no setter
The created callbacks that are invoked after the platform view has been created.

### isCreated
no setter
Whether the platform view has already been created.

### pointTransformer
no setter
Converts a given point from the global coordinate system in logical pixels to the local coordinate system for this box.

This is required to convert a [PointerEvent] to an [AndroidMotionEvent]. It is typically provided by using [RenderBox.globalToLocal].

### requiresViewComposition
no setter
True if the view requires native view composition rather than using a texture to render.

This value may change during [create], but will not change after that call's future has completed.

### textureId
no setter
Returns the texture entry id that the Android view is rendering into.

Returns null if the Android view has not been successfully created, if it has been disposed, or if the implementation does not use textures.

### viewId
override
The unique identifier of the Android view controlled by this controller.

## 实例方法

### addOnPlatformViewCreatedListener

```dart
void addOnPlatformViewCreatedListener(
  PlatformViewCreatedCallback listener,
)
```

Adds a callback that will get invoke after the platform view has been created.

### clearFocus

```dart
Future<void> clearFocus()
```

override
Clears the focus from the Android View if it is focused.

### dispatchPointerEvent

```dart
Future<void> dispatchPointerEvent(PointerEvent event)
```

override
Converts the [PointerEvent] and sends an Android [MotionEvent](https://developer.android.com/reference/android/view/MotionEvent) to the view.

This method can only be used if a [PointTransformer] is provided to [AndroidViewController.pointTransformer]. Otherwise, an [AssertionError] is thrown. See [AndroidViewController.sendMotionEvent] for sending a `MotionEvent` without a [PointTransformer].

The Android MotionEvent object is created with [MotionEvent.obtain](https://developer.android.com/reference/android/view/MotionEvent.html#obtain(long,%20long,%20int,%20float,%20float,%20float,%20float,%20int,%20float,%20float,%20int,%20int)). See documentation of [MotionEvent.obtain](https://developer.android.com/reference/android/view/MotionEvent.html#obtain(long,%20long,%20int,%20float,%20float,%20float,%20float,%20int,%20float,%20float,%20int,%20int)) for description of the parameters.

### dispose

```dart
Future<void> dispose()
```

override
Disposes the Android view.

The [AndroidViewController] object is unusable after calling this. The identifier of the platform view cannot be reused after the view is disposed.

### removeOnPlatformViewCreatedListener

```dart
void removeOnPlatformViewCreatedListener(
  PlatformViewCreatedCallback listener,
)
```

Removes a callback added with [addOnPlatformViewCreatedListener].

### sendMotionEvent

```dart
Future<void> sendMotionEvent(AndroidMotionEvent event)
```

Sends an Android [MotionEvent](https://developer.android.com/reference/android/view/MotionEvent) to the view.

The Android MotionEvent object is created with [MotionEvent.obtain](https://developer.android.com/reference/android/view/MotionEvent.html#obtain(long,%20long,%20int,%20float,%20float,%20float,%20float,%20int,%20float,%20float,%20int,%20int)). See documentation of [MotionEvent.obtain](https://developer.android.com/reference/android/view/MotionEvent.html#obtain(long,%20long,%20int,%20float,%20float,%20float,%20float,%20int,%20float,%20float,%20int,%20int)) for description of the parameters.

See [AndroidViewController.dispatchPointerEvent] for sending a [PointerEvent].

### setLayoutDirection

```dart
Future<void> setLayoutDirection(TextDirection layoutDirection)
```

Sets the layout direction for the Android view.

### setOffset

```dart
Future<void> setOffset(Offset off)
```

Sets the offset of the platform view.

[off] is the view's new offset in logical pixel.

On Android, this allows the Android native view to draw the a11y highlights in the same location on the screen as the platform view widget in the Flutter framework.

### setSize

```dart
Future<Size> setSize(Size size)
```

Sizes the Android View.

[size] is the view's new size in logical pixel. It must be greater than zero.

The first time a size is set triggers the creation of the Android view.

Returns the buffer size in logical pixel that backs the texture where the platform view pixels are written to.

The buffer size may or may not be the same as [size].

As a result, consumers are expected to clip the texture using [size], while using the return value to size the texture.

