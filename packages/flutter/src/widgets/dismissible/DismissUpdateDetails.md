---
title: DismissUpdateDetails
slug: DismissUpdateDetails-class
---

Details for [DismissUpdateCallback].

See also:

- [Dismissible.onUpdate], which receives this information.

## 构造函数

### new

```dart
DismissUpdateDetails({
  DismissDirection direction = DismissDirection.horizontal,
  bool reached = false,
  bool previousReached = false,
  double progress = 0.0,
})
```

Create a new instance of [DismissUpdateDetails].

## 实例属性

### direction
The direction that the dismissible is being dragged.

### previousReached
Whether the dismiss threshold was reached the last time this callback was invoked.

This can be used in conjunction with [DismissUpdateDetails.reached] to catch the moment that the [Dismissible] is dragged across the threshold.

### progress
The offset ratio of the dismissible in its parent container.

A value of 0.0 represents the normal position and 1.0 means the child is completely outside its parent.

This can be used to synchronize other elements to what the dismissible is doing on screen, e.g. using this value to set the opacity thereby fading dismissible as it's dragged offscreen.

### reached
Whether the dismiss threshold is currently reached.

