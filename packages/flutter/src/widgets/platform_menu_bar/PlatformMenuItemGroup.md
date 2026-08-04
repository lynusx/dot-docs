---
title: PlatformMenuItemGroup
slug: PlatformMenuItemGroup-class
---

A class that groups other menu items into sections delineated by dividers.

Visual dividers will be added before and after this group if other menu items appear in the [PlatformMenu], and the leading one omitted if it is first and the trailing one omitted if it is last in the menu.

## 构造函数

### new

```dart
const PlatformMenuItemGroup({required List<PlatformMenuItem> members})
```

Creates a const [PlatformMenuItemGroup].

The [members] field is required.

## 静态方法

### serialize

```dart
Iterable<Map<String, Object?>> serialize(
  PlatformMenuItem group,
  PlatformMenuDelegate delegate, {
  required MenuItemSerializableIdGenerator getId,
})
```

Converts the supplied object to the correct channel representation for the 'flutter/menu' channel.

This API is supplied so that implementers of [PlatformMenuItemGroup] can share this implementation.

## 实例属性

### members
override
The [PlatformMenuItem]s that are members of this menu item group.

An assertion will be thrown if there isn't at least one member of the group.

