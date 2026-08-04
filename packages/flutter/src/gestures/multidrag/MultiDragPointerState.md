---
title: MultiDragPointerState
slug: MultiDragPointerState-class
---

Per-pointer state for a [MultiDragGestureRecognizer].

A [MultiDragGestureRecognizer] tracks each pointer separately. The state for each pointer is a subclass of [MultiDragPointerState].

## 构造函数

### new

```dart
MultiDragPointerState(
  Offset initialPosition,
  PointerDeviceKind kind,
  DeviceGestureSettings? gestureSettings,
)
```

Creates per-pointer state for a [MultiDragGestureRecognizer].

## 实例属性

### gestureSettings
Device specific gesture configuration that should be preferred over framework constants.

These settings are commonly retrieved from a [MediaQuery].

### initialPosition
The global coordinates of the pointer when the pointer contacted the screen.

### kind
The kind of pointer performing the multi-drag gesture.

Used by subclasses to determine the appropriate hit slop, for example.

### pendingDelta
no setter
The offset of the pointer from the last position that was reported to the client.

After the pointer contacts the screen, the pointer might move some distance before this movement will be recognized as a drag. This field accumulates that movement so that we can report it to the client after the drag starts.

## 实例方法

### accepted

```dart
void accepted(GestureMultiDragStartCallback starter)
```

Called when the gesture was accepted.

Either immediately or at some future point before the gesture is disposed, call starter(), passing it initialPosition, to start the drag.

### checkForResolutionAfterMove

```dart
void checkForResolutionAfterMove()
```

Override this to call resolve() if the drag should be accepted or rejected. This is called when a pointer movement is received, but only if the gesture has not yet been resolved.

### dispose

```dart
void dispose()
```

Releases any resources used by the object.

### rejected

```dart
void rejected()
```

Called when the gesture was rejected.

The [dispose] method will be called immediately following this.

### resolve

```dart
void resolve(GestureDisposition disposition)
```

Resolve this pointer's entry in the [GestureArenaManager] with the given disposition.

