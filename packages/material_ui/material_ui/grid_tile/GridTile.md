---
title: GridTile
slug: GridTile-class
---

A tile in a Material Design grid list.

A grid list is a [GridView] of tiles in a vertical and horizontal array. Each tile typically contains some visually rich content (e.g., an image) together with a [GridTileBar] in either a [header] or a [footer].

See also:

- [GridView], which is a scrollable grid of tiles.
- [GridTileBar], which is typically used in either the [header] or [footer].
- <https://material.io/design/components/image-lists.html>

## 构造函数

### new

```dart
const GridTile({
  super.key,
  Widget? header,
  Widget? footer,
  required Widget child,
})
```

Creates a grid tile.

Must have a child. Does not typically have both a header and a footer.

## 实例属性

### child

The widget that fills the tile.

{@macro flutter.widgets.ProxyWidget.child}

### footer

The widget to show over the bottom of this grid tile.

Typically a [GridTileBar].

### header

The widget to show over the top of this grid tile.

Typically a [GridTileBar].
