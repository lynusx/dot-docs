---
title: FixedExtentScrollController
slug: FixedExtentScrollController-class
---

A controller for scroll views whose items have the same size.

Similar to a standard [ScrollController] but with the added convenience mechanisms to read and go to item indices rather than a raw pixel scroll offset.

See also:

- [ListWheelScrollView], a scrollable view widget with fixed size items that this widget controls.
- [FixedExtentMetrics], the `metrics` property exposed by [ScrollNotification] from [ListWheelScrollView] which can be used to listen to the current item index on a push basis rather than polling the [FixedExtentScrollController].

## 构造函数

### new

```dart
FixedExtentScrollController({
  int initialItem = 0,
  bool keepScrollOffset,
  String? debugLabel,
  ScrollControllerCallback? onAttach,
  ScrollControllerCallback? onDetach,
})
```

Creates a scroll controller for scrollables whose items have the same size.

[initialItem] defaults to zero.

## 实例属性

### initialItem
The page to show when first creating the scroll view.

Defaults to zero.

### selectedItem
no setter
The currently selected item index that's closest to the center of the viewport.

There are circumstances that this [FixedExtentScrollController] can't know the current item. Reading [selectedItem] will throw an [AssertionError] in the following cases:

1. No scroll view is currently using this [FixedExtentScrollController]. 2. More than one scroll views using the same [FixedExtentScrollController].

The [hasClients] property can be used to check if a scroll view is attached prior to accessing [selectedItem].

## 实例方法

### animateToItem

```dart
Future<void> animateToItem(
  int itemIndex, {
  required Duration duration,
  required Curve curve,
})
```

Animates the controlled scroll view to the given item index.

The animation lasts for the given duration and follows the given curve. The returned [Future] resolves when the animation completes.

### jumpToItem

```dart
void jumpToItem(int itemIndex)
```

Changes which item index is centered in the controlled scroll view.

Jumps the item index position from its current value to the given value, without animation, and without checking if the new value is in range.

