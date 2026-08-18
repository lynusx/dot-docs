---
title: ExpansionTileTransitionMode
slug: ExpansionTileTransitionMode-enum
---

Defines how a [CupertinoExpansionTile] should transition its child between its collapsed state and its expanded state.

## 枚举值

### fade

Transition by fading a fully extended [CupertinoExpansionTile.child].

When the [CupertinoExpansionTile] expands, the child appears fully extended and fades into view. When the [CupertinoExpansionTile] collapses, the child remains fully extended and fades out of view.

### scroll

Transition by scrolling [CupertinoExpansionTile.child] under the header.

When the [CupertinoExpansionTile] expands, the child scrolls from under the header until it becomes fully extended. When the [CupertinoExpansionTile] collapses, the child scrolls under the header until it is fully collapsed.
