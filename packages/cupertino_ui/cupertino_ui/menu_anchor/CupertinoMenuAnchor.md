---
title: CupertinoMenuAnchor
slug: CupertinoMenuAnchor-class
---

A widget used to mark the "anchor" for a menu, defining the rectangle used to position the menu, which can be done with an explicit location, or with an alignment.

The [CupertinoMenuAnchor] is typically used to wrap a button that opens a menu when pressed. The menu is displayed as a popup overlay that is positioned relative to the anchor rectangle, and will automatically reposition itself to remain fully visible within the screen bounds.

A [MenuController] must be used to open and close the menu, and can be obtained from the [builder] callback, or provided to [controller] parameter. Calling [MenuController.open] will open the menu, and calling [MenuController.close] will close the menu. The [onOpen] callback is invoked when the menu popup is mounted and the menu status changes _from_ [AnimationStatus.dismissed]. The [onClose] callback is invoked when the menu popup is unmounted and the menu status changes _to_ [AnimationStatus.dismissed]. The [onAnimationStatusChanged] callback is invoked every time the [AnimationStatus] of the menu animation changes.

## Usage

<callout-box>

This example demonstrates a simple [CupertinoMenuAnchor] that wraps a button.

{@example /example/lib/menu_anchor/menu_anchor.0.dart#body}

</callout-box>

<callout-box>

This example demonstrates a [CupertinoMenuAnchor] that wraps a button and shows a menu with three [CupertinoMenuItem]s and one [CupertinoMenuDivider].

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/menu_anchor/menu_anchor.1.dart#body}

</callout-box>

See also:

- [CupertinoMenuItem], a Cupertino-themed menu item used in a [CupertinoMenuAnchor].
- [CupertinoMenuDivider], a large divider used to separate [CupertinoMenuItem]s.
- [CupertinoMenuEntry], an interface that can be implemented to customize the appearance of menu items in a [CupertinoMenuAnchor].

## 构造函数

### new

```dart
const CupertinoMenuAnchor({
  super.key,
  MenuController? controller,
  VoidCallback? onOpen,
  VoidCallback? onClose,
  CupertinoMenuAnimationStatusChangedCallback? onAnimationStatusChanged,
  BoxConstraints? constraints,
  bool constrainCrossAxis = false,
  bool consumeOutsideTaps = false,
  bool enableSwipe = true,
  bool enableLongPressToOpen = false,
  bool useRootOverlay = false,
  EdgeInsetsGeometry overlayPadding = const EdgeInsets.all(8),
  required List<Widget> menuChildren,
  RawMenuAnchorChildBuilder? builder,
  Widget? child,
  FocusNode? childFocusNode,
})
```

Creates a [CupertinoMenuAnchor].

## 静态方法

### maybeHasLeadingOf

```dart
bool? maybeHasLeadingOf(BuildContext context)
```

Returns whether any ancestor [CupertinoMenuAnchor] has menu items with leading widgets.

This can be used by menu items to determine whether they need to allocate space for a leading widget to align with sibling menu items.

## 实例属性

### builder

The widget that this [CupertinoMenuAnchor] surrounds.

Typically, this is a button that calls [MenuController.open] when pressed.

The [builder] will rebuild when the menu's [AnimationStatus] changes.

If null, the [CupertinoMenuAnchor] will be the size that its parent allocates for it.

### child

An optional child to be passed to the [builder].

Supply this child if there is a portion of the widget tree built in [builder] that doesn't depend on the `controller` or `context` supplied to the [builder]. It will be more efficient, since Flutter doesn't then need to rebuild this child when those change.

### childFocusNode

The [childFocusNode] attribute is the optional [FocusNode] also associated the [child] or [builder] widget that opens the menu.

The focus node should be attached to the widget that should receive focus if keyboard focus traversal moves the focus off of the submenu with the arrow keys.

If not supplied, then focus will not traverse from the menu to the controlling button after the menu opens.

### constrainCrossAxis

Whether the menu's cross axis should be constrained by the overlay.

If true, when the menu is wider than the overlay, the menu width will shrink to fit the overlay bounds.

If false, the menu will grow to fit the size of its contents. If the menu is wider than the overlay, it will be clipped to the overlay's bounds.

Defaults to false.

### constraints

The constraints to apply to the menu scrollable.

### consumeOutsideTaps

Whether or not a tap event that closes the menu will be permitted to continue on to the gesture arena.

If false, then tapping outside of a menu when the menu is open will both close the menu, and allow the tap to participate in the gesture arena. If true, then it will only close the menu, and the tap event will be consumed.

Defaults to false.

### controller

An optional controller that allows opening and closing of the menu from other widgets.

### enableLongPressToOpen

Whether or not the menu should open in response to a long-press on the anchor.

When a menu is opened via long-press, the menu can be swiped in the same gesture to select and activate menu items.

Because long-press-to-open relies on the swipe gesture, [enableSwipe] must be true if [enableLongPressToOpen] is true.

If the widget built by [builder] is disabled, [enableLongPressToOpen] should be set to false to prevent the menu from opening on long-press.

Defaults to false, which disables the behavior.

### enableSwipe

Whether or not swiping is enabled on the menu.

When swiping is enabled, a [MultiDragGestureRecognizer] is added around the widget built by [builder] and menu items. The [MultiDragGestureRecognizer] allows for users to press, move, and activate adjacent menu items in a single gesture. Swiping also scales the menu panel when users drag their pointer away from the menu.

Disabling swiping can be useful if the menu swipe effects interfere with another swipe gesture, such as in the case of dragging a menu anchor around the screen.

Defaults to true.

### menuChildren

A list of menu items to display in the menu.

### onAnimationStatusChanged

An optional callback that is invoked when the [AnimationStatus] of the menu changes.

This callback provides a way to determine when the menu is opening or closing. This is necessary because the [MenuController.isOpen] property remains true throughout the opening, opened, and closing phases, and therefore cannot be used on its own to determine the current animation direction.

Defaults to null.

### onClose

A callback that is invoked when the menu finishes closing.

Defaults to null.

### onOpen

A callback that is invoked when the menu begins opening.

Defaults to null.

### overlayPadding

The padding inside the overlay between its boundary and the menu content.

If the menu width is larger than the available space in the overlay minus the [overlayPadding] and [constrainCrossAxis] is false, the menu will be positioned against the starting edge of the overlay (left when the ambient [Directionality] is [TextDirection.ltr], and right when the ambient [Directionality] is [TextDirection.rtl]). If [constrainCrossAxis] is true, the menu width will shrink to fit within the overlay bounds minus the [overlayPadding].

Defaults to `EdgeInsets.all(8)`.

### useRootOverlay

{@macro flutter.widgets.RawMenuAnchor.useRootOverlay}
