---
title: PlatformMenu
slug: PlatformMenu-class
---

A class for representing menu items that have child submenus.

See also:

- [PlatformMenuItem], a class representing a leaf menu item in a [PlatformMenuBar].

## 构造函数

### new

```dart
const PlatformMenu({
  required String label,
  String? tooltip,
  VoidCallback? onOpen,
  VoidCallback? onClose,
  required List<PlatformMenuItem> menus,
})
```

Creates a const [PlatformMenu].

The [label] and [menus] fields are required.

## 静态方法

### getDescendants

```dart
List<PlatformMenuItem> getDescendants(PlatformMenu item)
```

Returns all descendants of the given item.

This API is supplied so that implementers of [PlatformMenu] can share this implementation.

### serialize

```dart
Map<String, Object?> serialize(
  PlatformMenu item,
  PlatformMenuDelegate delegate,
  MenuItemSerializableIdGenerator getId,
)
```

Converts the supplied object to the correct channel representation for the 'flutter/menu' channel.

This API is supplied so that implementers of [PlatformMenu] can share this implementation.

## 实例属性

### descendants
override
no setter
Returns all descendant [PlatformMenuItem]s of this item.

### menus
The menu items in the submenu opened by this menu item.

If this is an empty list, this [PlatformMenu] will be disabled.

