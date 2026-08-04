---
title: RawMenuAnchor
slug: RawMenuAnchor-class
---

A widget that wraps a child and anchors a floating menu.

The child can be any widget, but is typically a button, a text field, or, in the case of context menus, the entire screen.

The menu overlay of a [RawMenuAnchor] is shown by calling [MenuController.open] on an attached [MenuController].

When a [RawMenuAnchor] is opened, [overlayBuilder] is called to construct the menu contents within an [Overlay]. The [Overlay] allows the menu to "float" on top of other widgets. The `info` argument passed to [overlayBuilder] provides the anchor's [Rect], the [Size] of the overlay, the [TapRegion.groupId] used by members of the menu system, and the `position` argument passed to [MenuController.open].

If [MenuController.open] is called with a `position` argument, it will be passed to the `info` argument of the `overlayBuilder` function.

The [RawMenuAnchor] does not manage semantics and focus of the menu.

### Adding animations to menus

A [RawMenuAnchor] has no knowledge of animations, as evident from its APIs, which don't involve [AnimationController] at all. It only knows whether the overlay is shown or hidden.

If another widget intends to implement a menu with opening and closing transitions, [RawMenuAnchor]'s overlay should remain visible throughout both the opening and closing animation durations.

This means that the `showOverlay` callback passed to [onOpenRequested] should be called before the first frame of the opening animation. Conversely, `hideOverlay` within [onCloseRequested] should only be called after the closing animation has completed.

This also means that, if [MenuController.open] is called while the overlay is already visible, [RawMenuAnchor] has no way of knowing whether the menu is currently opening, closing, or stably displayed. The parent widget will need to manage additional information (such as the state of an [AnimationController]) to determine how to respond in such scenarios.

To programmatically control a [RawMenuAnchor], like opening or closing it, or checking its state, you can get its associated [MenuController]. Use `MenuController.maybeOf(BuildContext context)` to retrieve the controller for the closest [RawMenuAnchor] ancestor of a given `BuildContext`. More detailed usage of [MenuController] is available in its class documentation.

{@tool dartpad}

This example uses a [RawMenuAnchor] to build a basic select menu with four items.

** See code in examples/api/lib/widgets/raw_menu_anchor/raw_menu_anchor.0.dart **
{@end-tool}

{@tool dartpad}

This example uses [RawMenuAnchor.onOpenRequested] and [RawMenuAnchor.onCloseRequested] to build an animated menu.

** See code in examples/api/lib/widgets/raw_menu_anchor/raw_menu_anchor.2.dart **
{@end-tool}

{@tool dartpad}

This example uses [RawMenuAnchor.onOpenRequested] and [RawMenuAnchor.onCloseRequested] to build an animated nested menu.

** See code in examples/api/lib/widgets/raw_menu_anchor/raw_menu_anchor.3.dart **
{@end-tool}

## 构造函数

### new

```dart
const RawMenuAnchor({
  Key? key,
  FocusNode? childFocusNode,
  bool consumeOutsideTaps = false,
  VoidCallback? onOpen,
  VoidCallback? onClose,
  RawMenuAnchorOpenRequestedCallback onOpenRequested =
      _defaultOnOpenRequested,
  RawMenuAnchorCloseRequestedCallback onCloseRequested =
      _defaultOnCloseRequested,
  bool useRootOverlay = false,
  RawMenuAnchorChildBuilder? builder,
  required MenuController controller,
  required RawMenuAnchorOverlayBuilder overlayBuilder,
  Widget? child,
})
```

A [RawMenuAnchor] that delegates overlay construction to an [overlayBuilder].

The [overlayBuilder] must not be null.

## 实例属性

### builder
A builder that builds the widget that this [RawMenuAnchor] surrounds.

Typically, this is a button used to open the menu by calling [MenuController.open] on the `controller` passed to the builder.

If not supplied, then the [RawMenuAnchor] will be the size that its parent allocates for it.

### child
The optional child to be passed to the [builder].

Supply this child if there is a portion of the widget tree built in [builder] that doesn't depend on the `controller` or `context` supplied to the [builder]. It will be more efficient, since Flutter doesn't then need to rebuild this child when those change.

### childFocusNode
The [FocusNode] attached to the widget that takes focus when the menu is opened or closed.

If not supplied, the anchor will not retain focus when the menu is opened.

### consumeOutsideTaps
Whether a tap event that closes the menu will be permitted to continue on to the gesture arena.

If false, then tapping outside of a menu when the menu is open will both close the menu, and allow the tap to participate in the gesture arena.

If true, then it will only close the menu, and the tap event will be consumed.

Defaults to false.

### controller
A [MenuController] that allows opening and closing of the menu from other widgets.

### onClose
Called when the menu overlay is hidden.

When [MenuController.close] is called, [onCloseRequested] is invoked with a `hideOverlay` callback that, when called, hides the menu overlay and triggers [onClose].

The default implementation of [onCloseRequested] calls `hideOverlay` synchronously, thereby calling [onClose] synchronously. In this case, [onClose] is called regardless of whether the menu overlay is already hidden.

Custom implementations of [onCloseRequested] can delay the call to `hideOverlay` or not call it at all, in which case [onClose] will not be called. Calling `hideOverlay` after disposal is a no-op, and will not trigger [onClose].

### onCloseRequested
Called when a request is made to close the menu.

This callback can be used to add a delay or a closing animation before the menu is hidden.

This callback is triggered every time [MenuController.close] is called, even when the menu overlay is already hidden.

This callback is also triggered when a sibling [RawMenuAnchor] is opened. In this case, the callback can be used to add a delay or a closing animation while the sibling menu opens. When implementing this behavior, consider disabling interactions so that the closing menu does not interfere with the opening sibling menu. Also consider disabling semantics, focus, and hit testing for the closing menu for the duration of the closing animation.

Pending timers or animations started in a previous call to [onCloseRequested] should be canceled when this callback is triggered to prevent them from closing the menu at an unintended time.

If the menu is not closed, this callback will also be called when the root menu anchor is scrolled and when the screen is resized.

After a close request is intercepted and closing behaviors have completed, the `hideOverlay` callback should be called. This callback sets [MenuController.isOpen] to false and hides the menu overlay widget. If the [RawMenuAnchor] is used in a themed menu that plays a closing animation, `hideOverlay` should be called after the closing animation has ended, since the animation plays on the overlay itself. This means that [MenuController.isOpen] will stay true while closing animations are running.

Calling `hideOverlay` after disposal is a no-op, meaning it will not trigger [onClose] or hide the menu overlay.

Typically, [onCloseRequested] consists of the following steps:

1. Optionally start the closing animation and wait for it to complete. 2. Call `hideOverlay` (whose call chain eventually invokes [onClose]).

Throughout the closing sequence, menus should typically not be focusable or interactive.

Defaults to a callback that immediately hides the menu.

### onOpen
Called when the menu overlay is shown.

When [MenuController.open] is called, [onOpenRequested] is invoked with a `showOverlay` callback that, when called, shows the menu overlay and triggers [onOpen].

The default implementation of [onOpenRequested] calls `showOverlay` synchronously, thereby calling [onOpen] synchronously. In this case, [onOpen] is called regardless of whether the menu overlay is already showing.

Custom implementations of [onOpenRequested] can delay the call to `showOverlay`, or not call it at all, in which case [onOpen] will not be called. Calling `showOverlay` after disposal is a no-op, and will not trigger [onOpen].

A typical usage is to respond when the menu first becomes interactive, such as by setting focus to a menu item.

### onOpenRequested
Called when a request is made to open the menu.

This callback is triggered every time [MenuController.open] is called, even when the menu overlay is already showing. As a result, this callback is a good place to begin menu opening animations, or observe when a menu is repositioned.

After an open request is intercepted, the `showOverlay` callback should be called when the menu overlay (the widget built by [overlayBuilder]) is ready to be shown. This can occur immediately (the default behavior), or after a delay. Calling `showOverlay` sets [MenuController.isOpen] to true, builds (or rebuilds) the overlay widget, and shows the menu overlay at the front of the overlay stack.

If `showOverlay` is not called, the menu will stay hidden. Calling `showOverlay` after disposal is a no-op, meaning it will not trigger [onOpen] or show the menu overlay.

If a [RawMenuAnchor] is used in a themed menu that plays an opening animation, the themed menu should show the overlay before starting the opening animation, since the animation plays on the overlay itself.

The `position` argument is the `position` that [MenuController.open] was called with.

A typical [onOpenRequested] consists of the following steps:

1. Optional delay. 2. Call `showOverlay` (whose call chain eventually invokes [onOpen]). 3. Optionally start the opening animation.

Defaults to a callback that immediately shows the menu.

### overlayBuilder
Called to build and position the menu overlay.

The [overlayBuilder] function is passed a [RawMenuOverlayInfo] object that defines the anchor's [Rect], the [Size] of the overlay, the [TapRegion.groupId] for the menu system, and the position [Offset] passed to [MenuController.open].

To ensure taps are properly consumed, the [RawMenuOverlayInfo.tapRegionGroupId] should be passed to a [TapRegion] widget that wraps the menu panel.

```dart
TapRegion(
  groupId: info.tapRegionGroupId,
  onTapOutside: (PointerDownEvent event) {
    MenuController.maybeOf(context)?.close();
  },
  child: Column(children: menuItems),
)
```

### useRootOverlay
{@template flutter.widgets.RawMenuAnchor.useRootOverlay}
Whether the menu panel should be rendered in the root [Overlay].

When true, the menu is mounted in the root overlay. Rendering the menu in the root overlay prevents the menu from being obscured by other widgets.

When false, the menu is rendered in the nearest ancestor [Overlay].

Submenus will always use the same overlay as their top-level ancestor, so setting a [useRootOverlay] value on a submenu will have no effect.
{@endtemplate}

Defaults to false on overlay menus.

