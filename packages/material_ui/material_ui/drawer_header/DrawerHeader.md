---
title: DrawerHeader
slug: DrawerHeader-class
---

The top-most region of a Material Design drawer. The header's [child] widget, if any, is placed inside a [Container] whose [decoration] can be passed as an argument, inset by the given [padding].

Part of the Material Design [Drawer].

Requires one of its ancestors to be a [Material] widget. This condition is satisfied by putting the [DrawerHeader] in a [Drawer].

See also:

- [UserAccountsDrawerHeader], a variant of [DrawerHeader] that is specialized for showing user accounts.
- <https://material.io/design/components/navigation-drawer.html>

## 构造函数

### new

```dart
const DrawerHeader({
  super.key,
  Decoration? decoration,
  EdgeInsetsGeometry? margin = const EdgeInsets.only(bottom: 8.0),
  EdgeInsetsGeometry padding = const EdgeInsets.fromLTRB(
    16.0,
    16.0,
    16.0,
    8.0,
  ),
  Duration duration = const Duration(milliseconds: 250),
  Curve curve = Curves.fastOutSlowIn,
  required Widget? child,
})
```

Creates a Material Design drawer header.

Requires one of its ancestors to be a [Material] widget.

## 实例属性

### child

A widget to be placed inside the drawer header, inset by the [padding].

This widget will be sized to the size of the header. To position the child precisely, consider using an [Align] or [Center] widget.

{@macro flutter.widgets.ProxyWidget.child}

### curve

The curve for animations of the [decoration].

### decoration

Decoration for the main drawer header [Container]; useful for applying backgrounds.

This decoration will extend under the system status bar.

If this is changed, it will be animated according to [duration] and [curve].

### duration

The duration for animations of the [decoration].

### margin

The margin around the drawer header.

### padding

The padding by which to inset [child].

The [DrawerHeader] additionally offsets the child by the height of the system status bar.

If the child is null, the padding has no effect.
