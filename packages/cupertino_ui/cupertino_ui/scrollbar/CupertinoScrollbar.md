---
title: CupertinoScrollbar
slug: CupertinoScrollbar-class
---

An iOS style scrollbar.

To add a scrollbar to a [ScrollView], wrap the scroll view widget in a [CupertinoScrollbar] widget.

Learn more about [CupertinoScrollbar] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=DbkIQSvwnZc).

For more information, see [RawScrollbar].

When dragging a [CupertinoScrollbar] thumb, the thickness and radius will animate from [thickness] and [radius] to [thicknessWhileDragging] and [radiusWhileDragging], respectively.

<callout-box>

This sample shows a [CupertinoScrollbar] that fades in and out of view as scrolling occurs. The scrollbar will fade into view as the user scrolls, and fade out when scrolling stops. The `thickness` of the scrollbar will animate from 6 pixels to the `thicknessWhileDragging` of 10 when it is dragged by the user. The `radius` of the scrollbar thumb corners will animate from 34 to the `radiusWhileDragging` of 0 when the scrollbar is being dragged by the user.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/scrollbar/cupertino_scrollbar.0.dart#body}

</callout-box>

<callout-box>

When [thumbVisibility] is true, the scrollbar thumb will remain visible without the fade animation. This requires that a [ScrollController] is provided to controller, or that the [PrimaryScrollController] is available.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/scrollbar/cupertino_scrollbar.1.dart#body}

</callout-box>

See also:

- [ListView], which displays a linear, scrollable list of children.
- [GridView], which displays a 2 dimensional, scrollable array of children.
- [Scrollbar], a Material Design scrollbar.
- [RawScrollbar], a basic scrollbar that fades in and out, extended by this class to add more animations and behaviors.

## 构造函数

### new

```dart
const CupertinoScrollbar({
  super.key,
  required super.child,
  super.controller,
  bool? thumbVisibility,
  double super.thickness = defaultThickness,
  double thicknessWhileDragging = defaultThicknessWhileDragging,
  Radius super.radius = defaultRadius,
  Radius radiusWhileDragging = defaultRadiusWhileDragging,
  ScrollNotificationPredicate? notificationPredicate,
  super.scrollbarOrientation,
  super.mainAxisMargin = _kScrollbarMainAxisMargin,
})
```

Creates an iOS style scrollbar that wraps the given [child].

The [child] should be a source of [ScrollNotification] notifications, typically a [Scrollable] widget.

## 静态属性

### defaultRadius

Default value for [radius] if it's not specified in [CupertinoScrollbar].

### defaultRadiusWhileDragging

Default value for [radiusWhileDragging] if it's not specified in [CupertinoScrollbar].

### defaultThickness

Default value for [thickness] if it's not specified in [CupertinoScrollbar].

### defaultThicknessWhileDragging

Default value for [thicknessWhileDragging] if it's not specified in [CupertinoScrollbar].

## 实例属性

### radiusWhileDragging

The radius of the scrollbar edges when the scrollbar is being dragged by the user.

When the user starts dragging the scrollbar, the radius will animate from [radius] to this value, then animate back when the user stops dragging the scrollbar.

### thicknessWhileDragging

The thickness of the scrollbar when it's being dragged by the user.

When the user starts dragging the scrollbar, the thickness will animate from [thickness] to this value, then animate back when the user stops dragging the scrollbar.
