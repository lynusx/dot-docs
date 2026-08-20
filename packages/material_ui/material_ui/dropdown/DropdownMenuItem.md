---
title: DropdownMenuItem
slug: DropdownMenuItem-class
---

An item in a menu created by a [DropdownButton].

The type `T` is the type of the value the entry represents. All the entries in a given menu must represent values with consistent types.

## 构造函数

### new

```dart
const DropdownMenuItem({
  super.key,
  VoidCallback? onTap,
  T? value,
  bool enabled = true,
  AlignmentGeometry alignment,
  required Widget child,
})
```

Creates an item for a dropdown menu.

The [child] argument is required.

## 实例属性

### enabled

Whether or not a user can select this menu item.

Defaults to `true`.

### onTap

Called when the dropdown menu item is tapped.

### value

The value to return if the user selects this menu item.

Eventually returned in a call to [DropdownButton.onChanged].
