---
title: RawMenuAnchorGroup
slug: RawMenuAnchorGroup-class
---

Creates a menu anchor that is always visible and is not displayed in an [OverlayPortal].

A [RawMenuAnchorGroup] can be used to create a menu bar that handles external taps and keyboard shortcuts, but defines no default focus or keyboard traversal to enable more flexibility.

When a [MenuController] is given to a [RawMenuAnchorGroup],
- [MenuController.open] has no effect.
- [MenuController.close] closes all child [RawMenuAnchor]s that are open.
- [MenuController.isOpen] reflects whether any child [RawMenuAnchor] is open.

A [child] must be provided.

{@tool dartpad}

This example uses [RawMenuAnchorGroup] to build a menu bar with four submenus. Hovering over a menu item opens its respective submenu. Selecting a menu item will close the menu and update the selected item text.

** See code in examples/api/lib/widgets/raw_menu_anchor/raw_menu_anchor.1.dart **
{@end-tool}

See also:
- [MenuBar], which wraps this widget with standard layout and semantics and focus management.
- [MenuAnchor], a menu anchor that follows the Material Design guidelines.
- [RawMenuAnchor], a widget that defines a region attached to a floating submenu.

## 构造函数

### new

```dart
const RawMenuAnchorGroup({
  Key? key,
  required Widget child,
  required MenuController controller,
})
```

Creates a [RawMenuAnchorGroup].

## 实例属性

### child
The child displayed by the [RawMenuAnchorGroup].

To access the [MenuController] from the [child], place the child in a builder and call [MenuController.maybeOf].

### controller
An [MenuController] that allows the closing of the menu from other widgets.

