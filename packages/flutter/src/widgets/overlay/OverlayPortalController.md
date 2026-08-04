---
title: OverlayPortalController
slug: OverlayPortalController-class
---

A class to show, hide and bring to top an [OverlayPortal]'s overlay child in the target [Overlay].

A [OverlayPortalController] can only be given to at most one [OverlayPortal] at a time. When an [OverlayPortalController] is moved from one [OverlayPortal] to another, its [isShowing] state does not carry over.

[OverlayPortalController.show] and [OverlayPortalController.hide] can be called even before the controller is assigned to any [OverlayPortal], but they typically should not be called while the widget tree is being rebuilt.

## 构造函数

### new

```dart
OverlayPortalController({String? debugLabel})
```

Creates an [OverlayPortalController], optionally with a String identifier `debugLabel`.

## 实例属性

### isShowing
no setter
Whether the associated [OverlayPortal] should build and show its overlay child, using its `overlayChildBuilder`.

## 实例方法

### hide

```dart
void hide()
```

Hide the [OverlayPortal]'s overlay child.

Once hidden, the overlay child will be removed from the widget tree the next time the widget tree rebuilds, and stateful widgets in the overlay child may lose states as a result.

This method should typically not be called while the widget tree is being rebuilt.

### show

```dart
void show()
```

Show the overlay child of the [OverlayPortal] this controller is attached to, at the top of the target [Overlay].

When there are more than one [OverlayPortal]s that target the same [Overlay], the overlay child of the last [OverlayPortal] to have called [show] appears at the top level, unobstructed.

If [isShowing] is already true, calling this method brings the overlay child it controls to the top.

This method should typically not be called while the widget tree is being rebuilt.

### toggle

```dart
void toggle()
```

Convenience method for toggling the current [isShowing] status.

This method should typically not be called while the widget tree is being rebuilt.

