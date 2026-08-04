---
title: RenderSemanticsGestureHandler
slug: RenderSemanticsGestureHandler-class
---

Listens for the specified gestures from the semantics server (e.g. an accessibility tool).

## 构造函数

### new

```dart
RenderSemanticsGestureHandler({
  RenderBox? child,
  GestureTapCallback? onTap,
  GestureLongPressCallback? onLongPress,
  GestureDragUpdateCallback? onHorizontalDragUpdate,
  GestureDragUpdateCallback? onVerticalDragUpdate,
  double scrollFactor = 0.8,
  HitTestBehavior behavior,
})
```

Creates a render object that listens for specific semantic gestures.

## 实例属性

### onHorizontalDragUpdate
no setter
Called when the user scrolls to the left or to the right.

### onLongPress
no setter
Called when the user presses on the render object for a long period of time.

### onTap
no setter
Called when the user taps on the render object.

### onVerticalDragUpdate
no setter
Called when the user scrolls up or down.

### scrollFactor
The fraction of the dimension of this render box to use when scrolling. For example, if this is 0.8 and the box is 200 pixels wide, then when a left-scroll action is received from the accessibility system, it will translate into a 160 pixel leftwards drag.

### validActions
no setter
If non-null, the set of actions to allow. Other actions will be omitted, even if their callback is provided.

For example, if [onTap] is non-null but [validActions] does not contain [SemanticsAction.tap], then the semantic description of this node will not claim to support taps.

This is normally used to filter the actions made available by [onHorizontalDragUpdate] and [onVerticalDragUpdate]. Normally, these make both the right and left, or up and down, actions available. For example, if [onHorizontalDragUpdate] is set but [validActions] only contains [SemanticsAction.scrollLeft], then the [SemanticsAction.scrollRight] action will be omitted.

