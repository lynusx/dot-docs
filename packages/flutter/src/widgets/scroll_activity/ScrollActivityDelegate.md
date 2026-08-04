---
title: ScrollActivityDelegate
slug: ScrollActivityDelegate-class
---

A backend for a [ScrollActivity].

Used by subclasses of [ScrollActivity] to manipulate the scroll view that they are acting upon.

See also:

- [ScrollActivity], which uses this class as its delegate.
- [ScrollPositionWithSingleContext], the main implementation of this interface.

## 实例属性

### axisDirection
no setter
The direction in which the scroll view scrolls.

## 实例方法

### applyUserOffset

```dart
void applyUserOffset(double delta)
```

Updates the scroll position by the given amount.

Appropriate for when the user is directly manipulating the scroll position, for example by dragging the scroll view. Typically applies [ScrollPhysics.applyPhysicsToUserOffset] and other transformations that are appropriate for user-driving scrolling.

### goBallistic

```dart
void goBallistic(double velocity)
```

Terminate the current activity and start a ballistic activity with the given velocity.

### goIdle

```dart
void goIdle()
```

Terminate the current activity and start an idle activity.

### setPixels

```dart
double setPixels(double pixels)
```

Update the scroll position to the given pixel value.

Returns the overscroll, if any. See [ScrollPosition.setPixels] for more information.

