---
title: PopupMenuEntry
slug: PopupMenuEntry-class
---

A base class for entries in a Material Design popup menu.

The popup menu widget uses this interface to interact with the menu items. To show a popup menu, use the [showMenu] function. To create a button that shows a popup menu, consider using [PopupMenuButton].

The type `T` is the type of the value(s) the entry represents. All the entries in a given menu must represent values with consistent types.

A [PopupMenuEntry] may represent multiple values, for example a row with several icons, or a single entry, for example a menu item with an icon (see [PopupMenuItem]), or no value at all (for example, [PopupMenuDivider]).

See also:

- [PopupMenuItem], a popup menu entry for a single value.
- [PopupMenuDivider], a popup menu entry that is just a horizontal line.
- [CheckedPopupMenuItem], a popup menu item with a checkmark.
- [showMenu], a method to dynamically show a popup menu at a given location.
- [PopupMenuButton], an [IconButton] that automatically shows a menu when it is tapped.

## 构造函数

### new

```dart
const PopupMenuEntry({super.key})
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例属性

### height

no setter
The amount of vertical space occupied by this entry.

This value is used at the time the [showMenu] method is called, if the `initialValue` argument is provided, to determine the position of this entry when aligning the selected entry over the given `position`. It is otherwise ignored.

## 实例方法

### represents

```dart
bool represents(T? value)
```

Whether this entry represents a particular value.

This method is used by [showMenu], when it is called, to align the entry representing the `initialValue`, if any, to the given `position`, and then later is called on each entry to determine if it should be highlighted (if the method returns true, the entry will have its background color set to the ambient [ThemeData.highlightColor]). If `initialValue` is null, then this method is not called.

If the [PopupMenuEntry] represents a single value, this should return true if the argument matches that value. If it represents multiple values, it should return true if the argument matches any of them.
