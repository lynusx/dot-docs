---
title: PlatformMenuItem
slug: PlatformMenuItem-class
---

A class for [PlatformMenuItem]s that do not have submenus (as a [PlatformMenu] would), but can be selected.

These [PlatformMenuItem]s are the leaves of the menu item tree, and [onSelected] will be called when they are selected by clicking on them, or via an optional keyboard [shortcut].

See also:

- [PlatformMenu], a menu item that opens a submenu.

## 构造函数

### new

```dart
const PlatformMenuItem({
  required String label,
  String? tooltip,
  MenuSerializableShortcut? shortcut,
  VoidCallback? onSelected,
  Intent? onSelectedIntent,
})
```

Creates a const [PlatformMenuItem].

The [label] attribute is required.

## 静态方法

### serialize

```dart
Map<String, Object?> serialize(
  PlatformMenuItem item,
  PlatformMenuDelegate delegate,
  MenuItemSerializableIdGenerator getId,
)
```

Converts the given [PlatformMenuItem] into a data structure accepted by the 'flutter/menu' method channel method 'Menu.SetMenu'.

This API is supplied so that implementers of [PlatformMenuItem] can share this implementation.

## 实例属性

### descendants
no setter
Returns all descendant [PlatformMenuItem]s of this item.

Returns an empty list if this type of menu item doesn't have descendants.

### label
The required label used for rendering the menu item.

### members
no setter
Returns the list of group members if this menu item is a "grouping" menu item, such as [PlatformMenuItemGroup].

Defaults to an empty list.

### onClose
no setter
Returns a callback, if any, to be invoked if the platform menu receives a "Menu.closed" method call from the platform for this item.

Only items that have submenus will have this callback invoked.

The default implementation returns null.

### onOpen
no setter
Returns a callback, if any, to be invoked if the platform menu receives a "Menu.opened" method call from the platform for this item.

Only items that have submenus will have this callback invoked.

The default implementation returns null.

### onSelected
An optional callback that is called when this [PlatformMenuItem] is selected.

At most one of [onSelected] and [onSelectedIntent] may be set. If neither field is set, this menu item will be disabled.

### onSelectedIntent
An optional intent that is invoked when this [PlatformMenuItem] is selected.

At most one of [onSelected] and [onSelectedIntent] may be set. If neither field is set, this menu item will be disabled.

### shortcut
The optional shortcut that selects this [PlatformMenuItem].

This shortcut is only enabled when [onSelected] is set.

### tooltip
The optional tooltip text.

This text is displayed when the user hovers over the menu item.

If null, no tooltip will be displayed.

## 实例方法

### toChannelRepresentation

```dart
Iterable<Map<String, Object?>> toChannelRepresentation(
  PlatformMenuDelegate delegate, {
  required MenuItemSerializableIdGenerator getId,
})
```

Converts the representation of this item into a map suitable for sending over the default "flutter/menu" channel used by [DefaultPlatformMenuDelegate].

The `delegate` is the [PlatformMenuDelegate] that is requesting the serialization.

The `getId` parameter is a [MenuItemSerializableIdGenerator] function that generates a unique ID for each menu item, which is to be returned in the "id" field of the menu item data.

