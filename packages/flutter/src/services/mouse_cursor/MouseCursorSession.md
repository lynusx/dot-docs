---
title: MouseCursorSession
slug: MouseCursorSession-class
---

Manages the duration that a pointing device should display a specific mouse cursor.

While [MouseCursor] classes describe the kind of cursors, [MouseCursorSession] classes represents a continuous use of the cursor on a pointing device. The [MouseCursorSession] classes can be stateful. For example, a cursor that needs to load resources might want to set a temporary cursor first, then switch to the correct cursor after the load is completed.

A [MouseCursorSession] has the following lifecycle:

- When a pointing device should start displaying a cursor, [MouseTracker] creates a session by calling [MouseCursor.createSession] on the target cursor, and stores it in a table associated with the device.
- [MouseTracker] then immediately calls the session's [activate], where the session should fetch resources and make system calls.
- When the pointing device should start displaying a different cursor, [MouseTracker] calls [dispose] on this session. After [dispose], this session will no longer be used in the future.

## 构造函数

### new

```dart
MouseCursorSession(MouseCursor cursor, int device)
```

Create a session.

## 实例属性

### cursor
The cursor that created this session.

### device
The device ID of the pointing device.

## 实例方法

### activate

```dart
Future<void> activate()
```

Override this method to do the work of changing the cursor of the device.

Called right after this session is created.

This method has full control over the cursor until the [dispose] call, and can make system calls to change the pointer cursor as many times as necessary (usually through [SystemChannels.mouseCursor]). It can also collect resources, and store the result in this object.

### dispose

```dart
void dispose()
```

Called when device stops displaying the cursor.

After this call, this session instance will no longer be used in the future.

When implementing this method in subclasses, you should release resources and prevent [activate] from causing side effects after disposal.

