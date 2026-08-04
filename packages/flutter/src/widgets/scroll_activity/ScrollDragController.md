---
title: ScrollDragController
slug: ScrollDragController-class
---

Scrolls a scroll view as the user drags their finger across the screen.

See also:

- [DragScrollActivity], which is the activity the scroll view performs while a drag is underway.

## 构造函数

### new

```dart
ScrollDragController({
  required ScrollActivityDelegate delegate,
  required DragStartDetails details,
  VoidCallback? onDragCanceled,
  double? carriedVelocity,
  double? motionStartDistanceThreshold,
})
```

Creates an object that scrolls a scroll view as the user drags their finger across the screen.

## 静态属性

### momentumRetainStationaryDurationThreshold
Maximum amount of time interval the drag can have consecutive stationary pointer update events before losing the momentum carried from a previous scroll activity.

### momentumRetainVelocityThresholdFactor
The minimum amount of velocity needed to apply the [carriedVelocity] at the end of a drag. Expressed as a factor. For example with a [carriedVelocity] of 2000, we will need a velocity of at least 1000 to apply the [carriedVelocity] as well. If the velocity does not meet the threshold, the [carriedVelocity] is lost. Decided by fair eyeballing with the scroll_overlay platform test.

### motionStoppedDurationThreshold
Maximum amount of time interval the drag can have consecutive stationary pointer update events before needing to break the [motionStartDistanceThreshold] to start motion again.

## 实例属性

### carriedVelocity
Velocity that was present from a previous [ScrollActivity] when this drag began.

### delegate
no setter
The object that will actuate the scroll view as the user drags.

### lastDetails
no setter
The most recently observed [DragStartDetails], [DragUpdateDetails], or [DragEndDetails] object.

### motionStartDistanceThreshold
Amount of pixels in either direction the drag has to move by to start scroll movement again after each time scrolling came to a stop.

### onDragCanceled
Called when [dispose] is called.

## 实例方法

### dispose

```dart
void dispose()
```

Called by the delegate when it is no longer sending events to this object.

### updateDelegate

```dart
void updateDelegate(ScrollActivityDelegate value)
```

Updates the controller's link to the [ScrollActivityDelegate].

This should only be called when a controller is being moved from a defunct (or about-to-be defunct) [ScrollActivityDelegate] object to a new one.

