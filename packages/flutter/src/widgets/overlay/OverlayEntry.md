---
title: OverlayEntry
slug: OverlayEntry-class
---

A place in an [Overlay] that can contain a widget.

Overlay entries are inserted into an [Overlay] using the [OverlayState.insert] or [OverlayState.insertAll] functions. To find the closest enclosing overlay for a given [BuildContext], use the [Overlay.of] function.

An overlay entry can be in at most one overlay at a time. To remove an entry from its overlay, call the [remove] function on the overlay entry.

Because an [Overlay] uses a [Stack] layout, overlay entries can use [Positioned] and [AnimatedPositioned] to position themselves within the overlay.

For example, [Draggable] uses an [OverlayEntry] to show the drag avatar that follows the user's finger across the screen after the drag begins. Using the overlay to display the drag avatar lets the avatar float over the other widgets in the app. As the user's finger moves, draggable calls [markNeedsBuild] on the overlay entry to cause it to rebuild. In its build, the entry includes a [Positioned] with its top and left property set to position the drag avatar near the user's finger. When the drag is over, [Draggable] removes the entry from the overlay to remove the drag avatar from view.

By default, if there is an entirely [opaque] entry over this one, then this one will not be included in the widget tree (in particular, stateful widgets within the overlay entry will not be instantiated). To ensure that your overlay entry is still built even if it is not visible, set [maintainState] to true. This is more expensive, so should be done with care. In particular, if widgets in an overlay entry with [maintainState] set to true repeatedly call [State.setState], the user's battery will be drained unnecessarily.

[OverlayEntry] is a [Listenable] that notifies when the widget built by [builder] is mounted or unmounted, whose exact state can be queried by [mounted]. After the owner of the [OverlayEntry] calls [remove] and then [dispose], the widget may not be immediately removed from the widget tree. As a result listeners of the [OverlayEntry] can get notified for one last time after the [dispose] call, when the widget is eventually unmounted.

{@macro flutter.widgets.overlayPortalVsOverlayEntry}

See also:

- [OverlayPortal], an alternative API for inserting widgets into an [Overlay] using a builder callback.
- [Overlay], a stack of entries that can be managed independently.
- [OverlayState], the current state of an Overlay.
- [WidgetsApp], a convenience widget that wraps a number of widgets that are commonly required for an application.
- [MaterialApp], a convenience widget that wraps a number of widgets that are commonly required for Material Design applications.

## 构造函数

### new

```dart
OverlayEntry({
  required WidgetBuilder builder,
  bool opaque = false,
  bool maintainState = false,
  bool canSizeOverlay = false,
})
```

Creates an overlay entry.

To insert the entry into an [Overlay], first find the overlay using [Overlay.of] and then call [OverlayState.insert]. To remove the entry, call [remove] on the overlay entry itself.

## 实例属性

### builder
This entry will include the widget built by this builder in the overlay at the entry's position.

To cause this builder to be called again, call [markNeedsBuild] on this overlay entry.

### canSizeOverlay
Whether the content of this [OverlayEntry] can be used to size the [Overlay].

In most situations the overlay sizes itself based on its incoming constraints to be as large as possible. However, if that would result in an infinite size, it has to rely on one of its children to size itself. In this situation, the overlay will consult the topmost non-[Positioned] overlay entry that has this property set to true, lay it out with the incoming [BoxConstraints] of the overlay, and force all other non-[Positioned] overlay entries to have the same size. The [Positioned] entries are laid out as usual based on the calculated size of the overlay.

Overlay entries that set this to true must be able to handle unconstrained [BoxConstraints].

Setting this to true has no effect if the overlay entry uses a [Positioned] widget to position itself in the overlay.

### maintainState
no setter
Whether this entry must be included in the tree even if there is a fully [opaque] entry above it.

By default, if there is an entirely [opaque] entry over this one, then this one will not be included in the widget tree (in particular, stateful widgets within the overlay entry will not be instantiated). To ensure that your overlay entry is still built even if it is not visible, set [maintainState] to true. This is more expensive, so should be done with care. In particular, if widgets in an overlay entry with [maintainState] set to true repeatedly call [State.setState], the user's battery will be drained unnecessarily.

This is used by the [Navigator] and [Route] objects to ensure that routes are kept around even when in the background, so that [Future]s promised from subsequent routes will be handled properly when they complete.

### mounted
no setter
Whether the [OverlayEntry] is currently mounted in the widget tree.

The [OverlayEntry] notifies its listeners when this value changes.

### opaque
no setter
Whether this entry occludes the entire overlay.

If an entry claims to be opaque, then, for efficiency, the overlay will skip building entries below that entry unless they have [maintainState] set.

## 实例方法

### dispose

```dart
void dispose()
```

Discards any resources used by this [OverlayEntry].

The [remove] method must be called before this method if the [OverlayEntry] is inserted into an [Overlay].

After this is called, the object is not in a usable state and should be discarded (calls to [addListener] will throw after the object is disposed). However, the listeners registered may not be immediately released until the widget built using this [OverlayEntry] is unmounted from the widget tree.

This method should only be called by the object's owner.

### markNeedsBuild

```dart
void markNeedsBuild()
```

Cause this entry to rebuild during the next pipeline flush.

You need to call this function if the output of [builder] has changed.

### remove

```dart
void remove()
```

Remove this entry from the overlay.

This should only be called once.

This method removes this overlay entry from the overlay immediately. The UI will be updated in the same frame if this method is called before the overlay rebuild in this frame; otherwise, the UI will be updated in the next frame. This means that it is safe to call during builds, but also that if you do call this after the overlay rebuild, the UI will not update until the next frame (i.e. many milliseconds later).

