---
title: RawScrollbarState
slug: RawScrollbarState-class
---

The state for a [RawScrollbar] widget, also shared by the [Scrollbar] and [CupertinoScrollbar] widgets.

Controls the animation that fades a scrollbar's thumb in and out of view.

Provides defaults gestures for dragging the scrollbar thumb and tapping on the scrollbar track.

## 实例属性

### enableGestures
no setter
Overridable getter to indicate is gestures should be enabled on the scrollbar.

When false, the scrollbar will not respond to gesture or hover events, and will allow to click through it.

Subclasses can override this getter to make its value depend on an inherited theme.

Defaults to true when [RawScrollbar.interactive] is null.

See also:

- [RawScrollbar.interactive], which overrides the default behavior.

### scrollbarPainter
Used to paint the scrollbar.

Can be customized by subclasses to change scrollbar behavior by overriding [updateScrollbarPainter].

### showScrollbar
no setter
Overridable getter to indicate that the scrollbar should be visible, even when a scroll is not underway.

Subclasses can override this getter to make its value depend on an inherited theme.

Defaults to false when [RawScrollbar.thumbVisibility] is null.

## 实例方法

### getScrollbarDirection

```dart
Axis? getScrollbarDirection()
```

Returns the [Axis] of the child scroll view, or null if the we haven't seen a ScrollMetrics notification yet.

### handleHover

```dart
void handleHover(PointerHoverEvent event)
```

Cancels the fade out animation so the scrollbar will remain visible for interaction.

Can be overridden by subclasses to respond to a [PointerHoverEvent].

Helper methods [isPointerOverScrollbar], [isPointerOverThumb], and [isPointerOverTrack] can be used to determine the location of the pointer relative to the painter scrollbar elements.

### handleHoverExit

```dart
void handleHoverExit(PointerExitEvent event)
```

Initiates the fade out animation.

Can be overridden by subclasses to respond to a [PointerExitEvent].

### handleThumbPress

```dart
void handleThumbPress()
```

Handler called when a press on the scrollbar thumb has been recognized.

Cancels the [Timer] associated with the fade animation of the scrollbar.

### handleThumbPressEnd

```dart
void handleThumbPressEnd(Offset localPosition, Velocity velocity)
```

Handler called when a long press has ended.

### handleThumbPressStart

```dart
void handleThumbPressStart(Offset localPosition)
```

Handler called when a long press gesture has started.

Begins the fade out animation and creates the thumb's DragScrollController.

### handleThumbPressUpdate

```dart
void handleThumbPressUpdate(Offset localPosition)
```

Handler called when a currently active long press gesture moves.

Updates the position of the child scrollable via the _drag ScrollDragController.

### handleTrackTapDown

```dart
void handleTrackTapDown(TapDownDetails details)
```

Handler called when the track is tapped in order to page in the tapped direction.

### isPointerOverScrollbar

```dart
bool isPointerOverScrollbar(
  Offset position,
  PointerDeviceKind kind, {
  bool forHover = false,
})
```

Returns true if the provided [Offset] is located over the track or thumb of the [RawScrollbar].

The hit test area for mouse hovering over the scrollbar is larger than regular hit testing. This is to make it easier to interact with the scrollbar and present it to the mouse for interaction based on proximity. When `forHover` is true, the larger hit test area will be used.

### isPointerOverThumb

```dart
bool isPointerOverThumb(Offset position, PointerDeviceKind kind)
```

Returns true if the provided [Offset] is located over the thumb of the [RawScrollbar].

### isPointerOverTrack

```dart
bool isPointerOverTrack(Offset position, PointerDeviceKind kind)
```

Returns true if the provided [Offset] is located over the track of the [RawScrollbar].

Excludes the [RawScrollbar] thumb.

### updateScrollbarPainter

```dart
void updateScrollbarPainter()
```

This method is responsible for configuring the [scrollbarPainter] according to the [widget]'s properties and any inherited widgets the painter depends on, like [Directionality] and [MediaQuery].

Subclasses can override to configure the [scrollbarPainter].

