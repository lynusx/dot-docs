---
title: GestureRecognizer
slug: GestureRecognizer-class
---

所有手势识别器的继承基类。

提供了一套基础 API，供那些需要与手势识别器打交道、但不关心具体手势识别细节的类使用。

另请参阅：

- [GestureDetector]，用于检测内置手势的组件。
- [RawGestureDetector]，用于检测自定义手势的组件。
- [debugPrintRecognizerCallbacksTrace]，可以设置的标志，用于帮助调试手势识别器相关的问题。

## 构造函数

### new

```dart
GestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter = _defaultButtonAcceptBehavior,
})
```

初始化手势识别器。

该参数是可选的，仅用于调试目的（例如出现在 [toString] 的序列化输出中）。

{@template flutter.gestures.GestureRecognizer.supportedDevices}
可以通过提供可选的 [supportedDevices] 参数，将此识别器限制为只响应特定的一组 [PointerDeviceKind]。如果 [supportedDevices] 为 null，此识别器将接受来自所有设备类型的指针事件。
{@endtemplate}

## 实例属性

### allowedButtonsFilter

{@template flutter.gestures.multidrag._allowedButtonsFilter}
在交互开始时调用。用于限制自定义点击（例如滚轮点击）的拖动行为。其参数来自 [PointerEvent.buttons]。

由于 [kPrimaryButton]、[kSecondaryButton] 等常量以整数形式表示，位运算能够帮助过滤按钮的按下方式。例如，如果用户同时按下主按钮和次按钮，默认行为会返回 false。以下代码接受任何包含主按钮的按下组合：`(int buttons) => buttons & kPrimaryButton != 0`。

当此值为 `(int buttons) => false` 时，不允许任何交互；当此值为 `(int buttons) => true` 时，允许所有交互。

默认允许所有按钮。
{@endtemplate}

### debugDescription

无 setter
返回一段非常简短、易读的描述，说明此识别器所寻找的手势，例如 “tap” 或 “horizontal drag”。

### debugOwner

此识别器的所有者。

用于在 [toString] 的序列化输出中报告创建此手势识别器所属的对象，以辅助调试。

### gestureSettings

针对设备手势的可选的设备专属配置，会优先于框架默认值生效。

### supportedDevices

允许被识别的设备类型，由构造函数中的 `supportedDevices` 参数，或目前已弃用的 `kind` 参数提供。两者不能同时设置。如果两者都为 null，则会跟踪并识别来自所有设备类型的事件。

## 实例方法

### addAllowedPointer

```dart
void addAllowedPointer(PointerDownEvent event)
```

注册一个已被此手势识别器检查并确认允许的新指针。

[GestureRecognizer] 的子类应当重写此方法，而不是 [addPointer]，因为 [addPointer] 会针对每个被添加的指针调用，而 [addAllowedPointer] 只会针对此识别器所允许的指针调用。

### addAllowedPointerPanZoom

```dart
void addAllowedPointerPanZoom(PointerPanZoomStartEvent event)
```

注册一个已被此手势识别器检查并确认允许的新指针平移/缩放（pan/zoom）操作。

[GestureRecognizer] 的子类应当重写此方法，而不是 [addPointerPanZoom]，因为 [addPointerPanZoom] 会针对每个被添加的指针调用，而 [addAllowedPointerPanZoom] 只会针对此识别器所允许的指针调用。

### addPointer

```dart
void addPointer(PointerDownEvent event)
```

注册一个可能与此手势检测器相关的新指针。

此手势识别器的所有者会针对每个应被此手势考虑的指针，使用其 PointerDownEvent 调用 addPointer()。

之后，GestureRecognizer 有责任将自身添加到全局指针路由器（参见 [PointerRouter]）以接收该指针的后续事件，并将该指针添加到全局手势竞技场管理器（参见 [GestureArenaManager]）以对其进行跟踪。

此方法会针对每一个被添加的指针调用。在大多数情况下，你应该重写 [addAllowedPointer] 而不是此方法。

### addPointerPanZoom

```dart
void addPointerPanZoom(PointerPanZoomStartEvent event)
```

注册一个可能与此手势检测器相关的新指针平移/缩放（pan/zoom）操作。

指针平移/缩放是一系列事件，携带了来自多指触控板手势的平移、缩放和旋转数据。

此手势识别器的所有者会针对每个应被此手势考虑的指针，使用其 PointerPanZoomStartEvent 调用 addPointerPanZoom()。

之后，GestureRecognizer 有责任将自身添加到全局指针路由器（参见 [PointerRouter]）以接收该指针的后续事件，并将该指针添加到全局手势竞技场管理器（参见 [GestureArenaManager]）以对其进行跟踪。

此方法会针对每一个被添加的指针调用。在大多数情况下，你应该重写 [addAllowedPointerPanZoom] 而不是此方法。

### dispose

```dart
void dispose()
```

释放该对象使用的所有资源。

当此手势识别器的所有者不再需要该对象时（例如某个手势识别器正从 [GestureDetector] 中注销时，GestureDetector 组件会调用此方法），会调用此方法。

### getButtonsForPointer

```dart
int getButtonsForPointer(int pointer)
```

对于给定的指针 ID，返回与其关联的按钮。

该指针 ID 应当是有效的，即已经收到过与其相关的事件。

### getKindForPointer

```dart
PointerDeviceKind getKindForPointer(int pointer)
```

对于给定的指针 ID，返回与其关联的设备类型。

该指针 ID 应当是有效的，即已经收到过带有该指针 ID 的事件。

### handleNonAllowedPointer

```dart
void handleNonAllowedPointer(PointerDownEvent event)
```

处理一个被添加、但不被此识别器允许的指针。

子类可以重写此方法并拒绝该手势。

参见：

- [OneSequenceGestureRecognizer.handleNonAllowedPointer]。

### handleNonAllowedPointerPanZoom

```dart
void handleNonAllowedPointerPanZoom(PointerPanZoomStartEvent event)
```

处理一个被添加、但不被此识别器允许的指针平移/缩放操作。

子类可以重写此方法并拒绝该手势。

### invokeCallback

```dart
T? invokeCallback(
  String name,
  RecognizerCallback<T> callback, {
  String Function()? debugReport,
})
```

调用应用提供的回调，并捕获、记录其中抛出的任何异常。

`name` 参数只在报告异常时才会被使用，其他情况下会被忽略。

`debugReport` 参数是可选的，在 [debugPrintRecognizerCallbacksTrace] 为 true 时使用。如果指定，它必须是一个返回字符串的回调，该字符串描述了有用的调试信息，例如传递给该回调的参数。

### isPointerAllowed

```dart
bool isPointerAllowed(PointerDownEvent event)
```

检查此识别器是否允许跟踪某个指针。

### isPointerPanZoomAllowed

```dart
bool isPointerPanZoomAllowed(PointerPanZoomStartEvent event)
```

检查此识别器是否允许跟踪某个指针平移/缩放操作。
