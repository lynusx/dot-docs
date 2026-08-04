---
title: PlatformViewController
slug: PlatformViewController-class
---

An interface for controlling a single platform view.

Used by [PlatformViewSurface] to interface with the platform view it embeds.

## 实例属性

### awaitingCreation
no setter
True if [create] has not been successfully called the platform view.

This can indicate either that [create] was never called, or that [create] was deferred for implementation-specific reasons.

A `false` return value does not necessarily indicate that the [Future] returned by [create] has completed, only that creation has been started.

### viewId
no setter
The viewId associated with this controller.

The viewId should always be unique and non-negative.

See also:

- [PlatformViewsRegistry], which is a helper for managing platform view IDs.

## 实例方法

### clearFocus

```dart
Future<void> clearFocus()
```

Clears the view's focus on the platform side.

### create

```dart
Future<void> create({Size? size, Offset? position})
```

Creates the platform view with the initial [size].

[size] is the view's initial size in logical pixel. [size] can be omitted if the concrete implementation doesn't require an initial size to create the platform view.

[position] is the view's initial position in logical pixels. [position] can be omitted if the concrete implementation doesn't require an initial position.

### dispatchPointerEvent

```dart
Future<void> dispatchPointerEvent(PointerEvent event)
```

Dispatches the `event` to the platform view.

### dispose

```dart
Future<void> dispose()
```

Disposes the platform view.

The [PlatformViewController] is unusable after calling dispose.

