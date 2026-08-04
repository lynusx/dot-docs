---
title: ScrollActivity
slug: ScrollActivity-class
---

Base class for scrolling activities like dragging and flinging.

See also:

- [ScrollPosition], which uses [ScrollActivity] objects to manage the [ScrollPosition] of a [Scrollable].

## 构造函数

### new

```dart
ScrollActivity(ScrollActivityDelegate _delegate)
```

Initializes [delegate] for subclasses.

## 实例属性

### delegate
no setter
The delegate that this activity will use to actuate the scroll view.

### isScrolling
no setter
Whether performing this activity constitutes scrolling.

Used, for example, to determine whether the user scroll direction (see [ScrollPosition.userScrollDirection]) is [ScrollDirection.idle].

See also:

- [shouldIgnorePointer], which controls whether pointer events are allowed while the activity is live.
- [UserScrollNotification], which exposes this status.

### shouldIgnorePointer
no setter
Whether the scroll view should ignore pointer events while performing this activity.

See also:

- [isScrolling], which describes whether the activity is considered to represent user interaction or not.

### velocity
no setter
If applicable, the velocity at which the scroll offset is currently independently changing (i.e. without external stimuli such as a dragging gestures) in logical pixels per second for this activity.

## 实例方法

### applyNewDimensions

```dart
void applyNewDimensions()
```

Called when the scroll view that is performing this activity changes its metrics.

### dispatchOverscrollNotification

```dart
void dispatchOverscrollNotification(
  ScrollMetrics metrics,
  BuildContext context,
  double overscroll,
)
```

Dispatch an [OverscrollNotification] with the given metrics and overscroll.

### dispatchScrollEndNotification

```dart
void dispatchScrollEndNotification(
  ScrollMetrics metrics,
  BuildContext context,
)
```

Dispatch a [ScrollEndNotification] with the given metrics and overscroll.

### dispatchScrollStartNotification

```dart
void dispatchScrollStartNotification(
  ScrollMetrics metrics,
  BuildContext? context,
)
```

Dispatch a [ScrollStartNotification] with the given metrics.

### dispatchScrollUpdateNotification

```dart
void dispatchScrollUpdateNotification(
  ScrollMetrics metrics,
  BuildContext context,
  double scrollDelta,
)
```

Dispatch a [ScrollUpdateNotification] with the given metrics and scroll delta.

### dispose

```dart
void dispose()
```

Called when the scroll view stops performing this activity.

### resetActivity

```dart
void resetActivity()
```

Called by the [ScrollActivityDelegate] when it has changed type (for example, when changing from an Android-style scroll position to an iOS-style scroll position). If this activity can differ between the two modes, then it should tell the position to restart that activity appropriately.

For example, [BallisticScrollActivity]'s implementation calls [ScrollActivityDelegate.goBallistic].

### updateDelegate

```dart
void updateDelegate(ScrollActivityDelegate value)
```

Updates the activity's link to the [ScrollActivityDelegate].

This should only be called when an activity is being moved from a defunct (or about-to-be defunct) [ScrollActivityDelegate] object to a new one.

