---
title: PopupMenuDivider
slug: PopupMenuDivider-class
---

A horizontal divider in a Material Design popup menu.

This widget adapts the [Divider] for use in popup menus.

See also:

- [PopupMenuItem], for the kinds of items that this widget divides.
- [showMenu], a method to dynamically show a popup menu at a given location.
- [PopupMenuButton], an [IconButton] that automatically shows a menu when it is tapped.

## 构造函数

### new

```dart
const PopupMenuDivider({
  Key? key,
  double height = _kMenuDividerHeight,
  double? thickness,
  double? indent,
  double? endIndent,
  BorderRadiusGeometry? radius,
  Color? color,
})
```

Creates a horizontal divider for a popup menu.

By default, the divider has a height of 16 logical pixels.

## 实例属性

### color

{@macro flutter.material.Divider.color}

{@tool snippet}

```dart
const PopupMenuDivider(
  color: Colors.deepOrange,
)
```

{@end-tool}

### endIndent

The amount of empty space to the trailing edge of the [PopupMenuDivider].

{@macro flutter.material.Divider.endIndent}

### height

override
The height of the divider entry.

Defaults to 16 pixels.

### indent

The amount of empty space to the leading edge of the [PopupMenuDivider].

{@macro flutter.material.Divider.indent}

### radius

The amount of radius for the border of the [PopupMenuDivider].

{@macro flutter.material.Divider.radius}

### thickness

The thickness of the line drawn within the [PopupMenuDivider].

{@macro flutter.material.Divider.thickness}
