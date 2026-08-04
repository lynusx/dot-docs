---
title: DeviceGestureSettings
slug: DeviceGestureSettings-class
---

The device specific gesture settings scaled into logical pixels.

This configuration can be retrieved from the window, or more commonly from a [MediaQuery] widget.

See also:

- [ui.GestureSettings], the configuration that this is derived from.

## 构造函数

### new

```dart
const DeviceGestureSettings({double? touchSlop})
```

Create a new [DeviceGestureSettings] with configured settings in logical pixels.

### fromView

```dart
DeviceGestureSettings.fromView(ui.FlutterView view)
```

Create a new [DeviceGestureSettings] from the provided [view].

## 实例属性

### panSlop
no setter
The touch slop value for pan gestures, in logical pixels, or `null` if it was not set.

### touchSlop
The touch slop value in logical pixels, or `null` if it was not set.

