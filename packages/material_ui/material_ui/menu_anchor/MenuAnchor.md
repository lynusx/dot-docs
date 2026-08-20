---
title: MenuAnchor
slug: MenuAnchor-class
---

A widget used to mark the "anchor" for a set of submenus, defining the rectangle used to position the menu, which can be done either with an explicit location, or with an alignment.

When creating a menu with [MenuBar] or a [SubmenuButton], a [MenuAnchor] is not needed, since they provide their own internally.

The [MenuAnchor] is meant to be a slightly lower level interface than [MenuBar], used in situations where a [MenuBar] isn't appropriate, or to construct widgets or screen regions that have submenus.

To programmatically control a [MenuAnchor], like opening or closing it, or checking its state, you can get its associated [MenuController]. Use `MenuController.maybeOf(BuildContext context)` to retrieve the controller for the closest [MenuAnchor] ancestor of a given [BuildContext]. More detailed usage of [MenuController] is available in its class documentation.

<callout-box>

This example shows how to use a [MenuAnchor] to wrap a button and open a cascading menu from the button. This example also shows how to use [onAnimationStatusChanged] to track animation status and toggle the menu.

{@macro material_ui.dartpad_guide}

{@example /example/lib/menu_anchor/menu_anchor.0.dart#body}

</callout-box>

<callout-box>

This example shows how to use a [MenuAnchor] to create a cascading context menu in a region of the view, positioned where the user clicks the mouse with Ctrl pressed. The [anchorTapClosesMenu] attribute is set to true so that clicks on the [MenuAnchor] area will cause the menus to be closed.

{@macro material_ui.dartpad_guide}

{@example /example/lib/menu_anchor/menu_anchor.1.dart#body}

</callout-box>

<callout-box>

This example demonstrates a simplified cascading menu using the [MenuAnchor] widget.

{@macro material_ui.dartpad_guide}

{@example /example/lib/menu_anchor/menu_anchor.3.dart#body}

</callout-box>

The [MenuStyle.visualDensity] setting only affects horizontal padding, and it will never make it negative. Vertical padding is not affected at all.

## 构造函数

### new

```dart
const MenuAnchor({
  super.key,
  MenuController? controller,
  FocusNode? childFocusNode,
  MenuStyle? style,
  Offset? alignmentOffset = Offset.zero,
  EdgeInsetsGeometry? reservedPadding,
  LayerLink? layerLink,
  Clip clipBehavior = Clip.hardEdge,
  bool anchorTapClosesMenu = false,
  bool consumeOutsideTap = false,
  VoidCallback? onOpen,
  VoidCallback? onClose,
  bool crossAxisUnconstrained = true,
  bool useRootOverlay = false,
  bool animated = false,
  ValueChanged<AnimationStatus>? onAnimationStatusChanged,
  required List<Widget> menuChildren,
  MenuAnchorChildBuilder? builder,
  Widget? child,
})
```

Creates a const [MenuAnchor].

The [menuChildren] argument is required.

## 实例属性

### alignmentOffset

{@template material_ui.MenuAnchor.alignmentOffset}
The offset of the menu relative to the alignment origin determined by [MenuStyle.alignment] on the [style] attribute and the ambient [Directionality].

Use this for adjustments of the menu placement.

Increasing [Offset.dy] values of [alignmentOffset] move the menu position down.

If the [MenuStyle.alignment] from [style] is not an [AlignmentDirectional] (e.g. [Alignment]), then increasing [Offset.dx] values of [alignmentOffset] move the menu position to the right.

If the [MenuStyle.alignment] from [style] is an [AlignmentDirectional], then in a [TextDirection.ltr] [Directionality], increasing [Offset.dx] values of [alignmentOffset] move the menu position to the right. In a [TextDirection.rtl] directionality, increasing [Offset.dx] values of [alignmentOffset] move the menu position to the left.

Defaults to [Offset.zero].
{@endtemplate}

### anchorTapClosesMenu

Whether the menus will be closed if the anchor area is tapped.

For menus opened by buttons that toggle the menu, if the button is tapped when the menu is open, the button should close the menu. But if [anchorTapClosesMenu] is true, then the menu will close, and (surprisingly) immediately re-open. This is because tapping on the button closes the menu before the `onPressed` or `onTap` handler is called because of it being considered to be "outside" the menu system, and then the button (seeing that the menu is closed) immediately reopens the menu. The result is that the user thinks that tapping on the button does nothing. So, for button-initiated menus, this value is typically false so that the menu anchor area is considered "inside" of the menu system and doesn't cause it to close unless [MenuController.close] is called.

For menus that are positioned using [MenuController.open]'s `position` parameter, it is often desirable that clicking on the anchor always closes the menu since the anchor area isn't usually considered part of the menu system by the user. In this case [anchorTapClosesMenu] should be true.

Defaults to false.

### animated

Whether this widget should open or close a submenu with an animation.

Defaults to false.

### builder

The widget that this [MenuAnchor] surrounds.

Typically this is a button used to open the menu by calling [MenuController.open] on the `controller` passed to the builder.

If not supplied, then the [MenuAnchor] will be the size that its parent allocates for it.

If provided, the builder will be called each time the menu is opened or closed.

### child

The optional child to be passed to the [builder].

Supply this child if there is a portion of the widget tree built in [builder] that doesn't depend on the `controller` or `context` supplied to the [builder]. It will be more efficient, since Flutter doesn't then need to rebuild this child when those change.

### childFocusNode

The [childFocusNode] attribute is the optional [FocusNode] also associated to the [child] or [builder] widget that opens the menu.

The focus node should be attached to the widget that should receive focus if keyboard focus traversal moves the focus off of the submenu with the arrow keys.

If not supplied, then keyboard traversal from the menu back to the controlling button when the menu is open is disabled.

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

Defaults to [Clip.hardEdge].

### consumeOutsideTap

Whether or not a tap event that closes the menu will be permitted to continue on to the gesture arena.

If false, then tapping outside of a menu when the menu is open will both close the menu, and allow the tap to participate in the gesture arena. If true, then it will only close the menu, and the tap event will be consumed.

Defaults to false.

### controller

An optional controller that allows opening and closing of the menu from other widgets.

### crossAxisUnconstrained

Determine if the menu panel can be wrapped by a [UnconstrainedBox] which allows the panel to render at its "natural" size.

Defaults to true as it allows developers to render the menu panel at the size it should be. When it is set to false, it can be useful when the menu should be constrained in both main axis and cross axis, such as a [DropdownMenu].

### layerLink

An optional [LayerLink] to attach the menu to the widget that this [MenuAnchor] surrounds.

When provided, the menu will follow the widget that this [MenuAnchor] surrounds if it moves because of view insets changes.

### menuChildren

A list of children containing the menu items that are the contents of the menu surrounded by this [MenuAnchor].

{@macro material_ui.MenuBar.shortcuts_note}

### onAnimationStatusChanged

An optional callback that is invoked when the [AnimationStatus] of the menu changes during open and close animations.

If [animated] is false, this callback will only be invoked with [AnimationStatus.completed] when the menu is opened, and [AnimationStatus.dismissed] when the menu is closed.

This callback provides a way to determine when the menu is opening or closing. This is necessary because the [MenuController.isOpen] property remains true throughout the opening, opened, and closing phases, and therefore cannot be used on its own to determine the current animation direction.

<callout-box>

This example shows how to use the [onAnimationStatusChanged] callback to create a [MenuAnchor] that will toggle between opening and closing.

```dart
MenuAnchor(
  animated: true,
  onAnimationStatusChanged: (AnimationStatus status) {
    // Typically, animationStatus would be stored in a State object.
    animationStatus = status;
  },
  menuChildren: <Widget>[MenuItemButton(onPressed: () {}, child: const Text('Menu Item'))],
  builder: (BuildContext context, MenuController controller, Widget? child) {
    return IconButton(
      onPressed: () {
        if (animationStatus.isForwardOrCompleted) {
          controller.close();
        } else {
          controller.open();
        }
      },
      icon: const Icon(Icons.more_vert),
    );
  },
);
```

</callout-box>

Defaults to null.

### onClose

A callback that is invoked when the menu finishes closing.

Defaults to null.

### onOpen

A callback that is invoked when the menu begins opening.

Defaults to null.

### reservedPadding

The padding between the edge of the safe area and the menu panel.

Defaults to EdgeInsets.all(8).

### style

The [MenuStyle] that defines the visual attributes of the menu bar.

Colors and sizing of the menus is controllable via the [MenuStyle].

Defaults to the ambient [MenuThemeData.style].

### useRootOverlay

{@macro flutter.widgets.RawMenuAnchor.useRootOverlay}

Defaults to false.
