---
title: CupertinoMenuItem
slug: CupertinoMenuItem-class
---

A menu item for use in a [CupertinoMenuAnchor].

## Layout

The menu item is unconstrained by default and will grow to fit the size of its container. To constrain the size of a [CupertinoMenuItem], the [constraints] parameter can be set. When set, the [constraints] apply to the total area occupied by the content and its [padding]. This means that [padding] will only affect the size of this menu item if this item's minimum constraints are less than the sum of its [padding] and the size of its contents.

The [leading] and [trailing] widgets display before and after the [child] widget, respectively. The [leadingWidth] and [trailingWidth] parameters control the horizontal space that these widgets occupy. The [leadingMidpointAlignment] and [trailingMidpointAlignment] parameters control the alignment of the leading and trailing widgets within their respective spaces.

## Input

In order to respond to user input, an [onPressed] callback must be provided. If absent, user input callbacks ([onFocusChange], [onHover], and [onPressed]) will be ignored. The [behavior] parameter can be used to control whether hit tests can travel behind the menu item, and the [mouseCursor] parameter can be used to change the cursor that appears when the user hovers over the menu.

The [requestCloseOnActivate] parameter can be set to false to prevent the menu from closing when the item is activated. By default, the menu will close when an item is pressed.

The [requestFocusOnHover] parameter, when true, focuses the menu item when the item is hovered.

## Visuals

The [decoration] parameter can be used to change the background color of the menu item when hovered, focused, pressed, or swiped. If these parameters are not set, the menu item will use [CupertinoMenuItem.kDefaultDecoration].

The [isDestructiveAction] parameter should be set to true if the menu item will perform a destructive action, and will color the text of the menu item [CupertinoColors.systemRed].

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

- [CupertinoMenuAnchor], a Cupertino-style widget that shows a menu of actions in a popup
- [RawMenuAnchor], a lower-level widget that creates a region with a submenu that is the basis for [CupertinoMenuAnchor].
- [PlatformMenuBar], which creates a menu bar that is rendered by the host platform instead of by Flutter (on macOS, for example).

## 构造函数

### new

```dart
const CupertinoMenuItem({
  super.key,
  required Widget child,
  Widget? subtitle,
  Widget? leading,
  double? leadingWidth,
  AlignmentGeometry? leadingMidpointAlignment,
  Widget? trailing,
  double? trailingWidth,
  AlignmentGeometry? trailingMidpointAlignment,
  EdgeInsetsGeometry? padding,
  BoxConstraints? constraints,
  bool autofocus = false,
  FocusNode? focusNode,
  ValueChanged<bool>? onFocusChange,
  ValueChanged<bool>? onHover,
  VoidCallback? onPressed,
  WidgetStateProperty<BoxDecoration>? decoration,
  WidgetStateProperty<MouseCursor>? mouseCursor,
  HitTestBehavior behavior = HitTestBehavior.opaque,
  bool requestCloseOnActivate = true,
  bool requestFocusOnHover = true,
  bool isDestructiveAction = false,
})
```

Creates a [CupertinoMenuItem]

The [child] parameter is required and must not be null.

## 静态属性

### kDefaultDecoration

The decoration of a [CupertinoMenuItem] when pressed.

## 实例属性

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### behavior

How the menu item should respond to hit tests.

### child

The widget displayed in the center of this button.

Typically this is the button's label, using a [Text] widget.

{@macro flutter.widgets.ProxyWidget.child}

### constraints

The [BoxConstraints] to apply to the menu item.

Because [padding] is applied to the menu item prior to [constraints], the [padding] will only affect the size of the menu item if the vertical [padding] plus the height of the menu item's children exceeds the [BoxConstraints.minHeight].

### decoration

The decoration to paint behind the menu item.

If null, defaults to [CupertinoMenuItem.kDefaultDecoration].

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### isDestructiveAction

Whether pressing this item will perform a destructive action

Defaults to false. If true, the default color of this item's label and icon will be [CupertinoColors.systemRed].

### leading

The widget shown before the label. Typically an [Icon].

### leadingMidpointAlignment

The alignment of the center point of the leading widget within the [leadingWidth] of the menu item.

### leadingWidth

The horizontal space in which the [leading] widget can be placed.

### mouseCursor

The mouse cursor to display on hover.

### onFocusChange

{@template cupertino_ui.inkwell.onFocusChange}
Handler called when the focus changes.

Called with true if this widget's node gains focus, and false if it loses focus.
{@endtemplate}

### onHover

Triggered when a pointer moves into a position within this widget without buttons pressed.

Usually this is only fired for pointers which report their location when not down (e.g. mouse pointers). Certain devices also fire this event on single taps in accessibility mode.

This callback is not triggered by the movement of the widget.

The time that this callback is triggered is during the callback of a pointer event, which is always between frames.

### onPressed

Called when this menu is tapped or otherwise activated.

If a callback is not provided, then the button will be disabled.

### padding

The padding applied to this menu item.

### requestCloseOnActivate

Determines if the menu will be closed when a [CupertinoMenuItem] is pressed.

Defaults to true.

### requestFocusOnHover

Whether hovering should request focus for this widget.

Defaults to true.

### subtitle

A widget displayed underneath the [child]. Typically a [Text] widget.

### trailing

The widget shown after the label. Typically an [Icon].

### trailingMidpointAlignment

The alignment of the center point of the trailing widget within the [trailingWidth] of the menu item.

### trailingWidth

The horizontal space in which the [trailing] widget can be placed.
