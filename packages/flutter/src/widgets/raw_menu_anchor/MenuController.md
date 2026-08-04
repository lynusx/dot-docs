---
title: MenuController
slug: MenuController-class
---

A controller used to manage a menu created by a subclass of [RawMenuAnchor], such as [MenuAnchor], [MenuBar], [SubmenuButton].

A [MenuController] is used to control and interrogate a menu after it has been created, with methods such as [open] and [close], and state accessors like [isOpen].

[MenuController.maybeOf] can be used to retrieve a controller from the [BuildContext] of a widget that is a descendant of a [MenuAnchor], [MenuBar], [SubmenuButton], or [RawMenuAnchor]. Doing so will not establish a dependency relationship.

See also:

- [MenuAnchor], a menu anchor that follows the Material Design guidelines.
- [MenuBar], a widget that creates a menu bar that can take an optional [MenuController].
- [SubmenuButton], a widget that has a button that manages a submenu.
- [RawMenuAnchor], a widget that defines a region that has submenu.

## 静态方法

### maybeIsOpenOf

```dart
bool? maybeIsOpenOf(BuildContext context)
```

Returns the value of [MenuController.isOpen] of the ancestor [RawMenuAnchor] or [RawMenuAnchorGroup] nearest to the given `context`, if one exists. Otherwise, returns null.

This method will establish a dependency relationship, so the calling widget will rebuild when the menu opens and closes.

### maybeOf

```dart
MenuController? maybeOf(BuildContext context)
```

Returns the [MenuController] of the ancestor [RawMenuAnchor] nearest to the given `context`, if one exists. Otherwise, returns null.

This method will not establish a dependency relationship, so the calling widget will not rebuild when the menu opens and closes, nor when the [MenuController] changes.

## 实例属性

### isOpen
no setter
Whether or not the menu associated with this [MenuController] is open.

## 实例方法

### close

```dart
void close()
```

Close the menu that this [MenuController] is associated with.

Associating with a menu is done by passing a [MenuController] to a [MenuAnchor], [RawMenuAnchor], or [RawMenuAnchorGroup].

If the menu's anchor point is scrolled by an ancestor, or the view changes size, then any open menu will automatically close.

### closeChildren

```dart
void closeChildren()
```

Close the children of the menu associated with this [MenuController], without closing the menu itself.

### open

```dart
void open({Offset? position})
```

Opens the menu that this [MenuController] is associated with.

If `position` is given, then the menu will open at the position given, in the coordinate space of the [RawMenuAnchor] that this controller is attached to.

If given, the `position` will override the [MenuAnchor.alignmentOffset] given to the [MenuAnchor].

If the menu's anchor point is scrolled by an ancestor, or the view changes size, then any open menu will automatically close.

