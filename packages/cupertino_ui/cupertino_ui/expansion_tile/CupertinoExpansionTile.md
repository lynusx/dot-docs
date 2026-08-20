---
title: CupertinoExpansionTile
slug: CupertinoExpansionTile-class
---

A single-line [CupertinoListTile] with an expansion arrow icon that expands or collapses the tile to reveal or hide the [child].

<callout-box>

This example shows how to use [CupertinoExpansionTile] with different transition modes.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/expansion_tile/cupertino_expansion_tile.0.dart#body}

</callout-box>

See also:

- [ExpansionTile], the Material Design equivalent.
- [CupertinoListSection], useful for creating an expansion tile [child].
- [CupertinoListTile], the header of a [CupertinoExpansionTile].
- <https://developer.apple.com/design/human-interface-guidelines/disclosure-controls/>

## 构造函数

### new

```dart
const CupertinoExpansionTile({
  super.key,
  required Widget title,
  required Widget child,
  ExpansibleController? controller,
  ExpansionTileTransitionMode transitionMode =
      ExpansionTileTransitionMode.fade,
})
```

Creates a single-line [CupertinoListTile] with an expansion arrow icon that expands or collapses the tile to reveal or hide the [child].

## 实例属性

### child

The body of the [CupertinoExpansionTile].

### controller

Programmatically expands and collapses the [CupertinoExpansionTile].

In cases where control over the tile's state is needed from a callback triggered by a widget within the tile, [ExpansibleController.of] may be more convenient than supplying a controller.

### title

Used to convey the central information.

Usually a [Text].

### transitionMode

How the [CupertinoExpansionTile] should transition its child between its collapsed state and its expanded state.

Defaults to [ExpansionTileTransitionMode.fade].
