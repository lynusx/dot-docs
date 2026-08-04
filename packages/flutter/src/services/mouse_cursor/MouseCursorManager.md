---
title: MouseCursorManager
slug: MouseCursorManager-class
---

Maintains the state of mouse cursors and manages how cursors are searched for.

This is typically created as a global singleton and owned by [MouseTracker].

## 构造函数

### new

```dart
MouseCursorManager(MouseCursor fallbackMouseCursor)
```

Create a [MouseCursorManager] by specifying the fallback cursor.

The `fallbackMouseCursor` must not be [MouseCursor.defer] (typically [SystemMouseCursors.basic]).

## 实例属性

### fallbackMouseCursor
The mouse cursor to use if all cursor candidates choose to defer.

See also:

- [MouseCursor.defer], the mouse cursor object to use to defer.

## 实例方法

### debugDeviceActiveCursor

```dart
MouseCursor? debugDeviceActiveCursor(int device)
```

Returns the active mouse cursor of a device.

The return value is the last [MouseCursor] activated onto this device, even if the activation failed.

Only valid when asserts are enabled. In release builds, always returns null.

### handleDeviceCursorUpdate

```dart
void handleDeviceCursorUpdate(
  int device,
  PointerEvent? triggeringEvent,
  Iterable<MouseCursor> cursorCandidates,
)
```

Handles the changes that cause a pointer device to have a new list of mouse cursor candidates.

This change can be caused by a pointer event, in which case `triggeringEvent` should not be null, or by other changes, such as when a widget has moved under a still mouse, which is detected after the current frame is complete. In either case, `cursorCandidates` should be the list of cursors at the location of the mouse in hit-test order.

