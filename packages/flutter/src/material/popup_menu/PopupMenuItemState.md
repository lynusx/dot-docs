---
title: PopupMenuItemState
slug: PopupMenuItemState-class
---

The [State] for [PopupMenuItem] subclasses.

By default this implements the basic styling and layout of Material Design popup menu items.

The [buildChild] method can be overridden to adjust exactly what gets placed in the menu. By default it returns [PopupMenuItem.child].

The [handleTap] method can be overridden to adjust exactly what happens when the item is tapped. By default, it uses [Navigator.pop] to return the [PopupMenuItem.value] from the menu route.

This class takes two type arguments. The second, `W`, is the exact type of the [Widget] that is using this [State]. It must be a subclass of [PopupMenuItem]. The first, `T`, must match the type argument of that widget class, and is the type of values returned from this menu.

## 实例方法

### buildChild

```dart
Widget? buildChild()
```

The menu item contents.

Used by the [build] method.

By default, this returns [PopupMenuItem.child]. Override this to put something else in the menu entry.

### buildSemantics

```dart
Widget buildSemantics({required Widget child})
```

Builds the semantic wrapper for the popup menu item.

This method creates the [Semantics] widget that provides accessibility information for the menu item. By default, it sets the semantic role to [SemanticsRole.menuItem] and includes the enabled state and button flag.

Subclasses can override this method to customize the semantic properties. For example, [CheckedPopupMenuItem] overrides this to use [SemanticsRole.menuItemCheckbox] and include checked state information.

### handleTap

```dart
void handleTap()
```

The handler for when the user selects the menu item.

Used by the [InkWell] inserted by the [build] method.

By default, uses [Navigator.pop] to return the [PopupMenuItem.value] from the menu route.

