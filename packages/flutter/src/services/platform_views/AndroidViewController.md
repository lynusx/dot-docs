---
title: AndroidViewController
slug: AndroidViewController-class
---

控制一个使用 GL 纹理合成的 Android 视图。

通常使用 [PlatformViewsService.initAndroidView] 创建。

## 静态属性

### kActionCancel

当一个 motion event 被取消时的操作代码。

对应 Android 的 [MotionEvent.ACTION_CANCEL](https://developer.android.com/reference/android/view/MotionEvent#ACTION_CANCEL)

### kActionDown

当主指针触碰屏幕时的操作代码。

对应 Android 的 [MotionEvent.ACTION_DOWN](https://developer.android.com/reference/android/view/MotionEvent#ACTION_DOWN)

### kActionMove

当事件只包含指针移动信息时的操作代码。

对应 Android 的 [MotionEvent.ACTION_MOVE](https://developer.android.com/reference/android/view/MotionEvent#ACTION_MOVE)

### kActionPointerDown

当次指针触碰屏幕时的操作代码。

对应 Android 的 [MotionEvent.ACTION_POINTER_DOWN](https://developer.android.com/reference/android/view/MotionEvent#ACTION_POINTER_DOWN)

### kActionPointerUp

当次指针停止触碰屏幕时的操作代码。

对应 Android 的 [MotionEvent.ACTION_POINTER_UP](https://developer.android.com/reference/android/view/MotionEvent#ACTION_POINTER_UP)

### kActionUp

当主指针停止触碰屏幕时的操作代码。

对应 Android 的 [MotionEvent.ACTION_UP](https://developer.android.com/reference/android/view/MotionEvent#ACTION_UP)

### kAndroidLayoutDirectionLtr

对应 Android 的 [View.LAYOUT_DIRECTION_LTR](https://developer.android.com/reference/android/view/View.html#LAYOUT_DIRECTION_LTR) 值。

### kAndroidLayoutDirectionRtl

对应 Android 的 [View.LAYOUT_DIRECTION_RTL](https://developer.android.com/reference/android/view/View.html#LAYOUT_DIRECTION_RTL) 值。

### kInputDeviceSourceMouse

对应 Android 的 [InputDevice.SOURCE_MOUSE](https://developer.android.com/reference/android/view/InputDevice#SOURCE_MOUSE)

### kInputDeviceSourceStylus

对应 Android 的 [InputDevice.SOURCE_STYLUS](https://developer.android.com/reference/android/view/InputDevice#SOURCE_STYLUS)

### kInputDeviceSourceTouchPad

对应 Android 的 [InputDevice.SOURCE_TOUCHPAD](https://developer.android.com/reference/android/view/InputDevice#SOURCE_TOUCHPAD)

### kInputDeviceSourceTouchScreen

对应 Android 的 [InputDevice.SOURCE_TOUCHSCREEN](https://developer.android.com/reference/android/view/InputDevice#SOURCE_TOUCHSCREEN)

### kInputDeviceSourceUnknown

对应 Android 的 [InputDevice.SOURCE_UNKNOWN](https://developer.android.com/reference/android/view/InputDevice#SOURCE_UNKNOWN)

## 静态方法

### pointerAction

```dart
int pointerAction(int pointerId, int action)
```

为某个带索引的指针，创建一个经过掩码处理的 Android MotionEvent action 值。

## 实例属性

### createdCallbacks

无设置器
在平台视图创建完成后被调用的已创建回调。

### isCreated

无设置器
该平台视图是否已经被创建。

### pointTransformer

无设置器
将给定的点从以逻辑像素表示的全局坐标系，转换为此盒（box）的局部坐标系。

这是将 [PointerEvent] 转换为 [AndroidMotionEvent] 所必需的。通常通过使用 [RenderBox.globalToLocal] 来提供。

### requiresViewComposition

无设置器
如果该视图需要原生视图合成而非使用纹理进行渲染，则为 true。

此值可能在 [create] 过程中发生变化，但在该调用返回的 future 完成后不会再变化。

### textureId

无设置器
返回该 Android 视图正在渲染的纹理条目 ID（texture entry id）。

如果该 Android 视图尚未成功创建、已被释放，或该实现未使用纹理，则返回 null。

### viewId

重写
由此控制器所控制的 Android 视图的唯一标识符。

## 实例方法

### addOnPlatformViewCreatedListener

```dart
void addOnPlatformViewCreatedListener(
  PlatformViewCreatedCallback listener,
)
```

添加一个回调，该回调将在平台视图创建完成后被调用。

### clearFocus

```dart
Future<void> clearFocus()
```

重写
如果 Android View 已获得焦点，则清除其焦点。

### dispatchPointerEvent

```dart
Future<void> dispatchPointerEvent(PointerEvent event)
```

重写
转换 [PointerEvent]，并向该视图发送一个 Android [MotionEvent](https://developer.android.com/reference/android/view/MotionEvent)。

此方法只有在为 [AndroidViewController.pointTransformer] 提供了 [PointTransformer] 时才能使用，否则会抛出 [AssertionError]。若要在没有 [PointTransformer] 的情况下发送 `MotionEvent`，请参见 [AndroidViewController.sendMotionEvent]。

Android MotionEvent 对象是通过 [MotionEvent.obtain](<https://developer.android.com/reference/android/view/MotionEvent.html#obtain(long,%20long,%20int,%20float,%20float,%20float,%20float,%20int,%20float,%20float,%20int,%20int)>) 创建的。有关参数的说明，请参见 [MotionEvent.obtain](<https://developer.android.com/reference/android/view/MotionEvent.html#obtain(long,%20long,%20int,%20float,%20float,%20float,%20float,%20int,%20float,%20float,%20int,%20int)>) 的文档。

### dispose

```dart
Future<void> dispose()
```

重写
释放该 Android 视图。

调用此方法后，[AndroidViewController] 对象将不可再使用。该平台视图的标识符在视图被释放后不能重复使用。

### removeOnPlatformViewCreatedListener

```dart
void removeOnPlatformViewCreatedListener(
  PlatformViewCreatedCallback listener,
)
```

移除通过 [addOnPlatformViewCreatedListener] 添加的回调。

### sendMotionEvent

```dart
Future<void> sendMotionEvent(AndroidMotionEvent event)
```

向该视图发送一个 Android [MotionEvent](https://developer.android.com/reference/android/view/MotionEvent)。

Android MotionEvent 对象是通过 [MotionEvent.obtain](<https://developer.android.com/reference/android/view/MotionEvent.html#obtain(long,%20long,%20int,%20float,%20float,%20float,%20float,%20int,%20float,%20float,%20int,%20int)>) 创建的。有关参数的说明，请参见 [MotionEvent.obtain](<https://developer.android.com/reference/android/view/MotionEvent.html#obtain(long,%20long,%20int,%20float,%20float,%20float,%20float,%20int,%20float,%20float,%20int,%20int)>) 的文档。

若要发送 [PointerEvent]，请参见 [AndroidViewController.dispatchPointerEvent]。

### setLayoutDirection

```dart
Future<void> setLayoutDirection(TextDirection layoutDirection)
```

设置该 Android 视图的布局方向。

### setOffset

```dart
Future<void> setOffset(Offset off)
```

设置该平台视图的偏移量。

[off] 是该视图新的偏移量，以逻辑像素为单位。

在 Android 上，这使得 Android 原生视图能够在屏幕上与 Flutter 框架中的平台视图组件相同的位置绘制无障碍（a11y）高亮。

### setSize

```dart
Future<Size> setSize(Size size)
```

设置该 Android View 的大小。

[size] 是该视图新的大小，以逻辑像素为单位，必须大于零。

首次设置大小会触发该 Android 视图的创建。

返回承载平台视图像素写入目标纹理的缓冲区大小，以逻辑像素为单位。

该缓冲区大小可能与 [size] 相同，也可能不同。

因此，使用方应当使用 [size] 对纹理进行裁剪，同时使用返回值来设置纹理的大小。
